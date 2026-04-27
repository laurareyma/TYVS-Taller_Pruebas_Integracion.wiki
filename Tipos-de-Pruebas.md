# Tipos de Pruebas

## Comparación general

| Característica | Unitaria | Integración | Sistema |
|----------------|----------|-------------|---------|
| **Alcance** | Una clase aislada | Dos o más capas reales | Sistema completo (caja negra) |
| **Velocidad** | Muy rápida (ms) | Rápida (< 1 s con H2) | Lenta (levanta servidor) |
| **Dependencias** | Ninguna (mocks) | BD en memoria (H2) | Servidor HTTP real |
| **Qué detecta** | Errores de lógica interna | Errores de integración entre capas | Errores visibles al cliente |
| **Herramientas** | JUnit 4 + Mockito | JUnit 4 + H2 | Spring Boot Test + TestRestTemplate |
| **Convención de nombre** | `*Test.java` | `*Test.java` | `*IT.java` |
| **Comando Maven** | `mvn test` | `mvn test` | `mvn verify` |

## Pruebas Unitarias

Verifican el comportamiento de **una sola clase** en total aislamiento.
Todas las dependencias son reemplazadas por mocks.

**Ejemplo en este proyecto:** `RegistryWithMockTest` prueba `Registry` sin tocar ninguna base de datos.

## Pruebas de Integración

Verifican que **dos o más módulos** funcionen correctamente al interactuar entre sí.
En este proyecto se usa H2 (base de datos en memoria) para probar la integración real entre `Registry` y `RegistryRepository`.

**Ejemplo en este proyecto:** `RegistryTest` prueba el flujo completo desde el caso de uso hasta la persistencia en H2.

## Pruebas de Sistema

Verifican el sistema **desde la interfaz externa**, sin conocer su implementación interna (caja negra).
Se levantan con un servidor real en un puerto aleatorio y se hacen peticiones HTTP reales.

**Ejemplo en este proyecto:** `RegistryControllerIT` envía peticiones `POST /register` y valida los códigos HTTP y el cuerpo de la respuesta.

## Pirámide de pruebas aplicada al proyecto

```
        /\
       /  \
      / IT \       ← 6 pruebas de sistema HTTP (RegistryControllerIT)
     /------\
    /  H2   \      ← 8 pruebas de integración con BD real (RegistryTest)
   /----------\
  /   Mockito  \   ← 3 pruebas con dobles de prueba (RegistryWithMockTest)
 /--------------\
```

Total: **18 pruebas** — todas pasan con `mvn clean verify`.
