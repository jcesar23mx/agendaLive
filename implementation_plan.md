# Plan de Implementación de Arquitectura y Negocio - AgendaLive

Tras concluir el levantamiento de requerimientos profundos ("Grill Me"), hemos identificado que **AgendaLive** no es solo un calendario, sino un **ERP Médico y Gestor de Espacios (Coworking Médico)**. El cliente final tiene dolores operativos críticos que resolveremos mediante tecnología.

## User Review Required

> [!IMPORTANT]
> **Alcance del Proyecto:** Revisa los *Módulos Clave de Negocio* que he añadido abajo (Módulo Financiero, Motor de Agendas 1hr/30min, Autorizaciones y Código QR). ¿Este alcance captura todo lo que le vamos a prometer y entregar al cliente? Si nos das luz verde, pasamos a generar el cronograma formal y comenzamos con la inicialización del código base.

> [!WARNING]
> **Seguridad de Datos Personales:** Al manejar información médica y de pacientes, la base de datos debe cumplir con normativas de privacidad. Implementaremos encriptación en reposo a nivel de Supabase y un sistema de control de acceso basado en roles (RBAC) muy estricto en el Backend (NestJS).

## Open Questions

> [!NOTE]
> 1. **Envío del QR:** Para enviar el código QR a los pacientes, lo ideal es usar la API de WhatsApp Business (ej. Twilio o Meta API). ¿El cliente tiene presupuesto para pagar el pequeño costo por mensaje que cobran estas plataformas (aprox. $0.05 USD por mensaje), o prefieres que de inicio el QR se envíe solo por correo electrónico (gratuito)?

## Módulos Clave de Negocio (Solución a los Dolores del Cliente)

A partir de la entrevista, la arquitectura técnica (Nest.js + Next.js + Prisma + Supabase) deberá soportar los siguientes módulos obligatorios:

### 1. Motor Avanzado de Agendamiento y Validación
- **Regla de Negocio:** Las recepcionistas solo pueden bloquear espacios en el calendario del consultorio en bloques de **1 hora completa** (Renta del espacio).
- **Sub-agendamiento (Médicos):** Si un médico ya tiene reservada su hora, el sistema le permitirá "dividir" ese bloque para agendar a **dos pacientes de 30 minutos** internamente, sin afectar el bloque principal de 1 hora de renta del consultorio.
- **Prevención de Traslapes:** El backend de NestJS tendrá bloqueos transaccionales (Mutex) en la base de datos para impedir bajo cualquier circunstancia que dos recepcionistas agenden el mismo espacio al mismo tiempo.

### 2. Módulo de Autorizaciones de Consultorios
- **Regla de Negocio:** Los Médicos "Fijos" tienen jerarquía sobre su espacio.
- **Solución:** Se creará una matriz de permisos donde un Médico Fijo deberá aprobar en el sistema (o dejar pre-aprobado) qué Médicos Temporales pueden ingresar a su consultorio en horarios donde él no esté presente.

### 3. Módulo Financiero y "Cortes de Caja" Automáticos
- **Regla de Negocio:** Se requiere eliminar las horas perdidas los fines de semana cuadrando el excel.
- **Solución:** Un tablero financiero (Dashboard) que registra ingresos (rentas cobradas, citas pagadas) y egresos (gastos del consultorio). 
- **Corte Automático:** Un botón de "Corte Semanal" que genera un reporte en PDF y calcula automáticamente cuánto se le debe cobrar a cada Médico Temporal por sus horas usadas. El sistema mostrará el punto de equilibrio (Break-even).

### 4. Sistema de Autenticación de Pacientes (Check-in con QR)
- **Regla de Negocio:** Evitar que pacientes de otros edificios copen la sala de espera.
- **Solución:** Al confirmarse una cita, el backend generará una imagen con un Código QR único y encriptado. Se enviará al paciente. Al llegar al edificio, la recepcionista usará la cámara de su tablet/computadora (vía la interfaz web de Next.js) para escanear el QR, haciendo el "Check-in" automático y confirmando que es el lugar correcto.

## Arquitectura de Base de Datos Actualizada (Extracto)

Para soportar los nuevos requerimientos, el esquema de Prisma se expandirá para incluir finanzas y permisos:

#### [MODIFY] [packages/database/schema.prisma](file:///c:/dixsys/agendaLive/packages/database/schema.prisma)
```prisma
// Extracto de nuevas entidades financieras y de seguridad

model FinancialRecord {
  id          String   @id @default(uuid())
  type        RecordType // INCOME, EXPENSE
  amount      Decimal
  description String
  date        DateTime
  officeId    String?  // Gasto/Ingreso asignado a un consultorio
  doctorId    String?  // Gasto/Ingreso asociado a un médico
}

model OfficeAuthorization {
  id             String   @id @default(uuid())
  fixedDoctorId  String
  tempDoctorId   String
  officeId       String
  isApproved     Boolean  @default(false)
}

model Appointment {
  // ... (campos anteriores)
  qrCodeToken    String?  @unique // Token único para generar el QR
  checkInTime    DateTime? // Hora exacta en que se escaneó el QR en recepción
}
```

## Verification Plan

### Automated Tests
- Ejecutaremos scripts automatizados en NestJS para intentar agendar citas empalmadas, verificando que la base de datos (Supabase) lance un error por violación de transacciones.
- Validación del algoritmo generador de QR.

### Manual Verification
- Simularemos un flujo de recepción completo en el entorno local:
  1. Recepcionista reserva 1 hr para el Médico A.
  2. Médico A sub-divide la hora en dos citas de 30 mins para Paciente X y Paciente Y.
  3. El sistema genera los QR de X y Y.
  4. Realizaremos el escaneo del QR (Check-in) en la aplicación Next.js y verificaremos el cambio de estatus a "Esperando al médico".
  5. Simularemos el "Corte Semanal" para validar cálculos financieros.
