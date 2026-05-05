# Taller de Pruebas de Integración y Sistema — Registraduría

## Descripción del dominio

El sistema **Registraduría** simula el proceso de inscripción de votantes en una entidad electoral.
Dado un ciudadano, el sistema valida si puede ser registrado como votante y persiste el resultado en una base de datos.

Las reglas de negocio son:

| Condición | Resultado |
|-----------|-----------|
| ID nulo o ≤ 0 | `INVALID` |
| Persona fallecida (`alive = false`) | `DEAD` |
| Menor de 18 años | `UNDERAGE` |
| ID ya registrado | `DUPLICATED` |
| Ninguna condición anterior | `VALID` (se persiste) |

## Propósito del sistema

Proveer un API REST (`POST /register`) que reciba los datos de un ciudadano en JSON y devuelva el resultado del registro como texto plano.

## Miembros del equipo

| Nombre | Correo institucional |
|--------|----------------------|
| Laura Vanesa Reyes | laurareyma@unisabana.edu.co |
| María Alejandra Cabrera | mariacabre@unisabana.edu.co |
| Juan Esteban Ramírez Hermosa | juanramher@unisabana.edu.co | 

## Navegación del Wiki

| Página | Contenido |
|--------|-----------|
| [Tipos de Pruebas](Tipos-de-Pruebas) | Diferencias entre unitarias, integración y sistema |
| [Arquitectura Limpia](Arquitectura-Limpia) | Diagrama de capas del proyecto |
| [Pruebas de Integración H2](Pruebas-de-Integracion-H2) | Cómo se conectan las capas con la BD real |
| [Pruebas con Mockito](Pruebas-con-Mockito) | Uso de `when`, `verify` y `never` |
| [Pruebas de Sistema HTTP](Pruebas-de-Sistema-HTTP) | Escenarios y respuestas del endpoint REST |
| [Resultados JaCoCo](Resultados-JaCoCo) | Reporte de cobertura y análisis |
| [Conclusiones](Conclusiones) | Aprendizajes y limitaciones detectadas |
