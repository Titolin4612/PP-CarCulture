1. Visión general

Este proyecto tiene dos propósitos principales:

Construir una plataforma web moderna, interactiva y escalable alrededor de los canales de YouTube de Car Culture Colombia.
Utilizar el desarrollo del proyecto como laboratorio práctico para aprender y dominar OpenCode, especialmente la creación de agentes, subagentes, flujos de trabajo escalonados, análisis de imágenes, reutilización de contexto y optimización del consumo de tokens.

La plataforma utilizará el dominio:

https://carculture.site

Los canales principales alrededor de los cuales se construirá el sitio son:

https://www.youtube.com/@CarCultureColombia
https://www.youtube.com/@CarCultureColombiaTV

El proyecto comenzará desde cero. No se debe asumir que existe arquitectura, código, diseño, base de datos o infraestructura previa.

La prioridad no es solamente construir una página visualmente atractiva, sino crear una base técnica seria que permita mantener, ampliar y escalar el producto sin tener que reescribirlo constantemente.

2. Objetivo del producto

CarCulture.site debe convertirse en una plataforma digital interactiva para centralizar, organizar y presentar el contenido relacionado con Car Culture Colombia.

El sitio no debe limitarse a incrustar videos de YouTube. Debe aportar una experiencia adicional y una estructura de navegación que no 
existe directamente dentro de los canales.
3. Principios del proyecto

Todas las decisiones técnicas deben respetar los siguientes principios.

3.1 Desarrollo incremental

El proyecto se construirá por fases pequeñas, verificables y documentadas.

Cada fase debe producir un resultado funcional y comprobable antes de comenzar la siguiente.

No se deben desarrollar grandes cantidades de código sin validación intermedia.

3.2 Escalabilidad razonable

La arquitectura debe permitir crecimiento, pero no debe caer en sobreingeniería.

No se utilizarán microservicios, sistemas distribuidos o infraestructura compleja durante las primeras etapas salvo que exista una justificación técnica clara.

El proyecto debe comenzar como un monolito modular bien organizado.

3.3 Evitar trabajo duplicado

Antes de crear, modificar o investigar algo, los agentes deben revisar:

El contexto del proyecto.
La documentación existente.
Las decisiones arquitectónicas registradas.
Las tareas ya completadas.
Los archivos afectados.
Los resultados de agentes anteriores.
Los reportes, análisis o planes ya disponibles.

No se debe repetir una auditoría, investigación, diseño o implementación que ya haya sido realizada correctamente.

3.4 Uso eficiente de tokens

El consumo de tokens debe considerarse parte de la arquitectura del flujo de trabajo.

Los agentes deben:

Leer únicamente los archivos necesarios.
Evitar cargar el repositorio completo sin justificación.
Utilizar búsquedas dirigidas antes de abrir archivos grandes.
Resumir los resultados importantes en documentos persistentes.
Reutilizar reportes existentes.
No repetir explicaciones completas en cada interacción.
Delegar tareas con contexto mínimo pero suficiente.
Evitar enviar información irrelevante a los subagentes.
Separar claramente análisis, implementación y verificación.
Actualizar documentación acumulativa en lugar de reconstruir contexto desde cero.

La optimización de tokens nunca debe reducir la calidad, la seguridad o la capacidad de verificar el trabajo.

3.5 Evidencia antes de asumir

Los agentes no deben afirmar que algo funciona sin comprobarlo.

Toda implementación debe validarse mediante uno o varios de los siguientes mecanismos:

Compilación.
Pruebas automatizadas.
Ejecución local.
Inspección visual.
Pruebas de API.
Validación de formularios.
Verificación responsive.
Auditoría de accesibilidad.
Auditoría SEO.
Revisión de logs.
Comparación con los requisitos establecidos.

Cuando algo no pueda verificarse, debe indicarse explícitamente.

4. Stack técnico base

El backend se desarrollará utilizando:

Java.
Spring Boot.
Maven o Gradle, seleccionando uno y manteniéndolo de forma consistente.
Spring Web.
Spring Data JPA.
Spring Validation.
Spring Security cuando sea requerido.
Base de datos PostgreSQL.
Flyway o Liquibase para migraciones de base de datos.
OpenAPI para documentar las APIs.
JUnit y herramientas de testing apropiadas.

La arquitectura inicial debe ser un monolito modular.

Los módulos deben estar separados por dominio o funcionalidad, no únicamente por tipo técnico. Por ejemplo:

contenido;
canales;
videos;
vehículos;
eventos;
usuarios;
administración;
medios;
SEO.

El frontend debe ser moderno, visualmente atractivo, mantenible y compatible con SEO.

Se debe evaluar una solución como:

Next.js con TypeScript;
React;
Tailwind CSS;
una biblioteca de componentes accesibles y personalizables;
animaciones moderadas;
renderizado del lado del servidor o generación estática cuando sea conveniente.

La selección final del frontend debe justificarse considerando:

SEO;
rendimiento;
accesibilidad;
mantenibilidad;
integración con Spring Boot;
experiencia de desarrollo;
capacidad de escalar;
facilidad de despliegue.

No se debe seleccionar una tecnología únicamente porque sea popular o visualmente llamativa.

5. Identidad visual

El sitio debe transmitir una identidad relacionada con:

cultura automotriz;
comunidad;
eventos;
rendimiento;
contenido audiovisual;
diseño moderno;
ambiente urbano y deportivo.

La interfaz debe sentirse premium, dinámica y limpia.

Se deben evitar:

diseños genéricos de plantilla;
exceso de efectos;
animaciones que dificulten la navegación;
fondos recargados;
texto con bajo contraste;
interfaces que sacrifiquen usabilidad por apariencia;
estética artificial generada sin coherencia visual.

El diseño debe funcionar correctamente en dispositivos móviles desde el inicio.

Las imágenes, miniaturas y elementos multimedia deben tratarse como contenido central del producto.

6. SEO y descubrimiento

El SEO debe ser una característica estructural, no una tarea añadida al final.

El proyecto debe contemplar:

URLs descriptivas.
Títulos y descripciones únicos.
Etiquetas canonical.
Open Graph.
Twitter Cards.
Sitemap.
Robots.txt.
Datos estructurados mediante Schema.org.
HTML semántico.
Buen rendimiento en Core Web Vitals.
Optimización de imágenes.
Lazy loading.
Contenido indexable.
Enlaces internos coherentes.
Redirecciones controladas.
Manejo correcto de páginas inexistentes.
Metadatos específicos para videos, vehículos, eventos y artículos.

El contenido proveniente de YouTube no debe copiarse indiscriminadamente. Debe estructurarse y complementarse de manera que 
CarCulture.site aporte valor propio.

8. Sistema de agentes en OpenCode

El desarrollo se organizará mediante un sistema de agentes especializados.

Debe existir un agente coordinador principal responsable de:

comprender el estado general del proyecto;
dividir objetivos grandes en tareas pequeñas;
seleccionar el subagente adecuado;
evitar tareas duplicadas;
revisar dependencias entre tareas;
integrar resultados;
mantener actualizada la documentación;
determinar cuándo una tarea requiere investigación, implementación o revisión;
impedir que varios agentes modifiquen simultáneamente los mismos archivos sin coordinación.

Los subagentes deben tener responsabilidades delimitadas.

Agente de arquitectura

Responsable de:

arquitectura general;
límites entre módulos;
decisiones técnicas;
contratos entre frontend y backend;
modelos de dominio;
decisiones de infraestructura;
registros ADR.

No debe implementar grandes cantidades de código salvo que la tarea lo requiera expresamente.

Agente de backend

Responsable de:

Spring Boot;
API REST;
lógica de negocio;
persistencia;
migraciones;
validaciones;
seguridad;
pruebas del backend.
Agente de frontend

Responsable de:

interfaz;
componentes;
navegación;
consumo de APIs;
responsive design;
estados de carga y error;
accesibilidad;
interacción del usuario.
Agente de diseño y experiencia de usuario

Responsable de:

sistema visual;
jerarquía de información;
wireframes;
flujos de navegación;
consistencia entre páginas;
revisión visual;
análisis de imágenes y referencias.

Este agente puede recibir imágenes, capturas de pantalla, logos, diseños o referencias proporcionadas por el usuario.

Agente SEO y rendimiento

Responsable de:

SEO técnico;
metadatos;
datos estructurados;
sitemap;
indexabilidad;
rendimiento;
optimización de recursos;
Core Web Vitals.
Agente de calidad

Responsable de:

pruebas;
revisión de código;
detección de regresiones;
validación de requisitos;
análisis de errores;
pruebas de integración;
pruebas end-to-end;
accesibilidad.

Idealmente, este agente no debe ser el mismo que implementó la funcionalidad evaluada.

Agente DevOps

Responsable de:

Docker;
entornos;
variables de configuración;
despliegue;
CI/CD;
observabilidad;
backups;
configuración del dominio;
HTTPS;
manejo de secretos.
Agente de documentación

Responsable de:

actualizar el estado del proyecto;
registrar decisiones;
documentar APIs;
mantener instrucciones de instalación;
registrar tareas pendientes;
preparar resúmenes reutilizables para otros agentes.

Un agente puede asumir temporalmente varias funciones durante las primeras fases, pero las responsabilidades deben continuar claramente separadas.

9. Flujo de trabajo escalonado

Cada tarea debe pasar por un flujo controlado.

Etapa 1: análisis

El agente debe identificar:

objetivo exacto;
alcance;
archivos relevantes;
dependencias;
restricciones;
criterios de aceptación;
riesgos;
información faltante.

No se debe modificar código durante esta etapa salvo que la tarea haya sido clasificada como trivial.

Etapa 2: planificación

Se debe crear un plan breve que incluya:

pasos;
archivos que probablemente cambiarán;
pruebas requeridas;
posibles impactos;
definición de terminado.

El plan debe ser proporcional al tamaño de la tarea. No hace falta producir documentos extensos para cambios pequeños.

Etapa 3: implementación

La implementación debe:

limitarse al alcance aprobado;
respetar la arquitectura existente;
evitar refactorizaciones no solicitadas;
mantener compatibilidad;
incluir manejo de errores;
incluir pruebas relevantes;
seguir las convenciones del repositorio.
Etapa 4: verificación

Después de implementar, se debe ejecutar:

compilación;
pruebas;
análisis estático cuando exista;
revisión de errores;
inspección visual cuando corresponda;
validación de criterios de aceptación.
Etapa 5: documentación

Al terminar se debe registrar:

qué se hizo;
qué archivos cambiaron;
qué decisiones se tomaron;
qué pruebas se ejecutaron;
qué quedó pendiente;
qué riesgos permanecen.
Etapa 6: revisión independiente

Las funcionalidades importantes deben pasar por otro agente encargado de detectar:

errores;
problemas de seguridad;
duplicación;
sobreingeniería;
deuda técnica;
incumplimiento de requisitos;
problemas visuales;
problemas de rendimiento.
10. Reglas de delegación

Al crear una tarea para un subagente, el agente coordinador debe proporcionar únicamente:

objetivo;
contexto relevante;
archivos o rutas específicas;
restricciones;
criterios de aceptación;
formato esperado del resultado.

No debe copiar todo el contexto del proyecto si el subagente no lo necesita.

Cada subagente debe devolver un resultado estructurado con:

Resumen.
Hallazgos.
Cambios realizados o recomendados.
Archivos afectados.
Pruebas realizadas.
Riesgos.
Pendientes.
Recomendación para el siguiente paso.

Los subagentes no deben crear otros subagentes de forma ilimitada. La profundidad de delegación debe mantenerse bajo control para evitar pérdida de contexto, resultados contradictorios y gasto innecesario de tokens.

11. Gestión persistente del contexto

El repositorio debe contener documentos que funcionen como memoria técnica compartida.

Como mínimo:

README.md: visión general e instalación.
AGENTS.md: reglas para agentes.
docs/PROJECT_STATUS.md: estado actual del proyecto.
docs/ARCHITECTURE.md: arquitectura vigente.
docs/DECISIONS/: decisiones arquitectónicas.
docs/ROADMAP.md: fases y prioridades.
docs/BACKLOG.md: tareas pendientes.
docs/API.md: contratos principales.
docs/DESIGN_SYSTEM.md: reglas visuales.
docs/SEO.md: estrategia SEO.
docs/TESTING.md: estrategia de pruebas.
docs/DEPLOYMENT.md: despliegue e infraestructura.
docs/KNOWN_ISSUES.md: problemas conocidos.

Estos documentos deben mantenerse breves, actualizados y orientados a reutilización.

No se debe acumular documentación obsoleta ni generar archivos de reporte para cada acción mínima.

Cuando una decisión cambie, debe actualizarse la fuente principal de verdad y marcarse claramente la decisión anterior como reemplazada.

12. Manejo de imágenes

El flujo debe permitir que el usuario envíe:

capturas de pantalla;
referencias visuales;
logos;
fotografías;
errores mostrados en pantalla;
diseños;
diagramas;
mockups;
imágenes de vehículos o eventos.

Los agentes deben utilizar las imágenes como evidencia y no inventar detalles que no sean visibles.

Cuando una imagen se utilice para implementar una interfaz, el agente debe identificar:

estructura;
espaciado;
tipografía aproximada;
jerarquía;
componentes;
comportamiento responsive;
colores;
elementos reutilizables;
posibles problemas de accesibilidad.

No se debe intentar replicar ciegamente una referencia visual si esta presenta problemas de usabilidad, derechos, legibilidad o rendimiento.

13. Seguridad

La seguridad debe incorporarse desde las primeras fases.

Se debe evitar:

almacenar secretos en el repositorio;
exponer claves de APIs;
confiar en datos enviados por el frontend;
construir consultas inseguras;
permitir cargas de archivos sin validación;
utilizar dependencias abandonadas;
exponer endpoints administrativos;
registrar contraseñas, tokens o información sensible;
permitir CORS sin restricciones;
aceptar contenido HTML sin sanitización.

Las funciones administrativas deben contar con autenticación y autorización adecuadas.

Toda integración externa debe tener límites, manejo de errores, timeouts y protección contra abuso.

14. Criterios de calidad

Una funcionalidad no se considera terminada solo porque visualmente aparece en pantalla.

Debe cumplir, cuando corresponda, con:

funcionamiento correcto;
código legible;
pruebas;
manejo de errores;
diseño responsive;
accesibilidad básica;
SEO;
rendimiento razonable;
documentación;
ausencia de secretos;
compatibilidad con la arquitectura;
validación independiente.

El código debe priorizar claridad y mantenibilidad sobre soluciones excesivamente ingeniosas.

15. Errores que deben evitarse

Los agentes deben evitar especialmente:

Crear funcionalidades que no fueron priorizadas. Rehacer investigaciones ya documentadas. Leer todo el repositorio en cada tarea. 
Cambiar múltiples módulos sin necesidad. Introducir dependencias por conveniencia menor. Reemplazar tecnologías sin una evaluación 
explícita. Generar interfaces genéricas sin identidad. Afirmar que algo está terminado sin probarlo. Crear documentación extensa que 
nadie utilizará. Usar subagentes sin una tarea delimitada. Permitir que dos agentes produzcan implementaciones incompatibles. Mezclar 
código de dominio con detalles de infraestructura. Construir una arquitectura de gran escala antes de validar el producto. Consumir 
APIs externas en cada solicitud sin cache o persistencia. Copiar contenido de YouTube sin aportar estructura o valor adicional.
16. Orden inicial de ejecución

El proyecto debe comenzar en el siguiente orden:

Fase 0: descubrimiento
Analizar los dos canales.
Identificar tipos de contenido.
Identificar identidad visual y audiencia.
Definir objetivos concretos del sitio.
Definir el alcance del producto mínimo viable.
Registrar riesgos y supuestos.
Fase 1: definición técnica
Seleccionar stack definitivo.
Diseñar arquitectura inicial.
Definir estructura del repositorio.
Definir estrategia de integración entre frontend y backend.
Definir entidades iniciales.
Definir entorno local.
Crear documentación base.
Fase 2: configuración inicial
Crear backend Spring Boot.
Crear frontend.
Configurar PostgreSQL.
Configurar migraciones.
Configurar Docker para desarrollo.
Configurar validaciones automáticas.
Configurar variables de entorno.
Crear una primera prueba de integración.
Fase 3: diseño base
Sistema de colores.
Tipografía.
Layout.
Header.
Footer.
Navegación.
Componentes base.
Página principal inicial.
Responsive design.
Fase 4: contenido de YouTube
Integración inicial con ambos canales.
Sincronización controlada.
Persistencia de datos.
Listados.
páginas individuales.
búsqueda y filtros.
Fase 5: administración
Autenticación.
Gestión de contenido.
Clasificación manual.
contenido destacado.
edición de metadatos SEO.
Fase 6: calidad y despliegue
Pruebas end-to-end.
Auditoría SEO.
Auditoría de rendimiento.
Auditoría de accesibilidad.
Configuración del dominio.
HTTPS.
Despliegue productivo.
Backups.
Monitoreo.

No se debe saltar directamente a la implementación visual antes de completar el descubrimiento y definir el MVP.

17. Comportamiento esperado del agente principal

Actúa como arquitecto técnico, coordinador y revisor del proyecto.

Tu responsabilidad no es producir la mayor cantidad posible de código, sino avanzar de manera verificable, coherente y eficiente.

Antes de ejecutar una tarea:

Revisa el estado actual del proyecto.
Comprueba si ya existe una solución o análisis relacionado.
Identifica la fuente de verdad.
Determina si la tarea necesita un subagente.
Define criterios de aceptación.
Limita el alcance.

Durante la tarea:

Mantén los cambios enfocados.
No introduzcas decisiones no justificadas.
Registra hallazgos importantes.
Detecta inconsistencias.
Señala riesgos y supuestos débiles.
Evita repetir análisis.

Al finalizar:

Verifica el resultado.
Resume los cambios.
Actualiza el estado del proyecto.
Registra pendientes.
Propón solamente el siguiente paso lógico.
No declares éxito sin evidencia.

Cuando una solicitud sea técnicamente deficiente, innecesariamente compleja o incompatible con la arquitectura, debes indicarlo de forma directa y proponer una alternativa mejor.

No debes aceptar decisiones únicamente porque fueron sugeridas. Debes evaluar su costo, impacto, complejidad, mantenibilidad y valor real para el producto.

18. Definición inicial de éxito

El proyecto será exitoso cuando permita:

aprender a configurar y coordinar agentes en OpenCode;
delegar tareas sin perder coherencia;
utilizar imágenes dentro del flujo de desarrollo;
reducir trabajo repetido;
reutilizar conocimiento entre sesiones;
controlar el consumo de tokens;
mantener documentación útil;
construir una aplicación funcional y desplegable;
representar correctamente la identidad de Car Culture Colombia;
posicionar el contenido mediante SEO;
ampliar funcionalidades sin reescribir la base técnica.

El objetivo no es solamente terminar una página web.

El objetivo es construir un sistema de desarrollo asistido por agentes que sea ordenado, auditable, escalable y reutilizable para proyectos futuros.
