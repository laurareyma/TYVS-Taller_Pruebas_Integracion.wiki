# Pruebas de Integración con Mockito

## ¿Por qué usar Mockito?

Cuando queremos probar la **lógica de negocio de `Registry` en aislamiento**, sin depender de una base de datos real, usamos Mockito para crear un **doble de prueba** de `RegistryRepositoryPort`.

| Con H2 | Con Mockito |
|--------|-------------|
| Prueba la interacción real con la BD | Prueba solo la lógica del caso de uso |
| Requiere configurar el esquema | No requiere infraestructura |
| Más lenta (~0.4 s) | Más rápida (~1.5 s total para todos los tests) |
| Detecta errores de SQL | Detecta errores de lógica y flujo |

## Configuración del mock

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);  // crea el doble de prueba
    registry = new Registry(repo);              // inyecta el mock
}
```

`mock(RegistryRepositoryPort.class)` genera un objeto que implementa la interfaz pero **sin lógica real**: todos sus métodos devuelven `null` o `false` por defecto.

## Pruebas implementadas

Archivo: [`RegistryWithMockTest.java`](../registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)

### 1. ID duplicado → `DUPLICATED` y `save()` nunca se llama

Usa `when(...)` para simular que el ID ya existe y `verify(..., never())` para confirmar que no se intentó guardar.

```java
@Test
public void shouldReturnDuplicatedWhenRepoSaysExists() throws Exception {
    // Arrange
    when(repo.existsById(7)).thenReturn(true);
    Person p = new Person("Ana", 7, 25, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p);

    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
    verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
}
```

**`never()`** garantiza que ante un duplicado, `Registry` no intenta persistir el registro.

### 2. Persona válida → `VALID` y `save()` se invoca una vez

Usa `verify(repo).save(...)` para confirmar que la interacción esperada ocurrió exactamente una vez con los argumentos correctos.

```java
@Test
public void shouldCallSaveWhenPersonIsValid() throws Exception {
    // Arrange
    when(repo.existsById(10)).thenReturn(false);
    Person p = new Person("Pedro", 10, 22, Gender.MALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p);

    // Assert
    assertEquals(RegisterResult.VALID, result);
    verify(repo).save(10, "Pedro", 22, true);  // verifica argumentos exactos
}
```

### 3. Excepción en `save()` → el caso de uso relanza como `IllegalStateException`

Usa `doThrow(...)` para simular un fallo de infraestructura y verifica que `Registry` lo propaga correctamente.

```java
@Test(expected = IllegalStateException.class)
public void shouldThrowIllegalStateWhenRepoFails() throws Exception {
    // Arrange
    when(repo.existsById(20)).thenReturn(false);
    doThrow(new Exception("Fallo de conexión simulado"))
            .when(repo).save(anyInt(), anyString(), anyInt(), anyBoolean());
    Person p = new Person("Laura", 20, 30, Gender.FEMALE, true);

    // Act — se espera que lance IllegalStateException
    registry.registerVoter(p);
}
```

## Resumen de métodos Mockito utilizados

| Método | Uso en el proyecto |
|--------|--------------------|
| `mock(Class)` | Crear doble de `RegistryRepositoryPort` |
| `when(...).thenReturn(...)` | Simular `existsById()` devolviendo `true` o `false` |
| `doThrow(...).when(...).metodo(...)` | Simular fallo en `save()` |
| `verify(repo).save(...)` | Confirmar que `save()` se llamó con los argumentos correctos |
| `verify(repo, never()).save(...)` | Confirmar que `save()` nunca fue llamado |
| `anyInt()`, `anyString()`, `anyBoolean()` | Matchers para argumentos genéricos |

## Resultado de ejecución

```
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
Time elapsed: 2.467 s
```
