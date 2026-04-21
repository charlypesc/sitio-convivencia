# PRD — Sitio Vitrina: Convivencia en Escuela

> **Documento de Requerimientos del Producto**
> Versión 1.0 — Marzo 2026
> Propósito: Definir arquitectura de contenido, copy y estructura del sitio vitrina para uso comercial/institucional.

---

## 1. Resumen del Producto

| Campo                   | Contenido                                                                                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre del producto** | Convivencia en Escuela                                                                                                                                                                              |
| **Tagline principal**   | Gestiona la convivencia escolar. Transforma tu establecimiento.                                                                                                                                     |
| **Tagline alternativo** | Todo lo que necesitas para una convivencia escolar sana, en un solo lugar.                                                                                                                          |
| **Descripción corta**   | Plataforma digital integral para la gestión de la convivencia escolar, diseñada para establecimientos educacionales chilenos.                                                                       |
| **Propuesta de valor**  | Centraliza el registro, seguimiento y resolución de situaciones de convivencia escolar, cumpliendo con los protocolos del Mineduc y reduciendo el trabajo administrativo del equipo de convivencia. |

---

## 2. Audiencia Objetivo

### Perfiles de usuario del sitio (quiénes visitarán la vitrina)

1. **Directores y Jefes de UTP** — Buscan herramientas para mejorar indicadores de convivencia y cumplir con normativas del Mineduc.
2. **Encargados de Convivencia Escolar** — Necesitan organizar casos, protocolos y registros de manera eficiente.
3. **Inspectores** — Requieren una forma ágil de reportar y hacer seguimiento de situaciones.
4. **Administradores de DAEM / Corporaciones Municipales** — Gestionan múltiples establecimientos y necesitan visibilidad centralizada.
5. **Profesores Jefe** — Quieren acceder al historial de sus estudiantes y gestionar reuniones.

---

## 3. Arquitectura del Sitio Vitrina

El sitio tendrá **10 secciones** organizadas en flujo de scroll (one-pager) con navegación fija arriba.

```
[NAVBAR]
  → Inicio | Funcionalidades | Para quién | Cómo funciona | Contacto

[S1] HERO
[S2] EL PROBLEMA
[S3] QUÉ ES
[S4] FUNCIONALIDADES (cards)
[S5] PARA QUIÉN ES (roles)
[S6] CÓMO FUNCIONA (pasos)
[S7] IMPACTO Y RESULTADOS
[S8] TESTIMONIOS
[S9] PREGUNTAS FRECUENTES
[S10] CONTACTO / CTA FINAL
[FOOTER]
```

---

## 4. Copy por Sección

---

### SECCIÓN 1 — HERO / PORTADA

**Headline:**

> Gestiona la convivencia escolar de forma simple, ordenada y efectiva.

**Subtítulo:**

> Convivencia en Escuela es la plataforma que necesita tu equipo para registrar, hacer seguimiento y resolver situaciones de convivencia — cumpliendo los protocolos del Mineduc desde el primer día.

**CTA Principal:**

> Solicitar una Demo

**CTA Secundario:**

> Conocer más

**Nota visual:**

> [LOGO] | [IMAGEN HERO — Dashboard de la plataforma o captura principal de la app]

---

### SECCIÓN 2 — EL PROBLEMA QUE RESOLVEMOS

**Título de sección:**

> El registro manual ya no alcanza

**Introducción:**

> Los equipos de convivencia escolar en Chile enfrentan diariamente una carga administrativa enorme: registros en papel, planillas Excel desactualizadas, actas de reuniones dispersas y protocolos que no siempre se cumplen de manera trazable.

**Puntos de dolor (cards o lista):**

1. **Registros desorganizados**
   Los incidentes, intervenciones y acuerdos quedan en cuadernos o archivos sueltos que nadie puede revisar fácilmente.

2. **Falta de seguimiento real**
   Una situación se registra, pero no hay forma ágil de hacer seguimiento al caso semanas después.

3. **Protocolos incompletos**
   Cuando hay una situación grave, no siempre está claro qué protocolo aplicar ni quién debe actuar.

4. **Sin visibilidad para la dirección**
   Los directivos no tienen acceso en tiempo real al estado de los casos de convivencia del establecimiento.

5. **Tiempo perdido en papeleo**
   El equipo gasta horas en digitalizar información que podría registrarse directamente en el momento.

---

### SECCIÓN 3 — QUÉ ES CONVIVENCIA EN ESCUELA

**Título de sección:**

> Una plataforma hecha para la realidad chilena

**Texto principal:**

> Convivencia en Escuela es un sistema de gestión integral para equipos de convivencia escolar. Fue diseñado específicamente para establecimientos educacionales chilenos, alineado con los marcos normativos del Ministerio de Educación y las necesidades reales de inspectores, coordinadores y directivos.

**Texto secundario:**

> Desde el registro de una intervención hasta la generación de un acta de reunión, todo queda documentado, trazado y disponible para quienes lo necesitan — en el momento en que lo necesitan.

**Puntos destacados:**

- Diseñado para establecimientos educacionales chilenos
- Alineado con protocolos Mineduc
- Acceso por roles: directivos, inspectores, profesores y coordinadores
- Registro, seguimiento y reportes en un solo lugar
- Disponible desde cualquier dispositivo con conexión a internet

**[IMAGEN — Captura del panel principal / módulos de la app]**

---

### SECCIÓN 4 — FUNCIONALIDADES PRINCIPALES

**Título de sección:**

> Todo lo que necesita tu equipo, integrado

**Subtítulo:**

> Ocho módulos diseñados para cubrir el ciclo completo de gestión de convivencia escolar.

---

#### CARD 1 — Búsqueda de Estudiantes

**Ícono sugerido:** lupa / persona
**Color:** #05b348 (verde)
**Título:** Búsqueda inteligente de estudiantes
**Descripción:**
Encuentra a cualquier estudiante por RUT o nombre en segundos. Accede de inmediato a su historial de intervenciones, reuniones y reportes registrados en el sistema.

---

#### CARD 2 — Registro de Intervenciones

**Ícono sugerido:** lápiz / formulario
**Color:** #1375f5 (azul)
**Título:** Registro estructurado de intervenciones
**Descripción:**
Documenta cada intervención paso a paso: tipo de situación, participantes involucrados, acciones tomadas y acuerdos. Todo queda guardado con fecha, hora y responsable.

---

#### CARD 3 — Seguimiento de Casos

**Ícono sugerido:** trayectoria / flecha circular
**Color:** #0fa6cc (azul claro)
**Título:** Seguimiento continuo de estudiantes
**Descripción:**
Gestiona la lista de estudiantes en seguimiento activo. Agrega notas de evolución, actualiza el estado del caso y mantén al equipo informado sobre los avances.

---

#### CARD 4 — Reuniones y Actas

**Ícono sugerido:** calendario / personas
**Color:** #088d8d (teal)
**Título:** Reuniones y actas digitales
**Descripción:**
Registra actas de reuniones de convivencia, incluyendo asistentes, acuerdos y compromisos. También gestiona visitas domiciliarias y otros tipos de encuentros con apoderados.

---

#### CARD 5 — Protocolos de Actuación

**Ícono sugerido:** escudo / documento
**Color:** #3f51b5 (índigo)
**Título:** Gestión de protocolos
**Descripción:**
Crea y administra protocolos de actuación para distintas situaciones: bullying, violencia, abuso, situaciones de vulnerabilidad y más. Aplica el protocolo correcto cuando más se necesita.

---

#### CARD 6 — Inspectoría y Reportes

**Ícono sugerido:** campana / alerta
**Color:** #10ce98 (verde menta)
**Título:** Inspectoría y reportes de incidentes
**Descripción:**
Los inspectores pueden registrar reportes de incidentes directamente desde la plataforma y enviar notificaciones al equipo de coordinación. Sistema de estados: pendiente, en revisión, archivado.

---

#### CARD 7 — Cuestionarios y Encuestas

**Ícono sugerido:** lista con check / formulario
**Color:** #ab2b9a (púrpura)
**Título:** Cuestionarios y encuestas internas
**Descripción:**
Diseña encuestas y cuestionarios para estudiantes o funcionarios. Recibe respuestas en línea y analiza los resultados para tomar decisiones informadas sobre la convivencia del establecimiento.

---

#### CARD 8 — Administración y Roles

**Ícono sugerido:** engranaje / personas con roles
**Color:** #607d8b (gris azulado)
**Título:** Administración completa del establecimiento
**Descripción:**
Gestiona usuarios, perfiles y permisos. Registra funcionarios, estudiantes y cursos. Configura el establecimiento y controla quién accede a qué información dentro del sistema.

---

### SECCIÓN 5 — PARA QUIÉN ES

**Título de sección:**

> Diseñado para cada rol del equipo escolar

**Subtítulo:**

> Cada persona en tu establecimiento tiene acceso exactamente a lo que necesita, sin complejidad.

---

**ROL 1 — Coordinador/a de Convivencia**

> El centro de operaciones. Tiene visibilidad total de casos, seguimientos, protocolos y reuniones. Puede gestionar todos los módulos y generar reportes de estado.

**ROL 2 — Inspector/a**

> Registra incidentes directamente desde la plataforma, envía alertas al equipo de coordinación y hace seguimiento al estado de cada reporte.

**ROL 3 — Profesor/a Jefe**

> Accede al historial de sus estudiantes, visualiza los cursos a su cargo y registra observaciones relevantes para el seguimiento.

**ROL 4 — Directivo / UTP**

> Tiene visión ejecutiva del establecimiento: indicadores de convivencia, casos activos y estado general del clima escolar.

**ROL 5 — Administrador**

> Gestiona la configuración del sistema: usuarios, permisos, cursos, funcionarios y datos del establecimiento.

**[IMAGEN — Captura de la pantalla de roles o panel de administración]**

---

### SECCIÓN 6 — CÓMO FUNCIONA

**Título de sección:**

> En 3 pasos, tu equipo ya está operando

---

**PASO 1 — Configuración inicial**
**Ícono:** ajustes / check

> Registramos tu establecimiento, cargamos los cursos, funcionarios y estudiantes. En pocos minutos, el sistema refleja la realidad de tu colegio.

**PASO 2 — Capacitación y onboarding**
**Ícono:** video / persona frente a pantalla

> Tu equipo accede a tutoriales integrados en la plataforma. Cada rol tiene un recorrido específico para aprender lo que necesita en el día a día.

**PASO 3 — Operación diaria**
**Ícono:** cohete / gráfico en alza

> El equipo registra, hace seguimiento y gestiona la convivencia escolar directamente desde la plataforma — desde cualquier dispositivo, en cualquier momento.

**[VIDEO — Video demo de la plataforma]**

---

### SECCIÓN 7 — IMPACTO Y RESULTADOS

**Título de sección:**

> Lo que cambia cuando tienes todo en orden

**Subtítulo:**

> Establecimientos que usan Convivencia en Escuela reportan mejoras concretas en su gestión cotidiana.

**Métricas / Beneficios (placeholders para reemplazar con datos reales):**

- **-60%** en tiempo dedicado a registro y documentación manual
- **+80%** de casos con seguimiento completado en el plazo definido
- **100%** de protocolos trazables y con historial de acciones
- **3x** más rápido el acceso al historial de un estudiante
- **Cero papeles** perdidos: todo queda registrado digitalmente con fecha y responsable

**Texto de cierre:**

> El impacto más importante no se mide en números: es poder responder a tiempo ante una situación crítica, con toda la información disponible y el equipo alineado.

---

### SECCIÓN 9 — PREGUNTAS FRECUENTES

**Título de sección:**

> Preguntas frecuentes

---

**¿Es necesario instalar algo en los computadores del colegio?**
No. Convivencia en Escuela es una aplicación web. Solo necesitas un navegador actualizado y conexión a internet.

**¿Cuánto tiempo tarda la implementación?**
La configuración inicial del establecimiento toma entre 1 y 3 días hábiles. La capacitación del equipo puede realizarse en una jornada.

**¿Qué pasa con la información de los estudiantes? ¿Es segura?**
Sí. Los datos están alojados en servidores seguros y el acceso está controlado por roles. Solo el personal autorizado puede ver la información de los estudiantes.

**¿Se puede usar desde el celular?**
Sí, la plataforma es accesible desde cualquier dispositivo con navegador: computador, tablet o smartphone.

**¿Están alineados con los protocolos del Mineduc?**
Sí. Los módulos de protocolos y registro están diseñados considerando los marcos normativos del Ministerio de Educación de Chile.

**¿Qué tipos de establecimientos pueden usarlo?**
La plataforma está diseñada para colegios de cualquier dependencia: municipales, particulares subvencionados y particulares pagados.

**¿Puedo gestionar varios establecimientos desde una sola cuenta?**
Sí. Los administradores de DAEM o corporaciones municipales pueden gestionar múltiples establecimientos desde el mismo sistema.

---

### SECCIÓN 10 — CONTACTO / CTA FINAL

**Título:**

> ¿Listo para ordenar la convivencia de tu establecimiento?

**Subtítulo:**

> Agenda una demo gratuita y descubre cómo Convivencia en Escuela puede transformar el trabajo de tu equipo.

**CTA Principal:**

> Solicitar Demo Gratuita

**CTA Secundario:**

> Enviar un mensaje

**Formulario sugerido:**

- Nombre completo
- Cargo (Inspector, Director, Coordinador de Convivencia, Otro)
- Nombre del establecimiento
- RBD (Rol Base de Datos)
- Correo electrónico
- Teléfono (opcional)
- Mensaje (opcional)

**Datos de contacto:**

> [EMAIL DE CONTACTO]
> [TELÉFONO O WHATSAPP]
> [REGIÓN / CIUDAD]

---

### FOOTER

**Logo:** [LOGO]

**Links:**

- Inicio
- Funcionalidades
- Para quién es
- Cómo funciona
- Contacto

**Texto legal:**

> © 2026 Convivencia en Escuela. Todos los derechos reservados.
> Diseñado para establecimientos educacionales chilenos.

---

## 5. Identidad Visual

### Paleta de colores (extraída de la app)

| Uso                          | Color                   | Hex                   |
| ---------------------------- | ----------------------- | --------------------- |
| Primario (CTA, énfasis)      | Verde                   | `#05b348`             |
| Secundario (links, acciones) | Azul                    | `#1375f5`             |
| Acento 1                     | Teal                    | `#088d8d`             |
| Acento 2                     | Azul claro              | `#0fa6cc`             |
| Destacado                    | Púrpura                 | `#ab2b9a`             |
| Fondo oscuro (navbar)        | Negro                   | `#1a1a2e` o `#212529` |
| Fondo claro (secciones)      | Blanco / Gris muy claro | `#ffffff` / `#f8f9fa` |
| Texto principal              | Gris oscuro             | `#212529`             |
| Texto secundario             | Gris medio              | `#6c757d`             |

### Tipografía sugerida

- **Títulos:** Poppins Bold o Inter Bold (Google Fonts)
- **Texto cuerpo:** Inter Regular o Roboto
- **Tamaños:** H1 48-56px, H2 36-40px, H3 24-28px, Body 16-18px

### Estilo general

- Limpio, moderno, institucional
- Ilustraciones o capturas de pantalla de la app
- Íconos de línea (Heroicons, Feather, o Material Icons)
- Cards con sombra suave y border-radius 12-16px
- Separación entre secciones con color de fondo alternado (blanco / gris muy claro)

---

## 6. Indicaciones Técnicas para la Siguiente Fase

### Tecnología sugerida

- **HTML5** semántico
- **CSS:** Tailwind CSS (recomendado) o Bootstrap 5
- **JS:** Vanilla JS para interacciones simples (scroll suave, menú móvil, FAQ accordion)
- **Sin framework:** El sitio es estático, no necesita Angular ni React

### Estructura de carpetas

```
vitrina/
├── index.html
├── PRD.md               ← Este archivo
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   ├── img/
│   │   ├── logo.png
│   │   ├── hero-screenshot.png
│   │   ├── dashboard-screenshot.png
│   │   └── [otras capturas]
│   └── video/
│       └── demo.mp4     ← o enlace a YouTube/Vimeo
└── fonts/               ← si se usan fuentes locales
```

### Assets multimedia necesarios (pendientes de agregar)

- [ ] Logo en PNG con fondo transparente (alta resolución)
- [ ] Captura del dashboard principal (Hero screenshot)
- [ ] Captura del módulo de búsqueda
- [ ] Captura del módulo de registro de intervenciones
- [ ] Captura del módulo de seguimiento
- [ ] Captura del módulo de reuniones
- [ ] Captura del módulo de protocolos
- [ ] Video demo de la plataforma (2-3 minutos, recorrido general)
- [ ] Foto o avatar de al menos 2-3 testimonios
- [ ] Favicon (ícono 32x32 o 64x64)

### Checklist antes de construir el sitio

- [ ] Textos revisados y aprobados por el equipo
- [ ] Testimonios reales recopilados (mínimo 2)
- [ ] Métricas de impacto validadas (o marcadas como estimadas)
- [ ] Assets multimedia disponibles en carpeta `assets/`
- [ ] Datos de contacto definidos (email, teléfono, redes)
- [ ] Dominio definido para el sitio vitrina
- [ ] Decisión sobre formulario de contacto (Formspree, Netlify Forms, backend propio)

---

_Fin del PRD — Convivencia en Escuela Vitrina v1.0_
