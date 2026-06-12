# Matriz de Normatividad

| # | Nombre de la norma | Organismo emisor | Artículo / sección relevante | Aplicación concreta en el proyecto | Medida de cumplimiento |
|---|--------------------|------------------|-----------------------------|-----------------------------------|------------------------|
| 1 | Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP) | Secretaría de Gobernación (SEGOB) | Art. 15‑16 (principios de licitud y consentimiento) y Art. 25 (derechos de los titulares) | Recopilación de datos mediante encuestas a usuarios | • Publicar aviso de privacidad en la web.<br>• Obtener consentimiento explícito antes de registrar respuestas.<br>• Implementar mecanismos para acceso, rectificación y supresión de datos a solicitud del titular. |
| 2 | Lineamientos del Instituto Nacional de Transparencia, Acceso a la Información y Protección de Datos Personales (INAI) | INAI | Lineamiento 2021‑01, capítulo III (datos personales y sujetos de datos) | Almacenamiento de respuestas y métricas en la base de datos del proyecto | • Mantener registro de actividades de tratamiento.<br>• Aplicar cifrado AES‑256 en reposo y TLS en tránsito.<br>• Definir política de retención (ej. 2 años) y eliminar datos al vencimiento. |
| 3 | Licencia MIT (software de código abierto) | MIT / Licenciante del software utilizado | Sección 2 (permisos) y 3 (limitaciones) | Uso de librerías JavaScript/TypeScript (React, Axios) y herramientas de testing (Jest) | • Incluir archivo `LICENSE` con el texto MIT.<br>• Añadir encabezado de licencia en cada archivo fuente modificado.<br>• Documentar licencias de dependencias en el `README`. |

**Explicación de cada norma**

| Norma | ¿Qué establece? | Parte del proyecto que afecta | Acción práctica para cumplirla |
|-------|------------------|------------------------------|-------------------------------|
| **LFPDPPP** | Protege los datos personales y exige consentimiento del titular, garantizando derechos de acceso, rectificación, cancelación y oposición. | Recolección de datos mediante encuestas y registro de respuestas en la base de datos. | • Redactar y publicar un aviso de privacidad claro.<br>• Incluir casilla de aceptación antes de iniciar la encuesta.<br>• Proveer portal o correo para ejercer derechos de los usuarios. |
| **Lineamientos del INAI** | Complementan la LFPDPPP con requisitos operativos: registro de actividades, medidas de seguridad, límites de retención, etc. | Todo el ciclo de tratamiento de datos (captura, almacenamiento, análisis). | • Crear y actualizar registro de actividades.<br>• Cifrar datos en reposo (AES‑256) y en tránsito (TLS).<br>• Definir y aplicar política de retención y eliminación. |
| **Licencia MIT** | Permite usar, copiar, modificar y distribuir el software siempre que se conserve el aviso de licencia y la renuncia de responsabilidad. | Uso de dependencias de código abierto (React, Redux, Express) y cualquier código propio que se distribuya. | • Incluir archivo `LICENSE` con texto MIT.<br>• Añadir encabezado SPDX (`/* SPDX‑License‑Identifier: MIT */`) en cada archivo fuente modificado.<br>• Listar licencias de todas las dependencias en el `README`. |

---

## Inventario técnico del proyecto

### Tecnologías y lenguajes (incluye Python y herramientas de IA)
| Categoría | Herramienta / Lenguaje | Versión (aproximada) | Comentario |
|-----------|------------------------|----------------------|------------|
| **Frontend** | React | 18.x | UI basada en componentes |
| | TypeScript | 5.x | Tipado estático |
| | Vite | 5.x | Build rápido y servidor de desarrollo |
| | Redux Toolkit | 2.x | Estado global |
| | React‑Router | 6.x | Navegación SPA |
| **Backend (Node.js)** | Node.js | 20.x | Entorno de ejecución |
| | Express | 4.x | API REST |
| | TypeORM | 0.3.x | ORM para PostgreSQL |
| | PostgreSQL | 15.x | Base de datos relacional |
| **Backend (Python)** | Python | 3.12 | Lenguaje de scripting, IA y procesamiento de datos |
| | FastAPI | 0.110 | Framework web de alto rendimiento |
| | MediaPipe | 0.10 | Procesamiento de video y visión por computadora |
| | PyTorch | 2.3 | Aprendizaje profundo |
| | gTTS (TTS) | 2.5 | Generación de voz a partir de texto |
| **Testing** | Jest | 29.x | Pruebas unitarias e integración (JS/TS) |
| | React Testing Library | 14.x | Pruebas de componentes React |
| | PyTest | 8.2 | Pruebas para código Python |
| **Control de calidad** | ESLint | 8.x | Linter para JavaScript/TypeScript |
| | Prettier | 3.x | Formateador automático |
| | Flake8 | 7.1 | Linter para Python |
| **Gestión de dependencias** | npm | 10.x | Gestor de paquetes JavaScript |
| | pip | 24.x | Gestor de paquetes Python |
| **Contenedores** | Docker | 27.x | Imagenes para despliegue |
| **CI/CD** | GitHub Actions | – | Pipelines automáticas (lint, tests, build, deploy) |
| **Documentación** | Markdown | – | `README.md`, `docs/` |
| **Licencias** | MIT | – | Licencia del proyecto |

### Frameworks y librerías destacadas
- **React** (hooks, context, functional components)
- **Redux Toolkit** (slices, async thunks)
- **Express** (middleware, routing)
- **TypeORM** (entities, migrations)
- **FastAPI** (rutas rápidas, documentación automática OpenAPI)
- **MediaPipe** (detección de gestos, procesamiento de video)
- **PyTorch** (modelos de aprendizaje profundo)
- **Jest** + **React Testing Library** (pruebas de unidad y UI)
- **ESLint** + **Prettier** (lint‑fix y formateo)
- **Flake8** (lint para Python)

### Protocolos y estándares
| Protocolo / Estándar | Uso en el proyecto |
|----------------------|--------------------|
| **HTTPS** | Todas las comunicaciones cliente‑servidor están cifradas. |
| **REST** | API expuesta por Express y FastAPI (`/api/v1/...`). |
| **CORS** | Restricción de orígenes permitidos. |
| **OAuth 2.0 (opcional)** | Autenticación externa (ej. Google Sign‑In). |
| **OpenAPI 3.0** | Especificación automática de la API (FastAPI genera docs). |
| **JSON Schema** | Validación de payloads en el backend. |
| **SPDX** | Identificador de licencia en los archivos fuente. |

### Metodología de desarrollo
- **Scrum ligero**: Sprints de 2 semanas, daily stand‑up de 15 min, backlog en GitHub Projects.
- **TDD**: Pruebas antes de la lógica de negocio (Jest y PyTest).
- **CI/CD**: Cada push corre lint, tests y build; despliegue automático a entorno de staging mediante GitHub Actions + Docker.
- **Control de versiones**: Git con ramas `feature/*`, `develop`, `main`; flujo similar a Git‑Flow.

### Herramientas de documentación y gestión
| Herramienta | Propósito |
|------------|-----------|
| **GitHub Projects** | Gestión de tareas, sprint backlog |
| **GitHub Issues** | Registro de bugs y mejoras |
| **README.md** | Descripción del proyecto, cómo ejecutar y contribuir |
| **docs/** | Guías de arquitectura, normas de seguridad y privacidad |
| **CHANGELOG.md** | Historial de versiones |

### Dependencias de desarrollo (devDependencies)
- `@types/node`, `@types/react`, `@types/jest`
- `ts-node`, `nodemon`
- `eslint-config-prettier`, `eslint-plugin-react`
- `husky` (git hooks para lint)
- `pytest`, `pytest‑asyncio`

### Dependencias de producción (dependencies)
- `react`, `react-dom`
- `react-router-dom`
- `@reduxjs/toolkit`, `react-redux`
- `express`, `cors`
- `pg`, `typeorm`
- `fastapi`, `uvicorn`
- `mediapipe`, `torch`, `gtts`
- `dotenv`

---

*Documento listo para exportarse a PDF.*