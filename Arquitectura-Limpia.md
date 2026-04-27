# Arquitectura Limpia

## Diagrama de capas

```
┌─────────────────────────────────────────────────────────┐
│                     delivery/rest                        │
│   RegistryController  ←  PersonDTO                      │
│   (HTTP adapter — expone POST /register)                 │
└────────────────────────┬────────────────────────────────┘
                         │ usa
┌────────────────────────▼────────────────────────────────┐
│                    application                           │
│   Registry (use case)  ←→  RegistryRepositoryPort       │
│   (orquesta las reglas de negocio)          (puerto)     │
└──────────┬──────────────────────────┬───────────────────┘
           │ modelos                  │ implementa
┌──────────▼──────────┐   ┌──────────▼───────────────────┐
│       domain        │   │    infrastructure/persistence  │
│   Person            │   │   RegistryRepository (JDBC)   │
│   Gender            │   │   RegistryRecord               │
│   RegisterResult    │   │   (BD H2 / producción)        │
└─────────────────────┘   └───────────────────────────────┘
```

## Responsabilidad de cada capa

### `domain`
Contiene los modelos puros del negocio. No depende de ninguna otra capa.

| Clase | Responsabilidad |
|-------|----------------|
| [`Person`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/Person.java) | Entidad que representa a un ciudadano |
| [`Gender`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/Gender.java) | Enum `MALE` / `FEMALE` |
| [`RegisterResult`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/RegisterResult.java) | Enum con los posibles resultados del registro |

### `application`
Orquesta los casos de uso. Solo conoce el dominio y los puertos (interfaces).

| Clase | Responsabilidad |
|-------|----------------|
| [`Registry`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java) | Caso de uso: valida y registra votantes |
| [`RegistryRepositoryPort`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/application/port/out/RegistryRepositoryPort.java) | Interfaz (puerto de salida) para persistencia |

### `infrastructure/persistence`
Implementa el puerto de salida usando JDBC + H2/SQL.

| Clase | Responsabilidad |
|-------|----------------|
| [`RegistryRepository`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java) | Implementación JDBC del puerto |
| [`RegistryRecord`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRecord.java) | DTO de base de datos |

### `delivery/rest`
Expone el sistema al mundo exterior vía HTTP.

| Clase | Responsabilidad |
|-------|----------------|
| [`RegistryController`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java) | Controlador REST: recibe JSON, invoca el caso de uso, devuelve resultado |
| [`PersonDTO`](../registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/rq/PersonDTO.java) | Objeto de transferencia para deserializar el body JSON |

## Beneficio para las pruebas

La separación en capas permite **reemplazar la infraestructura sin cambiar la lógica**:

- En pruebas de integración con H2 → se inyecta `RegistryRepository` real con BD en memoria.
- En pruebas con Mockito → se inyecta un mock de `RegistryRepositoryPort`.
- En pruebas de sistema → Spring levanta el contexto completo con H2 vía `@TestConfiguration`.
