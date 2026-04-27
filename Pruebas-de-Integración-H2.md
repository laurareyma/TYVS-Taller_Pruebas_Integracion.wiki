# Pruebas de Integración con H2

## ¿Cómo se conectan las capas?

```
RegistryTest
    │
    ├─ Arrange: new RegistryRepository("jdbc:h2:mem:regdb")
    │              └─ crea tabla en H2 + limpia datos
    │
    ├─ Arrange: new Registry(repo)
    │              └─ inyecta el repositorio real
    │
    ├─ Act:    registry.registerVoter(person)
    │              └─ Registry llama a repo.existsById() y repo.save()
    │                     └─ RegistryRepository ejecuta SQL en H2
    │
    └─ Assert: assertEquals(resultado esperado, result)
               assertTrue/assertFalse(repo.existsById(id))
```

La clave es que **no hay mocks**: se usa un `RegistryRepository` real conectado a una base de datos H2 en memoria, lo que valida tanto la lógica de negocio como la persistencia real.

## Configuración del `@Before`

```java
@Before
public void setup() throws Exception {
    String jdbc = "jdbc:h2:mem:regdb;DB_CLOSE_DELAY=-1";
    repo = new RegistryRepository(jdbc);
    repo.initSchema();  // CREATE TABLE IF NOT EXISTS registry(...)
    repo.deleteAll();   // limpia datos entre tests
    registry = new Registry(repo);
}
```

- `DB_CLOSE_DELAY=-1`: mantiene la BD en memoria mientras la JVM esté activa.
- `deleteAll()` antes de cada test garantiza aislamiento entre pruebas.

## Pruebas implementadas

Archivo: [`RegistryTest.java`](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryTest.java)

### 1. Persona válida → `VALID`

```java
@Test
public void shouldRegisterValidPerson() throws Exception {
    Person p1 = new Person("Ana", 100, 30, Gender.FEMALE, true);

    RegisterResult result = registry.registerVoter(p1);

    assertEquals(RegisterResult.VALID, result);
    assertTrue(repo.existsById(100));  // verifica persistencia real en H2
}
```

### 2. Mismo ID registrado dos veces → `DUPLICATED`

```java
@Test
public void shouldPersistValidVoterAndRejectDuplicates() throws Exception {
    Person p1 = new Person("Ana",    100, 30, Gender.FEMALE, true);
    Person p2 = new Person("AnaDos", 100, 40, Gender.FEMALE, true);

    RegisterResult result1 = registry.registerVoter(p1);
    assertEquals(RegisterResult.VALID, result1);
    assertTrue(repo.existsById(100));

    RegisterResult result2 = registry.registerVoter(p2);
    assertEquals(RegisterResult.DUPLICATED, result2);
}
```

### 3. Menor de edad → `UNDERAGE`

```java
@Test
public void shouldReturnUnderageForMinor() throws Exception {
    Person menor = new Person("Carlos", 200, 15, Gender.MALE, true);

    RegisterResult result = registry.registerVoter(menor);

    assertEquals(RegisterResult.UNDERAGE, result);
    assertFalse(repo.existsById(200));  // no persiste
}
```

### 4. Persona fallecida → `DEAD`

```java
@Test
public void shouldReturnDeadForDeceasedPerson() throws Exception {
    Person fallecida = new Person("María", 300, 45, Gender.FEMALE, false);

    RegisterResult result = registry.registerVoter(fallecida);

    assertEquals(RegisterResult.DEAD, result);
    assertFalse(repo.existsById(300));  // no persiste
}
```

### 5. ID inválido (cero o negativo) → `INVALID`

```java
@Test
public void shouldReturnInvalidForNonPositiveId() throws Exception {
    Person idCero     = new Person("Luis", 0,  25, Gender.MALE, true);
    Person idNegativo = new Person("Luis", -5, 25, Gender.MALE, true);

    assertEquals(RegisterResult.INVALID, registry.registerVoter(idCero));
    assertEquals(RegisterResult.INVALID, registry.registerVoter(idNegativo));
    assertFalse(repo.existsById(0));
    assertFalse(repo.existsById(-5));
}
```

### 6. `findById` — registro encontrado

```java
@Test
public void shouldFindExistingVoterById() throws Exception {
    repo.save(400, "Sofia", 28, true);

    Optional<RegistryRecord> found = repo.findById(400);

    assertTrue(found.isPresent());
    assertEquals("Sofia", found.get().getName());
}
```

### 7. `findById` — registro no encontrado

```java
@Test
public void shouldReturnEmptyOptionalWhenVoterNotFound() throws Exception {
    Optional<RegistryRecord> result = repo.findById(999);

    assertFalse(result.isPresent());
}
```

### 8. Rollback al insertar clave duplicada directamente

```java
@Test
public void shouldRollbackOnDuplicateSaveAndThrowSqlException() throws Exception {
    repo.save(500, "Primer", 30, true);

    try {
        repo.save(500, "Segundo", 35, true);
        fail("Se esperaba SQLException por clave duplicada");
    } catch (SQLException e) {
        // rollback ejecutado; el primer registro sigue intacto
        assertEquals("Primer", repo.findById(500).get().getName());
    }
}
```

## Resultado de ejecución

```
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0
Time elapsed: 1.957 s
```
