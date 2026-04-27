## ¿Qué capas fueron más difíciles de probar y por qué?

**`infrastructure/persistence`** fue la más difícil de cubrir completamente.
El método `findById` nunca era invocado por `Registry.registerVoter` (el caso de uso no lo necesita), por lo que la cobertura quedaba en 56% aunque toda la lógica principal funcionara correctamente.
Para llegar al 100% fue necesario agregar tests que invocaran el repositorio **directamente**, fuera del flujo normal del caso de uso.

El bloque de rollback en `save()` tampoco era alcanzable desde `Registry` (porque el caso de uso verifica el duplicado antes de guardar), así que se probó provocando una violación de clave primaria directamente sobre el repositorio.

**`delivery/rest`** presentó una dificultad distinta: los errores HTTP 500 que ocurrían ante entradas inválidas no eran detectables hasta tener pruebas de sistema reales. Las pruebas unitarias y de integración no cubren el stack HTTP completo, por lo que los defectos 04 y 05 solo pudieron identificarse con `RegistryControllerIT`.

---

## ¿Qué beneficios se observan al usar mocks frente a H2 o base real?

| Aspecto | Mockito | H2 |
|---------|---------|-----|
| Velocidad | ~1.5 s total | ~2 s total |
| Aislamiento | Total (no hay IO) | Alto (BD en memoria) |
| Lo que valida | Lógica del caso de uso | Lógica + SQL + transacciones |
| Detecta errores de SQL | No | Sí |
| Detecta errores de flujo | Sí (con `verify`) | Solo indirectamente |

**Conclusión:** los mocks son ideales para validar que el caso de uso toma las decisiones correctas (cuándo llamar a `save`, cuándo no, qué retornar). H2 es necesario para confirmar que esas decisiones se traducen correctamente en operaciones de base de datos reales.
Ambos tipos de prueba se complementan: uno sin el otro deja ángulos ciegos.

---

## ¿Cómo mejoraría el diseño de `RegistryController` o `RegistryRepository` para facilitar las pruebas?

### `RegistryController`
- Agregar un `@ControllerAdvice` global en lugar de manejar excepciones dentro del controlador, separando la responsabilidad de manejo de errores.
- Añadir `@Valid` en el parámetro `@RequestBody PersonDTO` y usar anotaciones de Bean Validation (`@NotNull`, `@Min`) en `PersonDTO` para que Spring rechace automáticamente entradas inválidas con `400`, sin necesidad de código manual.

### `RegistryRepository`
- Eliminar el constructor vacío `Registry()` que deja `repo = null`, lo que puede causar `NullPointerException` en tiempo de ejecución si se instancia incorrectamente.
- Separar la creación del esquema (`initSchema`) de la clase de repositorio, extrayéndola a un componente de migración, para que `RegistryRepository` en producción no exponga métodos de setup de BD.

---

## ¿Qué aprendizajes sobre integración continua (CI)?

La ejecución de `mvn clean verify` integra tres fases críticas:

1. **`compile`** — detecta errores de sintaxis y tipo.
2. **`test`** (Surefire) — ejecuta pruebas unitarias y de integración (`*Test.java`).
3. **`integration-test` + `verify`** (Failsafe) — ejecuta pruebas de sistema (`*IT.java`) y genera el reporte JaCoCo.

Al configurar este comando en un pipeline CI (GitHub Actions, Jenkins), se garantiza que:
- Ningún merge rompa la compilación.
- Ningún merge baje la cobertura por debajo del umbral configurado.
- Los defectos de integración (como los errores HTTP 500 del controlador) se detecten antes de llegar a producción.

La principal lección es que **las pruebas de sistema (`*IT.java`) son las más costosas pero también las que mayor confianza dan**, porque validan el sistema exactamente como lo vería un cliente real.

---

## Matriz de pruebas de integración

| # | Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|------|---------|-------------------|------|-------------------|
| 1 | Persona válida | ID=100, age=30, alive=true | `VALID` + persiste en BD | H2 | `shouldRegisterValidPerson` |
| 2 | ID duplicado | Mismo ID dos veces | `DUPLICATED` | H2 | `shouldPersistValidVoterAndRejectDuplicates` |
| 3 | Menor de edad | age=15 | `UNDERAGE` + no persiste | H2 | `shouldReturnUnderageForMinor` |
| 4 | Persona fallecida | alive=false | `DEAD` + no persiste | H2 | `shouldReturnDeadForDeceasedPerson` |
| 5 | ID inválido | id=0 e id=-5 | `INVALID` | H2 | `shouldReturnInvalidForNonPositiveId` |
| 6 | findById encontrado | ID=400 guardado previamente | `Optional` con el registro | H2 | `shouldFindExistingVoterById` |
| 7 | findById no encontrado | ID=999 inexistente | `Optional.empty()` | H2 | `shouldReturnEmptyOptionalWhenVoterNotFound` |
| 8 | Rollback en save duplicado | PK repetida directamente | `SQLException` + rollback | H2 | `shouldRollbackOnDuplicateSaveAndThrowSqlException` |
| 9 | ID duplicado (mock) | `existsById` retorna `true` | `DUPLICATED`, `save` nunca llamado | Mock | `shouldReturnDuplicatedWhenRepoSaysExists` |
| 10 | Persona válida (mock) | `existsById` retorna `false` | `VALID`, `save` invocado 1 vez | Mock | `shouldCallSaveWhenPersonIsValid` |
| 11 | Fallo en repositorio (mock) | `save` lanza excepción | `IllegalStateException` | Mock | `shouldThrowIllegalStateWhenRepoFails` |
| 12 | Persona válida HTTP | JSON válido | HTTP 200, `"VALID"` | HTTP | `shouldRegisterValidPerson` |
| 13 | Menor de edad HTTP | age=16 | HTTP 200, `"UNDERAGE"` | HTTP | `shouldReturnUnderageForYoungPerson` |
| 14 | Persona fallecida HTTP | alive=false | HTTP 200, `"DEAD"` | HTTP | `shouldReturnDeadForDeceasedPerson` |
| 15 | Duplicado HTTP | Mismo ID dos veces | HTTP 200, `"DUPLICATED"` | HTTP | `shouldReturnDuplicatedWhenSameIdRegisteredTwice` |
| 16 | JSON malformado HTTP | Texto no JSON | HTTP 400 | HTTP | `shouldReturnBadRequestForMalformedJson` |
| 17 | Género inválido HTTP | gender="INVALIDO" | HTTP 400 | HTTP | `shouldReturnBadRequestForInvalidGender` |
