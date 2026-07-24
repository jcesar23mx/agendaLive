# ESTUDIO ORGANIZACIONAL
**PROPUESTA DE ACTUALIZACIÓN TECNOLÓGICA Y GOBERNANZA OPERATIVA**
**PROYECTO AGENDALIVE (COWORKING MÉDICO)**

---

## 1. Visión del Estudio

### Contexto Institucional
El presente estudio se enmarca en la necesidad de modernizar la gestión operativa de una empresa administradora de espacios (coworking médico). La organización renta consultorios a profesionales de la salud bajo dos modalidades ("Médicos Fijos" y "Médicos Temporales"). Actualmente, la gestión se realiza mediante herramientas ofimáticas (Excel y libretas), lo que genera vulnerabilidades en la trazabilidad financiera, cruces de horarios y exposición de datos personales de pacientes. 

### Justificación
La implementación tecnológica se justifica para transformar un proceso manual propenso a errores en un flujo auditable, seguro y centrado en el usuario, permitiendo a la empresa conocer su punto de equilibrio real mediante reportes financieros automáticos.

---

## 2. Planeación del Estudio

### a. Objetivos del Estudio
**Objetivo General:**
Formular una propuesta tecnológica integral (AgendaLive) bajo un modelo de servicio (SaaS) que automatice la renta de consultorios, el control de agendas y el módulo financiero, garantizando la privacidad de los pacientes sin descapitalizar a la empresa.

### b. Funciones / Atribuciones por Área
| Área / Unidad | Nivel de Intervención | Función Crítica en el Sistema |
| :--- | :--- | :--- |
| **Administración General** | Directivo / Financiero | Configuración de precios de renta, revisión de Dashboards Financieros, evaluación del punto de equilibrio y alta de Médicos Fijos. |
| **Recepción (Staff)** | Operativo Central | Gestión en tiempo real del calendario global, confirmación de citas, escaneo de Códigos QR (Check-in) y aplicación de cobros a pacientes. |
| **Médico Fijo** | Regulador de Espacio | Autoriza la entrada de médicos temporales a su consultorio durante sus horas libres. |
| **Médico Temporal** | Usuario Requirente | Solicita espacios en bloques de 1 hora y sub-divide internamente en citas de 30 minutos. |

### c. Inventario Documental (Inferido)
- **ID01 - Contrato de Renta (Médicos Fijos):** Define tarifas y exclusividad.
- **ID02 - Tarifario de Médicos Temporales:** Costos por hora de renta.
- **ID03 - Hoja de Excel de Agendas:** Documento actual que funge como calendario global.
- **ID04 - Políticas de Privacidad:** Aviso de privacidad del edificio.

### d. Marco Normativo y de Referencia
El desarrollo de **AgendaLive** debe alinearse a la **LFPDPPP** (Ley Federal de Protección de Datos Personales), resguardando el nombre y teléfono del paciente con altos estándares de encriptación.

### e. Estructura Orgánica y Funcional
Al tratarse de una empresa de carácter familiar, la organización opera de manera ágil. Las atribuciones se distribuyen en dos capas principales que el sistema deberá modelar:
1. **Dirección / Consejo Familiar:** Conformado por los propietarios. La madre ejerce la autoridad principal, tomando las decisiones definitivas sobre políticas de cobro, rentas y reglas del edificio.
2. **Área Operativa (Recepción):** Conformada por las recepcionistas. Son el personal encargado de la ejecución diaria: trato directo con el paciente, confirmación de agendas y generación de cobros.

### f. Procesos y Procedimientos Inferidos
| Procedimiento | Entradas (Inputs) | Actividades (Proceso) | Salidas (Outputs) | Responsables |
| :--- | :--- | :--- | :--- | :--- |
| **Agendamiento (Renta)** | Solicitud del Médico Temporal, Disponibilidad 1hr. | Verificación de espacio. Bloqueo en sistema. | Bloque reservado a nombre del Médico. | Recepción |
| **Sub-agendamiento (Paciente)** | Datos del paciente (Nombre, Tel), Hora (30 min). | Validación del bloque rentado. Registro de cita. | Confirmación y envío de Código QR al Paciente. | Recepción |
| **Check-in de Paciente** | Llegada física, Código QR en celular. | Escaneo del QR en Recepción. Validación de cita. | Cambio de estatus a "En Sala de Espera". | Recepción |
| **Corte de Caja Semanal** | Historial de horas rentadas por Médicos Temporales. | Sumatoria de rentas vs cobros realizados. | Estado de Cuenta en PDF (Saldo a cobrar). | Administración |

---

## 3. Diagnóstico Organizacional para Modernización Tecnológica

La revisión operativa indica que la administración del edificio se sostiene mediante flujos no estructurados, lo que genera los siguientes riesgos:
- **Trazabilidad Limitada:** La hoja de Excel actual no impide que dos recepcionistas guarden información contradictoria (traslapes de horarios).
- **Riesgo Financiero:** El corte manual obliga a revisar línea por línea las rentas vs cobros. Un error de cálculo afecta el flujo de efectivo.
- **Fallas en Validación de Identidad:** Pacientes que acuden al edificio equivocado generan saturación en recepción.

---

## 4. Propuesta Tecnológica Integral

Para solventar las brechas, se propone **AgendaLive**, una plataforma en la nube (SaaS) orientada a módulos:
1. **Motor B2B/B2C (Bloqueos de 1h/30m):** Reglas transaccionales para impedir el empalme de horarios.
2. **Dashboard Financiero:** Cálculo automático en tiempo real de los cortes de caja semanales.
3. **Validador QR de Identidad:** Aplicación de escaneo web para la recepción, que autentica al paciente de forma inmediata.

---

## 5. Propuesta Económica (Modelo SaaS)

Entendiendo la naturaleza y volumen de la empresa, se ha diseñado un modelo comercial de **Software as a Service (SaaS)**. Esto permite a la organización adoptar tecnología de grado corporativo (ERP) sin descapitalizarse mediante grandes inversiones de desarrollo de software.

### Ruta de Despliegue (8 Semanas)
El sistema estará listo para su uso operativo en un plazo máximo de 8 semanas.
- **Fase 0-2 (4 Semanas):** Setup de servidores, motor base de agendas y catálogo de médicos.
- **Fase 3-4 (4 Semanas):** Interfaz QR, módulo financiero, cortes de caja y capacitación al personal.

### Estructura de Costos

| Concepto | Monto (MXN) | Descripción |
| :--- | :--- | :--- |
| **Pago Inicial (Setup)** | $3,500.00 | Pago único y simbólico destinado a la configuración de los servidores en la nube (Hostinger VPS), certificados de seguridad (SSL) y alta del entorno base. |
| **Licenciamiento Mensual** | **$1,250.00** | Renta mensual operativa. Incluye el uso ilimitado de la plataforma AgendaLive, mantenimiento de servidores, respaldos de seguridad y soporte técnico remoto. |

*(Nota: Los precios expresados son antes de impuestos. Si se requiere factura, se considerará el pago del Impuesto al Valor Agregado (IVA) correspondiente adicional. La primera mensualidad se cubrirá al momento en que el sistema sea entregado funcional a la recepción).*

**Ventajas del Modelo:**
- Riesgo financiero mínimo para la empresa.
- Retorno de inversión inmediato: Al evitar una sola cita empalmada o al automatizar los cobros perdidos de los médicos temporales, la mensualidad de $1,250 MXN se paga por sí sola cada mes.
