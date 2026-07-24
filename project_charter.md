# PROJECT CHARTER: AgendaLive
**Documento de Definición Estratégica y Arquitectura Tecnológica**

---

## 1. RESUMEN EJECUTIVO

### Visión Estratégica
En un entorno donde la experiencia del usuario dicta el éxito de las plataformas digitales, **AgendaLive** se concibe no solo como una herramienta funcional, sino como un ecosistema centrado en el usuario. Asumiendo una perspectiva multidisciplinaria (Gestión de Proyectos, Análisis de Datos y Desarrollo de Software Avanzado), este proyecto busca establecer una infraestructura robusta, escalable y visualmente excepcional.

### Propuesta Tecnológica
Utilizamos una arquitectura de **Monorepo** basada enteramente en **TypeScript** para garantizar tipado estricto de extremo a extremo, estructurada en los siguientes componentes:
- **Frontend (Interfaz de Usuario):** Next.js combinado con Tailwind UI, asegurando una estética premium, dinámica y de alto rendimiento.
- **Backend (Lógica y Servicios):** Nest.js sobre Node.js, proveyendo una API RESTful modular y mantenible.
- **Persistencia (Base de Datos):** PostgreSQL orquestado a través de Supabase y gestionado mediante el ORM Prisma.js.
- **Despliegue y DevOps:** Contenedores Docker diseñados para un despliegue sin fricciones tanto en entornos de desarrollo local como en producción dentro de un VPS de Hostinger.

---

## 2. PLANEACIÓN DEL PROYECTO

### Objetivos del Proyecto
**Objetivo General:**
Desarrollar e implementar el sistema AgendaLive bajo una arquitectura monorepo de vanguardia, priorizando una interfaz de usuario rica y micro-interacciones, respaldada por un backend altamente seguro y escalable, listo para ser desplegado en entornos contenerizados.

**Objetivos Específicos:**
1. **Infraestructura:** Configurar un entorno monorepo (Turborepo/npm workspaces) que integre Frontend y Backend de manera eficiente.
2. **Desarrollo UX/UI:** Implementar diseños modernos, vibrantes y responsivos, superando el estándar mínimo viable.
3. **Gestión de Datos:** Modelar una base de datos relacional sólida en PostgreSQL que garantice la integridad de la información procesada por la plataforma.
4. **Portabilidad:** Empaquetar la solución en imágenes Docker que garanticen consistencia entre el entorno del desarrollador y el servidor Hostinger VPS.

---

## 3. PROPUESTA TECNOLÓGICA INTEGRAL

El diseño del sistema se estructura para sostener un ecosistema unificado:

### Componente 1: Frontend (Capa de Presentación)
- **Framework:** Next.js (App Router recomendado para SEO y rendimiento).
- **Estilos:** CSS Vanilla y Tailwind UI para componentes consistentes, accesibles y estéticamente superiores.
- **Enfoque:** Micro-animaciones, "glassmorphism", paletas de colores armoniosas (HSL) y tipografía moderna (ej. Inter, Roboto).

### Componente 2: Backend (Capa de Servicios REST)
- **Framework:** Nest.js.
- **Estructura:** Arquitectura modular, inyección de dependencias y controladores claramente definidos para endpoints REST.
- **Validación:** DTOs (Data Transfer Objects) tipados con TypeScript.

### Componente 3: Persistencia de Datos
- **Motor:** PostgreSQL hospedado y gestionado mediante Supabase.
- **ORM:** Prisma.js para migraciones seguras y consultas fuertemente tipadas, sirviendo como puente entre Nest.js y la base de datos.

### Componente 4: Infraestructura y DevOps
- **Contenerización:** Docker y `docker-compose`.
- **Flexibilidad:** Capacidad de levantar todo el ecosistema (incluyendo simulaciones locales de la base de datos si fuera necesario) con un solo comando para desarrollo, y scripts optimizados para la carga en el VPS de Hostinger.

---

## 4. RUTA DE TRABAJO (CRONOGRAMA DE ALTO NIVEL)

Se propone un ciclo de desarrollo iterativo dividido en las siguientes fases principales:

| Fase | Actividad Principal | Entregable Clave |
| :--- | :--- | :--- |
| **Fase 0: Prep** | Configuración del Monorepo, Dockerización inicial, Setup de Prisma y conexión a Supabase. | Entorno de desarrollo local funcional (`docker-compose up`). |
| **Fase 1: Base de Datos & API** | Modelado de datos inicial, generación de esquemas Prisma, y creación de los módulos core en Nest.js (Autenticación, Usuarios). | API REST documentada y funcional. |
| **Fase 2: Interfaz de Usuario** | Creación del sistema de diseño base en Next.js (Tailwind UI, CSS), componentes reutilizables y layouts premium. | Maquetas interactivas y componentes base. |
| **Fase 3: Integración** | Conexión del Frontend con el Backend, manejo de estados, integración de APIs y refinamiento de micro-animaciones. | MVP completamente funcional. |
| **Fase 4: Despliegue** | Optimización de imágenes Docker (multi-stage builds), pruebas de carga en VPS Hostinger y configuración final de Supabase. | Sistema en producción (Live). |

---

## 5. EQUIPO DE TRABAJO (ROLES MULTIDISCIPLINARIOS)

El éxito de AgendaLive se basa en la sinergia de los siguientes roles operativos, asumidos estratégicamente para cubrir todos los frentes:

| Rol | Responsabilidad en el Proyecto |
| :--- | :--- |
| **Project Manager** | Gestión de hitos, mitigación de riesgos y aseguramiento de que el producto final se alinea con la visión del negocio y los requerimientos del usuario. |
| **Analista de Datos Senior** | Diseño del modelo de datos en Prisma, optimización de consultas SQL en PostgreSQL/Supabase, y aseguramiento de la integridad referencial. |
| **Desarrollador Senior** | Arquitectura del código, configuración del Monorepo, orquestación de Docker, y codificación avanzada en Nest.js y Next.js asegurando estándares de UX premium. |

---

## User Review Required

> [!IMPORTANT]
> **Revisión del Charter:** Este documento servirá como nuestra "biblia" durante el desarrollo. ¿Estás de acuerdo con las fases propuestas y el nivel de profundidad que le daremos a la parte visual (Frontend) y de infraestructura (Docker/Hostinger)?

## Open Questions

> [!NOTE]
> 1. **Módulos Core:** Para la Fase 1 (Base de Datos & API), ¿cuáles son las entidades principales que AgendaLive necesita gestionar en su primera iteración? (ej. Usuarios, Eventos, Citas, Calendarios).
> 2. **Dominio:** ¿Ya cuentas con un dominio que apuntaremos al VPS de Hostinger para configurar los accesos de red en Docker (Nginx/Traefik)?
