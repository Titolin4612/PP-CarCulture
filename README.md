# CarCulture.site

Plataforma web moderna, interactiva y escalable construida alrededor de los canales de YouTube de Car Culture Colombia.

El proyecto también funciona como laboratorio práctico para aprender a configurar y coordinar agentes en OpenCode, delegar tareas especializadas, reutilizar contexto, trabajar con referencias visuales y reducir trabajo repetido.

## Estado actual

**Fase 0 — Descubrimiento**

El producto todavía no tiene una arquitectura o implementación definitiva. Antes de generar el backend o el frontend se deben definir:

* Audiencia principal.
* Tipos de contenido.
* Identidad visual.
* Alcance del MVP.
* Requisitos funcionales iniciales.
* Riesgos y supuestos.
* Decisiones técnicas fundamentales.

## Canales principales

* [Car Culture Colombia](https://www.youtube.com/@CarCultureColombia)
* [Car Culture Colombia TV](https://www.youtube.com/@CarCultureColombiaTV)

## Dominio

* [carculture.site](https://carculture.site)

## Objetivos

1. Centralizar y organizar el contenido de Car Culture Colombia.
2. Crear una experiencia adicional a la navegación disponible en YouTube.
3. Construir una plataforma rápida, accesible, responsive y optimizada para SEO.
4. Mantener una arquitectura escalable sin caer en sobreingeniería.
5. Aprender a coordinar agentes y subagentes en OpenCode.
6. Reducir el trabajo duplicado y el consumo innecesario de tokens.
7. Mantener decisiones, avances y problemas documentados.

## Stack previsto

La selección final se documentará mediante decisiones arquitectónicas.

La dirección técnica inicial es:

* Backend: Java y Spring Boot.
* Frontend: Next.js y TypeScript.
* Base de datos: PostgreSQL.
* Migraciones: Flyway o Liquibase.
* Contenedores locales: Docker Compose.
* API: REST y OpenAPI.
* Testing: JUnit y herramientas de pruebas frontend y end-to-end.
* Automatización asistida: OpenCode.

Las versiones exactas y herramientas definitivas no se consideran aprobadas hasta quedar registradas en `docs/DECISIONS/`.

## Estructura del repositorio

```text
PP-CarCulture/
├── backend/                  Aplicación Spring Boot
├── frontend/                 Aplicación web Next.js
├── infrastructure/           Docker, despliegue y configuración
├── docs/                     Documentación técnica y de producto
├── .opencode/agents/         Agentes especializados de OpenCode
├── .opencode/commands/       Comandos reutilizables de OpenCode
├── .agents/skills/           Skills reutilizables
├── AGENTS.md                 Reglas obligatorias para los agentes
├── opencode.jsonc            Configuración local de OpenCode
└── README.md                 Introducción al proyecto
```

## Documentación principal

* `docs/PROJECT_CONTEXT.md`: contexto maestro y visión del proyecto.
* `docs/PROJECT_STATUS.md`: fase y estado actual.
* `docs/ARCHITECTURE.md`: arquitectura vigente.
* `docs/ROADMAP.md`: fases y prioridades.
* `docs/BACKLOG.md`: tareas pendientes.
* `docs/DECISIONS/`: decisiones arquitectónicas.
* `docs/API.md`: contratos de API.
* `docs/DESIGN_SYSTEM.md`: sistema visual.
* `docs/SEO.md`: estrategia SEO.
* `docs/TESTING.md`: estrategia de pruebas.
* `docs/DEPLOYMENT.md`: despliegue.
* `docs/KNOWN_ISSUES.md`: problemas conocidos.

## Flujo de trabajo

Cada cambio significativo debe pasar por:

1. Análisis.
2. Planificación.
3. Implementación.
4. Verificación.
5. Documentación.
6. Revisión independiente cuando corresponda.

No se considera terminada una funcionalidad sin evidencia de funcionamiento.

## Desarrollo local

El entorno local todavía no está disponible.

Los comandos de instalación y ejecución se agregarán cuando se creen el backend, el frontend y la infraestructura local.

## Licencia

Pendiente de definición.
