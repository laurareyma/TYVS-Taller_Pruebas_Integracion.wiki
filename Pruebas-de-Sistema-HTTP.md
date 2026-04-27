# Pruebas de Sistema (HTTP)

## Enfoque: caja negra

Las pruebas de sistema no conocen la implementación interna. Solo interactúan con el sistema a través de su **interfaz pública**: el endpoint `POST /register`.

```
Test                     Sistema bajo prueba
─────                    ──────────────────
POST /register  ──────►  RegistryController
 JSON body               │
                         ▼
 HTTP 200 ◄──────────── Registry (caso de uso)
 body: "VALID"           │
                         ▼
                    RegistryRepository (H2)
```

## Configuración

Archivo: [`RegistryControllerIT.java`](../registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)

```java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class RegistryControllerIT {

    @TestConfiguration
    static class TestBeans {
        @Bean
        public RegistryRepositoryPort registryRepositoryPort() throws Exception {
            RegistryRepository repo = new RegistryRepository("jdbc:h2:mem:itdb;DB_CLOSE_DELAY=-1");
            repo.initSchema();
            return repo;
        }
        @Bean
        public Registry registry(RegistryRepositoryPort port) {
            return new Registry(port);
        }
    }

    @Autowired private TestRestTemplate rest;
    @Autowired private RegistryRepositoryPort repo;

    @Before
    public void cleanDb() throws Exception {
        repo.deleteAll();  // aislamiento entre tests
    }
}
```

- `RANDOM_PORT`: levanta el servidor en un puerto libre para evitar conflictos.
- `@TestConfiguration`: reemplaza los beans de producción por una BD H2 en memoria.
- `@Before` con `deleteAll()`: garantiza que cada test parte de una BD vacía.

## Escenarios probados

### 1. Registro exitoso → `200 OK`, body `"VALID"`

```
POST /register
Content-Type: application/json

{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}

──────────────────────────────────────────────────────────────
HTTP/1.1 200 OK
Content-Type: text/plain

VALID
```

### 2. Persona menor de edad → `200 OK`, body `"UNDERAGE"`

```
POST /register
Content-Type: application/json

{"name":"Niño","id":201,"age":16,"gender":"MALE","alive":true}

──────────────────────────────────────────────────────────────
HTTP/1.1 200 OK

UNDERAGE
```

### 3. Persona fallecida → `200 OK`, body `"DEAD"`

```
POST /register
Content-Type: application/json

{"name":"Difunto","id":202,"age":50,"gender":"MALE","alive":false}

──────────────────────────────────────────────────────────────
HTTP/1.1 200 OK

DEAD
```

### 4. Mismo ID registrado dos veces → `200 OK`, body `"DUPLICATED"`

```
# Primera petición
POST /register → 200 OK, "VALID"

# Segunda petición con el mismo JSON
POST /register → 200 OK, "DUPLICATED"
```

### 5. JSON malformado → `400 Bad Request`

```
POST /register
Content-Type: application/json

esto no es json {{{

──────────────────────────────────────────────────────────────
HTTP/1.1 400 Bad Request

malformed JSON
```

### 6. Género inválido → `400 Bad Request`

```
POST /register
Content-Type: application/json

{"name":"Test","id":204,"age":25,"gender":"INVALIDO","alive":true}

──────────────────────────────────────────────────────────────
HTTP/1.1 400 Bad Request

invalid gender: INVALIDO
```

## Manejo de errores en el controlador

El controlador fue modificado para devolver `400` en lugar de `500` ante entradas inválidas:

```java
// Validación de género desconocido
try {
    gender = Gender.valueOf(dto.getGender());
} catch (IllegalArgumentException e) {
    return ResponseEntity.badRequest().body("invalid gender: " + dto.getGender());
}

// Manejo de JSON malformado
@ExceptionHandler(HttpMessageNotReadableException.class)
public ResponseEntity<String> handleMalformedJson(HttpMessageNotReadableException ex) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body("malformed JSON");
}
```

> Este cambio fue motivado por el **Defecto 04** y el **Defecto 05** detectados durante las pruebas de sistema.
> Ver [Registro de Defectos](../defectos.md).

## Resultado de ejecución

```
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
Time elapsed: 7.666 s
```
