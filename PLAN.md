# PLAN.md — MediCare (Web + Backend .NET 8)

## Proyecto y Rutas
- **Repositorio Web + Backend:** `c:\Users\Usuario\source\repos\MediCare` (ramas `develop` → `qa` → `main`)
- **Repositorio App Móvil Flutter relacionado:** `c:\Users\Usuario\source\repos\MediCare_App_Movil` (rama `develop`)
- **API Producción (VPS):** `http://84.247.178.194:5189/api`
- **Base de Datos:** SQL Server (`BD_MEDICARE`)

## Decisiones de Arquitectura y Reglas Permanentes
1. **Multi-Especialidad Componible (N:M):** Rol clínico unificado `MEDICO` vinculado a 1..N especialidades (`TB_MEDICO_ESPECIALIDADES`: Pediatría hoy, Medicina General, Gastroenterología, Cardiología a futuro). Consulta basada en **Núcleo Común + Plugins enchufables** (sin módulos combinados), guardando bloques por clave en `SpecialtyExamJson`.
2. **Privacidad clínica estricta:** Motivo/anamnesis, examen físico, diagnóstico CIE-10, guía de cuidados y signos de alarma son privados del médico autor (`HasDiagnosisAccess`); solo accesibles por permiso aprobado en `TB_PERMISOS_DIAGNOSTICO` (con flujo de solicitud/aprobación/rechazo). Triaje, récipe/medicamentos, nombre del doctor, alergias, vacunas y curva OMS son visibles. Exámenes médicos compartidos solo dentro de la misma clínica (`ClinicId`).
3. **Paciente único portátil (sin doctor fijo):** Listado por defecto "Mis Pacientes" paginado + búsqueda exacta por cédula/historia (`lookup`) para vincular pacientes sin duplicar fichas.
4. **Antropometría OMS 3-en-1:** Comparativa Actual vs. Anterior vs. OMS si existe historial previo, o Primera Evaluación OMS si no existe.
5. **Récipe personalizado por médico:** Plantilla independiente por `DoctorUserId` en `TB_PLANTILLAS_RECETA`.
6. **Dictado Clínico IA por plan:** Habilitado exclusivamente por `SUPERADMIN`/Administrador según plan (`DictationEnabled`); el médico no ve ni edita ese ajuste ni `ia-modulo`.
7. **Finanzas / BCV:** Se conserva para el **Plan Clínico**, desacoplado en su propio `FinanceContext.tsx`.
8. **Modelo SaaS (separado del núcleo clínico):**
   - Planes: `PERSONAL` (con/sin asistente personal) y `CLINIC` (asistentes compartidos de clínica, médicos, Finanzas/BCV).
   - Roles: `SUPERADMIN` (único que crea clínicas y gestiona planes), `ADMIN` (solo SU clínica), `GERENTE` (solo SU clínica, coordina salidas y traspasos con `CutoffDate`), `MEDICO` (Privado y/o 1..N Clínicas con selector de contexto), `ASISTENTE` (Clínica o Personal).
   - Asociación Médico Personal ↔ Clínica con **doble confirmación y caducidad de 24h**.
9. **Regla Git en Windows:** Usar siempre `Backend/...` (con `B` mayúscula) en `git add`.

## Estado Actual
- **Desplegado / Promovido a `main` (PR #28):** Privacidad de diagnóstico + guía/alarmas, solicitud/aprobación/rechazo de permisos, récipe por médico, hidratación Patient 360, OMS 3-en-1, y `DictationEnabled` controlado por admin (pendiente aprobación manual de `Deploy - Ambiente PRODUCCION` run `45271100123`).
- **App Móvil Flutter (`develop` `73663db`):** Paridad en sesión (`userId`, `roleCode`, `dictationEnabled`), privacidad + solicitud/aprobación en `Patient360Screen`, y OMS 3-en-1 en `ConsultationScreen`.
- **Completado en `develop` (Track A — Núcleo Clínico):**
  - Aislamiento de agenda por médico/asistente y validación global de colisión de horarios (`AppointmentsController.cs`).
  - `ia-modulo` restringido solo a `ADMIN` (testado en `permissions.test.ts`).
  - Sala de Espera habilitada para médicos sin asistente (`App.tsx`, `Sidebar.tsx`, `WaitingRoomView.tsx`).
  - Notificación automática al médico autor al solicitar permiso de diagnóstico (`DiagnosisPermissionsController.cs`).
  - Eliminación de duplicados: endpoints viejos en `PatientsController.cs` + `medicareApi.ts`, vista duplicada `AdminUsersView.tsx`.
  - Code-splitting real en Vite (`index.js` bajó de `608 kB` a `437 kB` sin warnings).
  - `DatabaseSchemaInitializer.cs` en arranque de API (incluye `TB_MEDICO_ESPECIALIDADES` y `ClinicId`).
  - `GET /api/patients` paginado + `GET /api/patients/lookup?document=...` para paciente portátil.
  - `FinanceContext.tsx` desacoplado para Plan Clínico, `assets.ts` extraído y plantillas demo de dictado solo en `DEV`.
  - `registry.ts` actualizado con resolución componible multi-especialidad N:M y `AuthController.cs` devolviendo `specialties`.
  - **Módulo Gastroenterología (`M-16`):** Creado `src/modules/especialidades/gastroenterologia/` (`GastroExamCard.tsx`, `gastroCie10.ts`, `index.ts`), conectado a `registry.ts` y `PediatricConsultationView.tsx` con selector multi-especialidad y verificado con `multiSpecialtyViews.test.tsx` (Solo Pediatría, Solo Gastro adulto, Gastro Pediátrica combinada). Promovido hasta `main` (PR #29 / PR #30).
  - **Plataforma SaaS (Track B — `develop`):**
    - Esquema SQL SaaS en `DatabaseSchemaInitializer.cs` (`TB_PLANES` con 4 planes base, `TB_SUSCRIPCIONES`, `TB_CLINICA_INVITACIONES`, rol `GERENTE`, `ClinicId`, `HasPersonalPlan`, `AssistantScope`, `ScopeClinicId`, `MaxConsultationDate`, `IsEmergencyContinuity`).
    - `ClinicsController.cs`: solo `SUPERADMIN` crea/elimina clínicas; `ADMIN`/`GERENTE` ven únicamente su clínica asignada.
    - `ClinicInvitationsController.cs`: invitación con caducidad de 24h y doble confirmación (médico acepta → clínica confirma).
    - `DiagnosisPermissionsController.cs` + `PatientsController.cs`: endpoint `POST /api/diagnosis-permissions/handover` para traspaso de cartera con `CutoffDate` (y continuidad excepcional solo con `SUPERADMIN`).
    - `SubscriptionsController.cs` + `SaasSubscriptionView.tsx`: planes, cupos, activación de Plan Personal (`upgrade-personal`) y gestión de invitaciones 24h.
- **Auditoría Global de Seguridad 7 Pilares (`2026-12-16`):** Verificados `0` secretos en frontend, BCrypt + `[EnableRateLimiting("login")]` + CORS estricto por `AllowedOrigins` en producción; agregadas cabeceras HTTP de seguridad completas en `Backend/MediCare.API/Program.cs` y `vercel.json` (`nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `HSTS` y `Permissions-Policy: microphone=(self), camera=(self), geolocation=()`).

## Comandos Clave de Verificación
```powershell
npm run lint
npm run build
npx vitest run
dotnet test Backend\MediCare.Tests\MediCare.Tests.csproj
```
