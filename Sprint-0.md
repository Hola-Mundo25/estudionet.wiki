# Sprint 0 - Planificación y Ejecución

##  Cronograma del Sprint 0
**Fecha**: 20/Ago/2025 - 24/Ago/2025

##  Objetivos del Sprint 0
- [x] Definir alcance y requisitos del proyecto (IEEE 830)
- [x] Crear documentación principal (README)
- [x] Diseñar diagramas de clases UML
- [x] Modelar Diagrama Entidad-Relación (DER)
- [x] Configurar repositorio GitHub con estructura inicial
- [x] Establecer convenciones de trabajo colaborativo
- [x] Actualizar con una seccion de Miembros del Equipo

## Distribución de Tareas

| Tarea | Responsable | Estado | Issue/Milestone |
|-------|------------|--------|-----------------|
| IEEE 830 - Especificación de Requisitos | @danielmatiasv84 | ✅ Completado | #1 |
| Diagrama DER - Modelo Base de Datos | @MicaPerezMagg | ✅ Completado | #2 |
| Diagrama de Clases UML | @Lichyyy | ✅ Completado | #3 |
| README Principal del Proyecto | @fercazondev | ✅ Completado | #4 |
| Configuración Inicial GitHub | @Marcos-piza118 | ✅ Completado | #5 |
| Wiki Documentation | @Marcos-piza118 | ✅ Completado | #6 |
| Actualizar los Miembros del Equipo | @konstantinowivo | ✅ Completado | #7 |

##  Ceremonias Scrum Aplicadas

###  Sprint Planning (Realizado)
**Fecha**: 20/Ago/2025
**Participantes**: Todo el equipo
**Resultado**: Sprint backlog definido con tareas específicas asignadas

###  Daily Standups (Realizadas)
**Frecuencia**: Diaria
**Formato**: Canal de comunicación del equipo
**Temas cubiertos**:
- Avances del día anterior
- Plan para el día actual
- Impedimentos identificados

###  Sprint Review (Realizada)
**Fecha**: 24/Ago/2025
**Entrega**: 
- Incremento funcional entregado
- Documentación completa en Wiki

###  Sprint Retrospective (Programada)
**Fecha**: Semana posterior al cierre
**Objetivo**: Análisis de mejora continua para próximo sprint

##  Flujo de Trabajo Implementado

### Estrategia de Ramas
```bash
# Flujo seguido por todos los miembros:
git clone https://github.com/Hola-Mundo25/estudionet.git
git checkout develop
git checkout -b feature/nombre-tarea
# Realizar cambios y commits
git pull origin develop
git push origin feature/nombre-tarea
# Crear Pull Request → Merge a develop