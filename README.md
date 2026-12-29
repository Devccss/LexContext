# Lex Context

Sistema multiplataforma (móvil y web) de apoyo para el aprendizaje del idioma inglés, orientado a estudiantes universitarios. Combina aprendizaje progresivo basado en contextos reales, repetición espaciada, seguimiento de progreso y generación de contenido asistida por Inteligencia Artificial.

Proyecto de Título — **Ingeniería de Ejecución en Computación e Informática**  
Universidad del Bío-Bío

---

## Tabla de contenidos

- [Descripción](#descripción)
- [Problemática y solución](#problemática-y-solución)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Roles del sistema](#roles-del-sistema)
- [Arquitectura](#arquitectura)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Modelo de datos](#modelo-de-datos)
- [Trabajo a futuro](#trabajo-a-futuro)
- [Autor](#autor)

---

## Descripción

**Lex Context** es una aplicación educativa (EdTech) diseñada para complementar la enseñanza del inglés dentro y fuera del aula. Permite estructurar el aprendizaje mediante unidades y niveles progresivos (enfoque CEFR), explicaciones gramaticales, vocabulario aplicado, ejercicios interactivos y evaluaciones, integrando un microservicio de IA generativa para apoyar la creación de preguntas y alternativas.

## Problemática y solución

Más del **70 %** de los estudiantes aprende inglés durante sus años de formación en la Universidad del Bío-Bío, enfrentando dificultades como:
- Aprendizaje poco contextualizado y escasa aplicación de vocabulario técnico.
- Predominio de práctica teórica y repetitiva.
- Falta de práctica continua fuera del aula.

**Lex Context** aborda esto mediante:
- Aplicación web y móvil multiplataforma.
- Unidades y ejercicios contextualizados en situaciones reales del idioma.
- Repetición espaciada e *input* comprensible.
- Generación de preguntas y alternativas asistida por IA.
- Seguimiento de progreso, revisión de errores y notificaciones de estudio.

---

## Capturas de pantalla
<img src="/workspaces/LexContext/Screenshots/az_recorder_20260708_105506.gif" width="100" alt="Demostración">
<img src="/workspaces/LexContext/Screenshots/az_recorder_20260708_105617.gif" width="100" alt="Demostración2">
<img src="/workspaces/LexContext/Screenshots/az_recorder_20260708_110222.gif" width="100" alt="Demostración3">
<img src="/workspaces/LexContext/Screenshots/az_recorder_20260708_112135.gif" width="100" alt="Demostración4">
### Versión móvil (Android)

| Inicio de sesión | Registro | Panel / Estadísticas | Detalle de ejercicio |
| :---: | :---: | :---: | :---: |
| ![Login móvil](docs/screenshots/mobile-login.png) | ![Registro móvil](docs/screenshots/mobile-register.png) | ![Dashboard](docs/screenshots/mobile-dashboard.png) | ![Ejercicio](docs/screenshots/mobile-exercise.png) |

### Versión web

| Inicio de sesión (Web) | Panel de gestión |
| :---: | :---: |
| ![Login web](docs/screenshots/web-login.png) | ![Panel web](docs/screenshots/web-panel.png) |

---

## Roles del sistema

- **Administrador:** registro, edición, eliminación y verificación de usuarios; listado de cuentas y visualización de estadísticas generales de la aplicación.
- **Editor de contenido:** gestión de unidades, ejercicios, contenido gramatical, vocabulario traducido y tests; vista previa de ejercicios como estudiante; uso de IA para generar preguntas y alternativas; seguimiento de estadísticas de alumnos.
- **Estudiante:** registro e inicio de sesión, acceso a unidades actuales y completadas, resolución de ejercicios y tests, revisión de ejercicios fallados y visualización de su propio progreso.

---

## Arquitectura

La solución sigue una arquitectura cliente-servidor contenerizada en **Docker** sobre **Ubuntu Server**:

- **Cliente multiplataforma (Web y Android APK):** construido con Kotlin Multiplatform, Jetpack Compose y Gradle.
- **Backend / API REST:** servidor desarrollado en Ktor.
- **Base de datos:** PostgreSQL accedido mediante Exposed.
- **API de IA:** microservicio independiente en Python con FastAPI y Pydantic ejecutando el modelo `FLAN-T5-base`.
- **Despliegue:** contenedores independientes para Backend, API de IA, Base de datos y Frontend web.

```text
[ Cliente Web / Android APK (Kotlin Multiplatform) ]
                        │
                     API REST
                        ▼
               [ Backend (Ktor) ]
               ┌────────┴────────┐
               ▼                 ▼
  [ PostgreSQL + Exposed ]   [ API IA (Python / FastAPI / FLAN-T5-base) ]
