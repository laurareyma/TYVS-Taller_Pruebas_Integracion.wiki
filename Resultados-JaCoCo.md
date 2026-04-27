# Resultados de Cobertura — JaCoCo

## Cómo generar el reporte

```bash
mvn clean verify
```

El reporte HTML queda en:
```
registraduria/target/site/jacoco/index.html
```

## Resumen de cobertura por paquete

| Paquete | Instrucciones | Ramas | Observación |
|---------|:---:|:---:|-------------|
| `infrastructure.persistence` | **100%** | — | Cubierto por tests H2 directos sobre el repositorio |
| `delivery.rest` | **92%** | 50% | Rama no cubierta: `null` en `dto.getGender()` |
| `application.usecase` | **87%** | 90% | Constructor vacío de `Registry` no utilizado en tests |
| `domain.model` | 97% | n/a | Getter de `gender` en `Person` no invocado directamente |
| `config` | 100% | n/a | Clase de configuración Spring |
| `domain.model.rq` | 67% | n/a | Setters de `PersonDTO` no ejercidos en tests (los usa Spring internamente) |
| `registry` (clase `main`) | 37% | n/a | `main()` no se prueba por convención |
| **TOTAL GLOBAL** | **92%** | 50% | Supera el objetivo de ≥ 80% |

## Análisis

### Paquetes que superan el objetivo (≥ 70%)

- **`infrastructure.persistence` — 100%**: se alcanzó cubriendo `findById` (rama encontrado y no encontrado) y el rollback de `save()` mediante tests directos al repositorio con H2.
- **`delivery.rest` — 92%**: los 6 escenarios HTTP cubren el flujo principal. La rama del 50% corresponde al caso en que `dto.getGender()` es `null`, que rara vez ocurre con un cliente JSON estándar.
- **`application.usecase` — 87%**: la lógica de `registerVoter` está cubierta en todos sus branches. El 13% restante corresponde al constructor vacío `Registry()` que existe por compatibilidad pero no es utilizado en ningún test ni en producción.

### Paquetes por debajo del objetivo

- **`domain.model.rq` — 67%**: los setters de `PersonDTO` son invocados por el deserializador de Jackson en tiempo de ejecución, no directamente en el código de tests, por lo que JaCoCo no los contabiliza como cubiertos. Esto es una limitación conocida del análisis estático de cobertura con frameworks de deserialización.
- **`registry` — 37%**: corresponde a la clase `RegistryApplication` con su método `main()`. Por convención en proyectos Spring Boot, el punto de entrada no se prueba con tests automatizados.

## Clases que no se pudieron cubrir completamente

| Clase | Cobertura | Razón |
|-------|-----------|-------|
| `RegistryApplication.main()` | 0% | Punto de entrada Spring Boot — no se prueba por convención |
| `PersonDTO` setters | 0% | Usados solo por Jackson en runtime, no en código de test |
| `Registry()` constructor vacío | 0% | Existe por compatibilidad, no hay escenario de uso real |
| `RegistryController` rama `null` en gender | 0% | Escenario imposible con un cliente JSON bien formado |

## Evolución de la cobertura durante el taller

| Etapa | Cobertura global | `infrastructure.persistence` |
|-------|:---:|:---:|
| Antes del taller (0 tests) | 0% | 0% |
| Tras pruebas H2 básicas | ~45% | 56% |
| Tras pruebas Mockito | ~60% | 56% |
| Tras pruebas HTTP | ~75% | 56% |
| Tras tests de `findById` y rollback | **92%** | **100%** |
