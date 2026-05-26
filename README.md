
raw
Readme · MD
<div align="center">
<br/>
```
 █████╗  ██████╗ ███████╗███╗   ██╗██████╗ ██╗  ██╗   ██╗
██╔══██╗██╔════╝ ██╔════╝████╗  ██║██╔══██╗██║  ╚██╗ ██╔╝
███████║██║  ███╗█████╗  ██╔██╗ ██║██║  ██║██║   ╚████╔╝ 
██╔══██║██║   ██║██╔══╝  ██║╚██╗██║██║  ██║██║    ╚██╔╝  
██║  ██║╚██████╔╝███████╗██║ ╚████║██████╔╝███████╗██║   
╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝  ╚═══╝╚═════╝ ╚══════╝╚═╝   
```
 
**Plataforma SaaS de agendamiento online para negocios de servicios**
 
*Automatiza tus reservas. Elimina el caos. Crece con datos.*
 
<br/>
[![Node.js](https://img.shields.io/badge/Node.js-20_LTS-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-4f46e5?style=flat-square)](LICENSE)
 
<br/>
</div>
---
 
## ¿Qué es AGENDLY?
 
AGENDLY es una plataforma SaaS multi-tenant que permite a negocios de servicios — barberías, centros estéticos, consultorios y más — **automatizar completamente su sistema de reservas**.
 
Reemplaza el caos de gestionar citas por WhatsApp con un sistema profesional que incluye booking online, notificaciones automáticas, panel de administración y dashboards con métricas reales del negocio.
 
```
Cliente reserva online  →  Sistema valida disponibilidad  →  Reserva confirmada
        ↓                                                            ↓
Slot bloqueado en DB                                    WhatsApp + Email automático
        ↓                                                            ↓
Dueño notificado                                        Recordatorio 24h antes
```
 
---
 
## Características
 
### 🔗 Reservas públicas
- Página de booking personalizada por negocio (`/booking?negocio=tu-negocio`)
- Selección de servicio → profesional → fecha → horario disponible
- Validación de conflictos en tiempo real
- Slots calculados según duración del servicio
- Cada profesional solo ofrece los servicios que tiene asignados
### 🔔 Notificaciones automáticas
- WhatsApp al cliente al confirmar reserva (Twilio)
- WhatsApp al dueño del negocio con datos del cliente
- Email HTML al cliente (Resend)
- Recordatorio automático 24h antes (node-cron)
- Sistema anti-duplicados con campo `reminder_sent`
### 🛠️ Panel de administración
- Gestión de reservas con filtros y búsqueda
- Cambio de estado con UI optimista y rollback automático
- CRUD completo de servicios, profesionales y horarios
- Bloqueo de días (feriados, vacaciones)
- Asignación de servicios por profesional
### 📊 Dashboard de métricas
- Total de reservas, pendientes, completadas, canceladas
- Tasa de cancelación y tasa de éxito
- Ingresos realizados y proyectados
- Distribución horaria de reservas
- Top servicios y top profesionales
- Gráfico de reservas por día / semana / mes
### 🔐 Autenticación y seguridad
- Registro y login con Supabase Auth + JWT
- Middleware de verificación en cada endpoint protegido
- Verificación de propiedad del negocio en cada operación
- Aislamiento multi-tenant por `business_id` desde el token
- Service role key exclusiva del backend
### 🏢 Multi-tenant
- Cada negocio opera en su espacio aislado
- Un usuario = un negocio
- Wizard de onboarding para configurar el negocio al registrarse
- Planes free/pro preparados para escalado
---
 
## Stack tecnológico
 
| Capa | Tecnología |
|------|-----------|
| **Frontend** | HTML5 · CSS3 · JavaScript vanilla · Bootstrap 5 · Chart.js |
| **Backend** | Node.js 20 · Express 4 |
| **Base de datos** | PostgreSQL (Supabase) |
| **Autenticación** | Supabase Auth · JWT |
| **WhatsApp** | Twilio Messaging API |
| **Email** | Resend |
| **Jobs** | node-cron |
| **Deploy** | Railway / Render (backend) · Vercel / Netlify (frontend) |
 
---
 
## Arquitectura
 
El backend sigue un patrón de **tres capas estricto**:
 
```
Request HTTP
     │
     ▼
┌─────────────┐
│   Routes    │  Define qué URL llama a qué función. Sin lógica propia.
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Controllers │  Valida inputs, maneja errores HTTP, devuelve respuestas.
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Services   │  Lógica de negocio pura. No conoce req/res. Reutilizable.
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Supabase   │  PostgreSQL. Queries optimizadas con índices.
└─────────────┘
```
 
### Estructura de carpetas
 
```
agendly/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── supabase.js          # Cliente anon (operaciones normales)
│   │   │   └── supabaseAdmin.js     # Cliente service role (operaciones admin)
│   │   ├── controllers/
│   │   │   ├── appointment.controller.js
│   │   │   ├── auth.controller.js
│   │   │   ├── availability.controller.js
│   │   │   ├── business.controller.js
│   │   │   ├── admin.controller.js
│   │   │   └── dashboard.controller.js
│   │   ├── middleware/
│   │   │   └── auth.middleware.js   # Verificación JWT en cada request
│   │   ├── routes/
│   │   │   ├── appointment.routes.js
│   │   │   ├── auth.routes.js
│   │   │   ├── availability.routes.js
│   │   │   ├── business.routes.js
│   │   │   ├── admin.routes.js
│   │   │   └── dashboard.routes.js
│   │   ├── services/
│   │   │   ├── appointment.service.js
│   │   │   ├── auth.service.js
│   │   │   ├── admin.service.js
│   │   │   ├── business.service.js
│   │   │   ├── dashboard.service.js
│   │   │   └── notification.service.js
│   │   └── jobs/
│   │       └── reminder.job.js      # Recordatorios automáticos cada hora
│   ├── .env.example
│   ├── index.js
│   └── package.json
│
└── frontend/
    ├── styles/
    │   └── design-system.css        # Variables, componentes base
    ├── index.html                   # Formulario público de reservas
    ├── login.html                   # Autenticación
    ├── register.html                # Registro de nuevos dueños
    ├── onboarding.html              # Wizard de configuración inicial
    └── app.html                     # Panel completo (SPA con sidebar)
```
 
---
 
## Modelo de base de datos
 
```
businesses          services              professionals
─────────────       ─────────────         ─────────────────
id (PK)             id (PK)               id (PK)
name                business_id (FK)  ◄── business_id (FK)
slug (unique)       name                  name
business_type       description           email
phone               duration_min          phone
email               price                 bio
address             is_active             is_active
plan (free/pro)     created_at            created_at
owner_id (FK) ◄──── auth.users
is_active
created_at
 
        │                    │                    │
        │                    └────────────────┐   │
        │                                     ▼   ▼
appointments                    professional_services
────────────────                ─────────────────────
id (PK)                         professional_id (FK, PK)
business_id (FK)                service_id (FK, PK)
service_id (FK)
professional_id (FK)            schedules
client_name                     ─────────────────
client_phone                    id (PK)
client_email                    professional_id (FK)
scheduled_at                    day_of_week (0-6)
ends_at                         start_time
status                          end_time
reminder_sent
notes                           blocks
created_at                      ─────────────────
updated_at                      id (PK)
                                business_id (FK)
                                professional_id (FK)
                                name
                                start_date
                                end_date
```
 
---
 
## API Reference
 
### Autenticación
| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| `POST` | `/api/auth/register` | — | Registro con nombre, email y contraseña |
| `POST` | `/api/auth/login` | — | Login, retorna JWT |
| `GET`  | `/api/auth/my-business` | ✅ | Negocio del usuario autenticado |
| `POST` | `/api/auth/setup-business` | ✅ | Crear negocio en el onboarding |
 
### Booking público
| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| `GET` | `/api/businesses/:slug` | — | Datos del negocio |
| `GET` | `/api/businesses/:slug/services` | — | Servicios activos |
| `GET` | `/api/businesses/:slug/professionals` | — | Profesionales activos |
| `GET` | `/api/businesses/:slug/services/:id/professionals` | — | Profesionales por servicio |
| `GET` | `/api/availability` | — | Slots disponibles |
| `POST` | `/api/appointments` | — | Crear reserva |
 
### Administración
| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| `GET` | `/api/businesses/:slug/appointments` | ✅ | Listar reservas |
| `PATCH` | `/api/appointments/:id/status` | ✅ | Cambiar estado |
| `GET/POST/PATCH` | `/api/admin/:slug/services` | ✅ | CRUD servicios |
| `GET/POST/PATCH` | `/api/admin/:slug/professionals` | ✅ | CRUD profesionales |
| `GET/PUT` | `/api/admin/:slug/professionals/:id/services` | ✅ | Servicios por profesional |
| `GET/PUT` | `/api/admin/:slug/schedules/:proId` | ✅ | Horarios |
| `GET/POST/DELETE` | `/api/admin/:slug/blocks` | ✅ | Bloqueos de días |
| `PATCH` | `/api/admin/:slug/business` | ✅ | Actualizar negocio |
 
### Dashboard
| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| `GET` | `/api/dashboard/:slug/summary` | ✅ | Métricas generales |
| `GET` | `/api/dashboard/:slug/by-period` | ✅ | Reservas por período |
| `GET` | `/api/dashboard/:slug/top-services` | ✅ | Top servicios |
| `GET` | `/api/dashboard/:slug/top-professionals` | ✅ | Top profesionales |
| `GET` | `/api/dashboard/:slug/hourly-distribution` | ✅ | Distribución horaria |
 
---
 
## Instalación y configuración
 
### Prerequisitos
 
- Node.js 20 LTS
- Cuenta en [Supabase](https://supabase.com) (gratuita)
- Cuenta en [Twilio](https://twilio.com) (para WhatsApp)
- Cuenta en [Resend](https://resend.com) (para emails)
### 1. Clonar el repositorio
 
```bash
git clone https://github.com/TU_USUARIO/agendly.git
cd agendly
```
 
### 2. Instalar dependencias del backend
 
```bash
cd backend
npm install
```
 
### 3. Configurar variables de entorno
 
```bash
cp .env.example .env
```
 
Edita `.env` con tus credenciales:
 
```env
PORT=3000
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_KEY=tu_anon_key
SUPABASE_SERVICE_ROLE_KEY=tu_service_role_key
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=tu_auth_token
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
RESEND_API_KEY=re_xxxxxxxxxxxxxxxx
```
 
### 4. Inicializar la base de datos
 
Ejecuta el script SQL completo en el **SQL Editor de Supabase**. El script crea todas las tablas, índices, constraints y triggers necesarios. Encuéntralo en `backend/database/schema.sql`.
 
### 5. Iniciar el servidor
 
```bash
node index.js
```
 
```
🚀 AGENDLY backend corriendo en http://localhost:3000
[reminder.job] Programado — corre cada hora en punto
```
 
### 6. Abrir el frontend
 
```bash
cd ../frontend
npx live-server --port=5500
```
 
Navega a `http://localhost:5500/register.html` para crear tu primera cuenta.
 
---
 
## Flujo de uso
 
```
1. Registro                    register.html
   └── Email + contraseña
   └── Login automático
        │
        ▼
2. Onboarding                  onboarding.html
   ├── Tipo de negocio
   ├── Nombre y URL pública
   ├── Agregar servicios
   └── Agregar profesionales
        │
        ▼
3. Configuración               app.html → Profesionales → Servicios
   ├── Asignar servicios a cada profesional
   └── Definir horarios de trabajo
        │
        ▼
4. Panel activo                app.html
   ├── Dashboard con métricas en tiempo real
   ├── Gestión de reservas (confirmar/completar/cancelar)
   ├── Bloqueos de días
   └── Configuración del negocio
        │
        ▼
5. Clientes reservan           index.html?negocio=tu-slug
   ├── Eligen servicio
   ├── Eligen profesional disponible
   ├── Eligen fecha y slot libre
   └── Reciben confirmación por WhatsApp y email
```
 
---
 
## Variables de entorno
 
| Variable | Descripción | Dónde obtenerla |
|----------|-------------|-----------------|
| `SUPABASE_URL` | URL del proyecto | Supabase → Settings → API |
| `SUPABASE_KEY` | Anon/public key | Supabase → Settings → API |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (solo backend) | Supabase → Settings → API |
| `TWILIO_ACCOUNT_SID` | ID de cuenta Twilio | Twilio Console |
| `TWILIO_AUTH_TOKEN` | Token de autenticación Twilio | Twilio Console |
| `TWILIO_WHATSAPP_FROM` | Número de WhatsApp Twilio | Twilio Console → Messaging |
| `RESEND_API_KEY` | API key de Resend | Resend → API Keys |
 
> ⚠️ **Nunca subas `.env` a GitHub.** Está incluido en `.gitignore`.
 
---
 
## Decisiones técnicas destacadas
 
**Fire & forget en notificaciones** — Las notificaciones se envían después de responder al cliente. Si Twilio o Resend fallan, la reserva ya fue confirmada. Nunca bloqueamos el flujo principal por un fallo de notificación.
 
**Optimistic UI** — El panel de reservas actualiza el estado visualmente antes de que el servidor responda. Si falla, revierte automáticamente con toast de error.
 
**Multi-tenant por JWT** — El `business_id` nunca se confía del cliente. Se extrae del token JWT y se verifica en cada operación que el usuario es dueño del negocio.
 
**Algoritmo de solapamiento** — Dos intervalos `[A,B]` y `[C,D]` se solapan si `A < D AND C < B`. El `<` estricto permite reservas consecutivas sin conflicto.
 
**Slots por duración** — El intervalo entre slots es igual a la duración del servicio. Un servicio de 90 min genera slots cada 90 min. Opcional: pasar `interval=30` para granularidad mayor.
 
**Anti-duplicados en recordatorios** — El campo `reminder_sent` en `appointments` garantiza exactamente un recordatorio por reserva. Solo se marca `true` si Twilio confirma el envío.
 
---
 
## Roadmap
 
- [ ] Deploy automatizado (Railway + Vercel)
- [ ] Cancelación y reagendamiento por el cliente
- [ ] Twilio número de producción (sin sandbox)
- [ ] Dominio de email verificado en Resend
- [ ] Rate limiting en la API
- [ ] Sistema de planes con pagos (Stripe)
- [ ] PWA (Progressive Web App)
- [ ] Múltiples sucursales por negocio
- [ ] Recuperación de contraseña
---
 
## Licencia
 
```
MIT License — Copyright (c) 2026 AGENDLY
```
 
Puedes usar, copiar, modificar y distribuir este software libremente.
Consulta el archivo [LICENSE](LICENSE) para más detalles.
 
---
 
<div align="center">
Construido con ❤️ para negocios latinoamericanos
 
**[Reportar un bug](../../issues)** · **[Solicitar una feature](../../issues)** · **[Documentación](../../wiki)**
 
</div>
