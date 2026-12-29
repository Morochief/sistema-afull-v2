# Traspaso del proyecto aFull

Última actualización: 9 de noviembre de 2026 — 09:20 (America/Asuncion).

> **Forma de trabajo desde 2026-11-09 (decisión del usuario):** Antigravity ya no participa. Claude hace todo: implementa, prueba, hace commit y push, aplica migraciones en `afull-dev` (conector de Supabase) y prueba contra Vercel. Detalle: `CLAUDE.md` §12.
Archivo canónico: `D:\sistema-afull\TRASPASO.md`. Se actualiza al cerrar cada tarea o commit.

---

## 0. LEER PRIMERO: qué está verificado y qué no

> **2026-11-24, Loop 22 (`0027`): áreas de trabajo**, con la lista de tareas por área que mandó José (aFull). Los procesos se agrupan en las áreas de aFull (Terminaciones, Carpintería, Pintura, Impresiones, Herrería, Logística, Diseño, más Montaje, Administración y Otro), el mismo nombre puede estar en dos áreas, "Medidas en cm" (y tanda) pasa a ser una marca del proceso (se suma Corte MDF), el costo de la OT muestra horas por área y Reportes tiene **Horas por área** (OT × área, con Excel). Ver `docs/LOOP_22_AREAS_DISENO.md`.

> **2026-11-18, Loop 21 (`0026`): recibos de dinero y cobranzas**, pedido de Juan con el recibo de Prosegur como modelo. Menú **Cobranzas**: se cargan las facturas que aFull ya emite con su sistema de factura electrónica, se cobran con un recibo `REC-AAAA-NNNN` (varias facturas, pago parcial, retenciones, medio y banco) y el recibo sale en A4 como el de Prosegur, con el importe en letras. El cliente lo ve en su portal. Anular no borra. **No es el "Recibo Electrónico" del SIFEN**, que es otro proyecto. Ver `docs/LOOP_21_RECIBOS_DISENO.md`.

> **2026-11-17, Loop 0 (cierre, `0025`):** respaldo diario automático de `afull-demo` en plan free: base cifrada, restaurada y probada con la API en cada corrida, más Storage, 90 días. Falta que el usuario cargue 2 secretos y haga el simulacro. Ver `RESTAURAR.md` §0.

> **2026-11-17, Loop 17 (`0024`):** "Hecha" en la parada pide la constancia de entrega (foto de la remisión firmada y quién recibió); la OT la muestra y el portal dice quién recibió. **Con esto se cerró la lista del 17/11** (13, 20, 14, 15, 16 y 17).

> **2026-11-17, Loop 16 (`0023`):** el conductor marca entrada/salida por su cuadrilla desde "En la calle"; fuera de zona el celular pide el motivo (queda REMOTO); RR.HH. ve quién marcó y por qué. Lo guardado sin señal nunca se rechaza por la geocerca.

> **2026-11-17, Loop 15:** Mi trabajo tiene pestañas **Pendientes** y **Terminadas**: el operario ve lo que terminó, cuánto le llevó y sus horas de la semana. Sin migración.

> **2026-11-17, Loop 14:** menú **Panel** (Gerardo): quién vino y no tiene nada en marcha, quién trabaja y quién está en pausa, y "Asignar tarea" en el momento. Crear tarea, activar la hoja y marcar asistencia ahora avisan en vivo. Sin migración.

> **2026-11-17, Loop 20:** menú **Reportes**: los registros como el Excel de Juan (MO, insumos y vehículos) con descarga a Excel, la planilla de horas para pagar y la pre-factura (margen, IVA, hoja A4). Sin migración. Ver `MESA_CLAUDE.md`.

> **2026-11-10, Loop 11:** la hoja de ruta vuelve a ser de cada OT (como en el sistema viejo): Gerardo asigna tareas con día, cantidad y tiempo, la hoja nace en Borrador (los operarios no la ven) y se activa o se manda por WhatsApp; la camioneta pasa a llamarse "Salidas". Ver `MESA_CLAUDE.md`.

> **Estado al 2026-11-09 (demo para la presentación):** Vercel (`sistema-afull-v2-api.vercel.app`) apunta al proyecto Supabase **`afull-demo`** (ref `gjjtmjmxgoylcwpkkjwf`, São Paulo): base limpia con las 18 migraciones del journal, 39 tablas con RLS, bucket privado `afull-archivos`. El proyecto anterior de un cliente quedó pausado (decisión del usuario). Usuarios de demo: `juan` (admin), `sofi` (comercial + rrhh), `edu` (taller), `nachi` (diseño), `gerardo` y `carlos` (montaje), con persona y tarifa. **Datos de demo cargados por la API** (como los cargaría la gente): 4 clientes ficticios con 7 locales; presupuestos en borrador, enviado y 2 aprobados (proyecto PRY-2026-0001 con 3 OTs); 8 OTs en todos los estados; diseño aprobado y otro observado con v2 por verificar; hoja de ruta de hoy (AAA 001, Gerardo conductor + Carlos, 2 paradas); 2 pedidos del portal; 3 permisos (pendiente, autorizado, registrado); consumos y una merma; Edu con el cronómetro en marcha; OT-2026-0008 terminada con costeo congelado (margen 48,85 %). **Excepción documentada:** para que el costeo tenga horas realistas se insertaron 8 intervalos cerrados de la semana pasada directo en `tarea_intervalo` (como `postgres`, solo en `afull-demo`); todo lo demás pasó por la API. Nuevo en `main` hoy: pantalla **Usuarios** y "Mi clave" (`97effd4`), menú plegable en el celular (`ab70067`), **tablero de Inicio** `/inicio` + `GET /api/inicio` (`8fe9cae`; rehecho como **Loop 10** con diseño `docs/LOOP_10_INICIO_DISENO.md`, tests de API, de pantalla y recorrido Playwright, corrigiendo los totales con tope), resumen de rentabilidad coherente, ajustes del celular y del portal (`bf825fa`, `0d52b5f`). Recorrido de todas las pantallas en Vercel (escritorio y 375 px) sin errores.

**Estado de verificación actual:** El monorepo fue inicializado en `D:\sistema-afull` con lint y tipos en verde. Las migraciones `0001` a `0005` fueron aplicadas con éxito en Supabase `afull-dev` (São Paulo) mediante Drizzle. Se asignó la contraseña al rol `afull_api`, las consultas de comprobación dieron los resultados exactos esperados y `pnpm test` pasa **44 de 44 tests en verde** (14 suites backend) contra Supabase `dev` y PostgreSQL 17 en GitHub Actions CI, y `pnpm --filter @afull/web test` pasa **45 de 45 tests web en verde** (9 suites frontend con Vitest y jsdom).
- **Loop 1B CERRADO (CA-1.11 a CA-1.16 verificados):**
  - **Entrega E1 (`3cd0ef5`, `39d0949`):** Shell del frontend (React 19, Vite 8, TanStack Router y Query v5, paleta `#090a0f`, `#111318`, `#ea580c`, sin acentos azules, radios 4–6 px), login, protección de sesión, pantalla de caída de API con reintento, navegación filtrada por capacidades y logout seguro.
  - **Entrega E2 (`c9ee07b`, `b32f63a`):** Componente genérico `TablaAdmin<T>` con 4 estados (cargando, refrescando, error, vacío), búsqueda con debounce de 300 ms, paginador fijo de 25 filas accesible (`aria-live`), manejo de página fuera de rango, módulo de Clientes (listado, alta, edición con `PATCH`, control 409 con aviso detallado de campos modificados, y desactivación con advertencia de OTs abiertas).
  - **Entrega E3 (`2570c07`, `2ea59d8`, `078ca00`, `2546057`, `99151ff`):** API con nombres en OTs y búsqueda por nombre de cliente, detalle de cliente (`/clientes/$id`) con modales para sucursales (GPS validado en Paraguay `[-27.7, -19.2]` y `[-62.7, -54.2]`), contactos (conmutación atómica de `esPrincipal`) y marcas; módulo de OTs (`/ots` y `/ots/$id`) con modales de alta, edición y transición (restringida a `transicionesDesde`, motivo obligatorio al cancelar); formato de fecha prometida sin desfase (D7); sesión completa tras login vía `/api/auth/yo` (`useSesion.ts`), normalización de opcionales vacíos (`resolverSinVacios`); prueba de humo de 9 puntos en verde (`scripts/prueba-humo-e3.ts`) y **recorrido completo de interfaz en navegador Playwright de 15 pasos en verde contra Vercel** (`scripts/prueba-ui.cjs`).
  - **Restricción de tamaño (CA-1.11):** Todos los archivos de `apps/web/src` cumplen estrictamente con `max-lines: 250`.
- **Despliegue en Vercel (`gru1` São Paulo, Node 22) — CA-0.1 CERRADO (cumplido en caliente; cold start aceptado como excepción documentada por el usuario) y CA-0.10 por HTTP verificado:**
  - **Cuelgue anterior de 20 s en `POST /api/auth/login` — Estado: RESUELTO en commit `a588fbb`, CAUSA EXACTA SIN AISLAR** (se aplicaron juntos el puente `req.body → req.rawBody` en `apps/api/src/vercel.ts` y `api.bodyParser: false` en `api/index.js`).
  - **Sondas diagnósticas reales en `gru1` (sobre commit `a588fbb`):** Probe 1 (`POST /api/auth/login` con `{}`) → `400` en **600 ms** (1.ª llamada post-deploy, sin tocar Argon2 ni base de datos) y **460 ms**; Probe 2 (usuario inexistente ejecutando `verificarDummy()` con `@node-rs/argon2` + base de datos, ya con la instancia caliente) → `401` en **295 ms**.
  - **Las 4 mediciones en `gru1` contra Supabase `afull-dev` (pooler 6543):**
    1. **`@node-rs/argon2` en producción:** carga y verifica hashes Argon2id (19 MiB, 2 iteraciones, 1 hilo) sin errores en el runtime Node 22 de Vercel (`200` en login válido y `401` en usuario inexistente con hash dummy). El diseño de autenticación queda con Argon2id (no hace falta `scrypt`).
    2. **Latencia de `POST /api/auth/login` (en frío y en caliente):**
       - **Cold start real del login con Argon2 + DB (medido sobre el deploy de `703c0ec` tras >23 min sin tráfico):** `HTTP 200` en **1253 ms** (`1,25 s`), aceptado como excepción documentada por el usuario el 2026-11-02 en Sección 3.
       - **Ráfaga en caliente (9 muestras cálidas seguidas sobre `a588fbb`):** `147 ms`, `161 ms`, `150 ms`, `150 ms`, `152 ms`, `153 ms`, `163 ms`, `150 ms`, `155 ms` (**mín: 147 ms | mediana: 152 ms | promedio: 153 ms | máx: 163 ms**, total con red incluida, dentro del rango objetivo de **100–300 ms** de **CA-0.1** en caliente).
    3. **20 peticiones simultáneas a `GET /api/clientes` con cookie válida (`CA-0.10` por HTTP sobre `a588fbb`):** **20/20 responden `200 OK`** sin colgarse en **754 ms** de tiempo total de pared (`mín: 228 ms | mediana: 704 ms | máx: 752 ms`).
    4. **CSRF y flags de cookie:** `POST /api/auth/login` con `Origin` inválido devuelve `403` en **277 ms**; `Set-Cookie` en login válido incluye `HttpOnly`, `Secure` y `SameSite=Lax`.
  - **Higiene en `afull-dev`:** Todos los usuarios de prueba usan el prefijo `zz_test_` y son auto-desactivados tras cada suite; base dev en 0 usuarios activos y 0 sesiones abiertas (`limpiar-usuarios-prueba.ts --aplicar`).
- **Qué queda para cerrar Loop 0 al 100%:**
  1. Cargar los secrets restantes de dev en GitHub Actions y correr `tests-dev.yml`.
  2. Realizar el **restore manual completo hecho por una persona** en el proyecto temporal Supabase `afull-restore-drill` y documentarlo en `RESTAURAR.md` (**CA-0.9**). *(Nota: `backup-storage` se pospone al Loop 4, cuando la app empiece a subir fotos a Storage).*

| Pieza | Estado |
| :--- | :--- |
| Documento maestro v3.x | Copiado en `D:\sistema-afull\ARQUITECTURA_V3.md` (con aviso de que `TRASPASO.md` gana en caso de diferencia); `CLAUDE.md` sincronizado. |
| Repositorio y monorepo | Inicializado en `D:\sistema-afull`. Remoto: `https://github.com/Morochief/sistema-afull-v2.git` (rama `main`). `lint` y `typecheck` en verde. |
| Migraciones `0001` a `0006` (SQL) | **Aplicadas con éxito en Supabase `afull-dev`** con Drizzle journal (`0006` tareas, eventos, intervalos y tarifas con btree_gist en extensions). |
| Auth, sesiones, auditoría y seed admin | **Verificado contra Supabase `dev` y en Vercel (`gru1`)**. CA-0.1 cerrado con excepción: verificado en caliente (`147–163 ms`, mediana `152 ms` sobre `a588fbb`); cold start en frío de `1253 ms` sobre `703c0ec` aceptado por el usuario el 2026-11-02 como excepción documentada en Sección 3; CA-0.10 por HTTP (20/20 en 754 ms) verificado; pendientes secrets de `tests-dev.yml` y restore manual de CA-0.9. |
| Tests Loop 0 (Vitest) | **22/22 en verde contra Supabase `dev` y CI** (RLS, anon key `42501`, funciones y default privileges cerrados en `funciones.test.ts`, auth, seed idempotente, inmutabilidad, concurrencia por pooler + `sinPipelining`, CSRF en `csrf.test.ts`). |
| Tests Loop 1A (Vitest) | **16/16 en verde contra Supabase `dev` y CI** (`busqueda.test.ts`, `clientes.test.ts`, `ot.test.ts`, `ot-api.test.ts`). **Loop 1A cerrado (CA-1.1 a CA-1.10)**. |
| Tests Loop 1B (Vitest frontend + contrato) | **45/45 tests web en verde** (9 suites) y **6 tests de contrato/API adicionales**, más **15/15 pasos Playwright UI en verde contra Vercel**. **Loop 1B cerrado (CA-1.11 a CA-1.16)**. |
| Tests Loop 2 (Vitest backend + web) | **Loop 2 CERRADO** (L2.E1 a L2.E4 + auditoría final): 65/65 tests backend en dev (63 en CI sin anon.test.ts), 76/76 tests web, Playwright CA-2.9 9/9 pasos OK contra Vercel. CA-0.3 y CA-2.1 a CA-2.9 cumplidos. |
| Workflows de GitHub Actions | `ci.yml` (en verde en cada push), `tests-dev.yml` (**escrito, sin ejecutar**; requiere secrets `DEV_*`), `backup-db.yml` (**desde 2026-11-17: cron diario contra `afull-demo` con `afull_respaldo`; restaura el archivo cifrado y prueba la API; Storage incluido; ensayado en local, falta la primera corrida real con los secretos del usuario**). |
| `scripts/respaldo-archivos.mjs` | Reemplaza al `backup-storage.mjs` que nunca llegó al repo: bajar / verificar / subir, probado con un Storage en memoria (4/4). |
| Proyectos Supabase `dev` y `prod` | `afull-dev` activo y verificado en São Paulo (`oxthxdnyxabupeebzwmn`); `prod` pendiente. |
| Proyecto Vercel | **Desplegado en `gru1` (Node 22)**: API Hono + React 19 SPA (rewrite `/(.*) -> /index.html` funcional con HTTP 200 en rutas profundas `/ots/:id`), prueba de humo de 9 puntos en verde. |

---

## 1. Qué es el proyecto

Sistema de gestión para una empresa de cartelería y rotulación (Paraguay). Cubre: clientes y órdenes de trabajo (OT), pre-prensa de diseño, taller, montaje en calle con app offline, flota, control en vivo, RR.HH., stock, costeo real y portal de clientes.

La empresa es chica. **Restricción central: no pagar por ahora.** Primera inversión futura prevista: Supabase Pro (USD 25/mes) por backups diarios y ausencia de pausa por inactividad.

El proyecto anterior se rompió por acumulación de parches. Por eso se rediseñó desde cero. **No se tira:** sirve como fuente de datos reales (clientes, sucursales, insumos, tarifas) para importar al sistema nuevo mediante un script con modo de prueba que no escribe nada.

---

## 2. Principios de ingeniería (no negociables)

1. **Eventos inmutables, no contadores.** Horas, estados y consumos son filas históricas. Saldos y costos se calculan sumando eventos.
2. **Restricciones duras en PostgreSQL**, no solo en código: un cronómetro abierto por persona, un viaje abierto por vehículo, idempotencia de eventos de campo, tarifas sin solapamiento.
3. **Nada se borra, todo se desactiva.** El rol de la API no tiene `DELETE` sobre tablas de negocio.
4. **Modularidad atómica.** Ningún archivo supera 250 líneas (lo hace cumplir ESLint `max-lines` y el CI). Un módulo por dominio con `routes.ts`, `service.ts` y tests. Un archivo por modal en el frontend, un hook `useX` por vista.
5. **Toda tabla administrativa** tiene paginación por servidor de 25 filas fijas, buscador con debounce de 300 ms, filtro de estado y rango de fechas.
6. **Guaraníes sin decimales** (`BIGINT`) en totales; tarifas, costos unitarios y costo por km en `NUMERIC(15,4)`. Redondeo una sola vez, al generar el snapshot de cierre de la OT.
7. **Trabajo por loops.** No se avanza al siguiente loop sin cerrar el actual con sus tests y criterios de aceptación.

---

## 3. Decisiones tomadas (no reabrir sin un problema real)

### Despliegue y costos
- **Stack gratuito:** Vercel (runtime **Node**, no Edge) + Supabase Free (región São Paulo) + GitHub Actions.
- **Frontend y API bajo el mismo sitio** (mismo proyecto de Vercel o subdominios del mismo dominio), porque la cookie es `SameSite=Lax` y no viaja entre sitios distintos.
- **Fly.io no es gratis en 2026** (sin plan gratuito, solo créditos de prueba). Queda como destino de migración futura si la API necesita un proceso siempre vivo.
- **Pendiente de verificar:** el plan Vercel Hobby es para uso no comercial según lo conocido. Revisar los términos actuales antes de operar con personal real. Alternativa: Cloudflare Workers, pero su límite de CPU probablemente no alcanza para Argon2.
- Dos entornos desde el día 1: proyectos Supabase `dev` y `prod`.

### Tiempo real
- **Supabase Broadcast**, no `postgres_changes` (este último respeta RLS y requiere Supabase Auth, que no se usa).
- La API publica un mensaje mínimo (tipo de evento e ID, sin datos sensibles) y el navegador vuelve a pedir el dato por la API con su sesión.
- Aislado tras una interfaz portable: `publicarLive()` / `suscribirseLive()`.
- El cronómetro corre en el navegador; solo se emiten cambios de estado (límite gratuito: 2 M mensajes/mes).

### Base de datos y seguridad
- **Dos roles:** las migraciones corren como `postgres`; la API se conecta como `afull_api` (sin ser dueño de nada, sin DDL, `NOBYPASSRLS`). Así la inmutabilidad de la auditoría es real a nivel motor.
- Conexión de la API por el **pooler de transacción (puerto 6543)** con `prepare: false`, `fetch_types: false` y el envoltorio `sinPipelining(sql)` en `apps/api/src/db/client.ts`. Migraciones y backups por conexión directa o pooler en modo sesión (puerto 5432 del pooler).
- **Hallazgo del pooler de transacciones (Supavisor, puerto 6543) — Estado: MITIGADO, CAUSA SIN CONFIRMAR:**
  - *Síntoma:* Al lanzar 20 requests HTTP simultáneas (`CA-0.10`) contra la API usando el pooler 6543, 14 completaban y 6 quedaban colgadas hasta el timeout de 30 s.
  - *Hipótesis (basada en lectura de `postgres@3.4.9`, sin traza aislada de protocolo en Supavisor):* Con `prepare: false`, las consultas con `>= 1` parámetro activan `describeFirst = true`, haciendo que `execute(q)` devuelva `false` y mueva la conexión a la cola `full` (una sola consulta en vuelo por ciclo `ReadyForQuery`). Las consultas con `0` parámetros dejan `describeFirst = false`, por lo que `execute(q)` devuelve `true` y mueve la conexión a la cola `busy`, donde una consulta siguiente puede encadenarse en el mismo socket antes de recibir `ReadyForQuery`. Lo que está demostrado empíricamente es que con las mitigaciones el síntoma desaparece.
  - *Mitigación aplicada y cautelas:*
    1. **Envoltorio `sinPipelining` en `apps/api/src/db/client.ts` y versión fija `postgres@3.4.9`:** asigna `options.onexecute = () => false` en toda `Query` de plantilla (sin alterar el `onexecute` interno que `sql.begin` usa en `BEGIN`), forzando a que `execute(q)` devuelva siempre `false` incluso en consultas de 0 parámetros. **Cautela:** `options.onexecute` es un detalle interno de `postgres-js`, no API pública; por ello `postgres` está fijado en `"3.4.9"` (sin `^`) en `package.json`, y el test de 40 consultas mixtas en `tests/loop0/secuencia.test.ts` detecta cualquier regresión si se decide actualizar la librería.
    2. **Regla de consultas parametrizadas + test estático:** toda consulta ejecutada con `await sql/tx/runner/adminSql` en `apps/api/src` interpola al menos un parámetro `${...}` (incluyendo `WHERE ${true}` en `dondeClientes`/`dondeOTs` y `siguiente_valor(${'CLI'})`). **Cautela:** el test estático por expresión regular en `tests/loop0/secuencia.test.ts` es una red útil pero tiene falsos negativos (no ve `sql.unsafe` ni fragmentos reutilizados), por lo que no sustituye a `sinPipelining`.
    3. **Ejecución en serie de archivos de test (`fileParallelism: false` en `vitest.config.ts`):** no "optimizar" activando paralelismo entre archivos. Todos los archivos de test atacan la misma base `dev`, comparten secuencias globales (como `OT-2026` en `ot.test.ts` CA-1.5) y comparten el cupo de conexiones simultáneas del pooler de Supabase Free Tier.
  - *Pendiente de verificar:* confirmar este comportamiento bajo funciones serverless en Vercel y verificar si la corrida diaria de `tests-dev.yml` basta como actividad para evitar que Supabase pause `dev` por inactividad.
- **RLS activado en todas las tablas**, `REVOKE ALL` a `anon` y `authenticated`, y `REVOKE EXECUTE` sobre funciones (cierra el RPC de PostgREST).
- **Regla para toda tabla nueva** (tres pasos, al final de cada migración):
  ```sql
  ALTER TABLE nueva ENABLE ROW LEVEL SECURITY;
  GRANT <solo lo necesario> ON nueva TO afull_api;   -- nunca DELETE en tablas de negocio
  CREATE POLICY api_acceso ON nueva FOR ALL TO afull_api USING (true) WITH CHECK (true);
  ```
  Tablas append-only (auditoría, eventos): políticas separadas de `SELECT` e `INSERT`, y trigger que bloquea `UPDATE`, `DELETE` y `TRUNCATE`.
- Códigos secuenciales (`OT-2026-0001`, `CLI-0001`) con la función atómica `siguiente_valor()`, **dentro de la misma transacción** que el insert. Nunca `MAX()+1`.
- Capacidades atómicas (`admin`, `comercial`, `diseno`, `taller`, `montaje`, `ver_costos`, `rrhh`) con `CHECK` en la base. Los "roles" son solo plantillas de interfaz. `admin` pasa siempre.

### Autenticación
- Argon2id con `@node-rs/argon2` (OWASP: 19 MiB, 2 iteraciones, 1 hilo; apuntar a 100–300 ms en Vercel). Alternativa si el binario nativo no carga: `scrypt` de `node:crypto`.
- **Excepción documentada CA-0.1 (login en frío en Vercel gru1):** Aceptada por el usuario el 2026-11-02. El tiempo en caliente cumple holgadamente el objetivo (`147–163 ms`, mediana `152 ms` con red incluida desde Paraguay y Argon2id en Node 22). El cold start tras >20 min sin tráfico (`1253 ms`, 1,25 s; causa probable: arranque de la instancia serverless y primera conexión TLS a Supabase) es admisible para la operativa de una oficina chica de cartelería y evita la necesidad de planes de pago con instancias siempre activas.
- Token de 32 bytes aleatorios en la cookie `afull_session` (`HttpOnly`, `Secure`, `SameSite=Lax`). En la base solo se guarda su SHA-256.
- Sesión validada en cada request contra `sesion` y `usuario.activo` (revocación instantánea). Expiración deslizante de 30 días; `last_active_at` se refresca como máximo cada 5 minutos.
- CSRF: `SameSite=Lax` más verificación del header `Origin` en toda petición que modifica datos.
- Fuerza bruta: tabla `intento_login` (5 fallos por usuario o 20 por IP en 15 minutos). Mensaje de error idéntico para usuario inexistente, inactivo o clave mala.
- La auditoría de mutaciones va **dentro de la misma transacción**. La de login/logout va fuera, con `try/catch`, para que una falla de auditoría no deje a todos sin entrar (decisión a documentar en el registro de cambios).
- `metadata` de auditoría nunca lleva contraseñas ni tokens (`limpiarMetadata` los filtra, pero no depender de eso).

### Dominio
- Una OT tiene **una sola sucursal**. La sucursal debe pertenecer al cliente de la OT (FK compuesta).
- `TERMINADO` y `CANCELADO` son **estados finales**. Cancelar exige motivo.
- Máquina de estados de la OT en `packages/shared/machines/ot.ts`:
  `PENDIENTE → EN_DISENO | EN_TALLER | CANCELADO`; `EN_DISENO → EN_TALLER | CANCELADO`; `EN_TALLER → EN_MONTAJE | TERMINADO | CANCELADO`; `EN_MONTAJE → TERMINADO | CANCELADO`.
- Cada transición usa `SELECT ... FOR UPDATE` y exige el campo `desde` (el estado que el usuario veía): si cambió, responde `409`.
- `ot_evento` es el historial inmutable; `orden_trabajo.estado` es solo el último valor.
- Auditoría de flota: se compara el odómetro contra la **distancia de ruta de las paradas planificadas** (`hoja_ruta_parada`), no contra Haversine entre inicio y fin. La línea recta subestima las calles (factor ~1,2–1,5), así que **la alerta es informativa, nunca bloqueante**, y se permiten paradas extra con motivo. Mejor aún: calcular la distancia por ruta con OSRM o similar al armar la hoja de ruta (a evaluar).
- La geocerca de asistencia (100 m) es **disuasiva**, no seguridad dura: el GPS del navegador es falsificable.
- **Precios solo para admin y comercial** (decisión del usuario, 2026-11-03): taller, montaje y diseño nunca reciben dinero (costos de insumos, costo por km, totales de material). Lo filtra **la API** con `puedeVerCostos()` de `@afull/shared`, no solo la pantalla. Toda ruta nueva que devuelva montos debe respetarlo.

---

## 4. Estructura del repositorio

- **Repositorio Remoto Oficial:** `https://github.com/Morochief/sistema-afull-v2.git`
- **Rama principal:** `main`

```
sistema-afull/
├── packages/shared/src/{schemas,formulas,machines,types}/
├── apps/api/src/
│   ├── index.ts                  # monta routers, < 60 líneas, exporta `app` para tests
│   ├── db/client.ts              # postgres-js / Drizzle, prepare: false
│   ├── lib/{errores,paginacion}.ts
│   └── modules/{auth,auditoria,clientes,comercial,preprensa,taller,montaje,flota,rrhh,stock,live,costeo}/
├── apps/web/src/{routes,hooks,lib,components/{ui,forms,modals}}/
├── migrations/                   # 0001..000N, aplicadas con drizzle-kit (con registro)
├── tests/{loop0,loop1,...}/
├── scripts/backup-storage.mjs
├── .github/workflows/{ci,tests-dev,backup-db,backup-storage}.yml
├── TRASPASO.md
└── RESTAURAR.md                  # procedimiento de restore (sin secretos)
```

Stack: pnpm workspaces, React 19 + Vite, TanStack Query v5 y Router, Tailwind + shadcn/ui (paleta `#090a0f`, `#111318`, `#ea580c`, radios 4–6 px), Dexie, Hono, Drizzle, Zod, Vitest, PostgreSQL 17.

---

## 5. Migraciones

Aplicarlas con `drizzle-kit migrate` (conexión admin), **no** pegándolas a mano en el editor SQL, para que `dev` y `prod` tengan el mismo historial. Crear con `drizzle-kit generate --custom --name=...`. Siempre en `dev` primero.

| N.º | Contenido |
| :--- | :--- |
| `0001_fundacion` | `persona`, `usuario`, `sesion`, `permiso_capacidad` (con `CHECK`), `secuencia_contador` + `siguiente_valor()`, `evento_auditoria` (`ON DELETE RESTRICT`, triggers contra `UPDATE`/`DELETE`/`TRUNCATE`), trigger `updated_at`, RLS + `REVOKE` a `anon`/`authenticated`, `REVOKE EXECUTE` de funciones |
| `0002_rol_api` | Rol `afull_api` (`NOINHERIT`, `NOBYPASSRLS`, `statement_timeout 15s`), `GRANT` mínimos, políticas. La contraseña se asigna aparte con `ALTER ROLE` y **no va en el repo** (`openssl rand -hex 32`) |
| `0003_intento_login` | Tabla de intentos de login |
| `0004_clientes_ot` | `pg_trgm` (esquema `extensions`), `cliente`, `cliente_contacto`, `cliente_marca`, `sucursal` (GPS dentro de Paraguay), `orden_trabajo` (FK compuesta sucursal-cliente), `ot_evento` (inmutable) |
| `0005_default_privileges_funciones` | `ALTER DEFAULT PRIVILEGES FOR ROLE postgres REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC, anon, authenticated;` (global, sin `IN SCHEMA`) y barrido idempotente en `public`. Cierra la herencia implícita de `EXECUTE` en funciones nuevas para `anon`/`authenticated`/`afull_api`. |
| `0006_tareas_cronometro` | `btree_gist` (en extensions), `tarea`, `tarea_evento` (inmutable), `tarea_intervalo` (inmutable, EXCLUDE sin solapamiento), `persona_tarifa_horaria` (EXCLUDE sin solapamiento). |
| `0007_comercial` | `proyecto`, `presupuesto`, `presupuesto_item` (con sucursal opcional y FK compuesta multitenant), `presupuesto_evento` (inmutable para afull_api), ALTER `orden_trabajo` (`presupuesto_id`, `proyecto_id`, `monto_presupuestado_gs` inmutables tras asignación). |
| `0008_comercial_blindaje` | (auditoría Claude Code) `IS DISTINCT FROM` en el trigger de OT↔presupuesto; ítems no cambian de presupuesto y bloquean la cabecera `FOR SHARE`; cabecera congelada fuera de `BORRADOR` (`fn_presupuesto_congelado`); `total_gs >= 0`; total obligatorio salvo en `BORRADOR`/`ANULADO` (el `CHECK` de 0007 impedía anular un borrador). **Pendiente de aplicar en `afull-dev`.** |
| `0009_campo_flota` | (Claude Code, Loop 4) `sede` (geocerca), `vehiculo`, `hoja_ruta` + `hoja_ruta_persona` + `hoja_ruta_parada` (motivo obligatorio en EXTRA/OMITIDA), `viaje` (un abierto por vehículo y por conductor, un solo cierre, km_fin ≥ km_inicio), `marcacion_asistencia` (inmutable). Aplicada en `afull-dev`. |
| `0010_tarea_diseno` | Tipo de tarea `DISENO` (Nachi registra su tiempo como todos). `diseno` entra a "Mi trabajo", Control en Vivo y personas asignables. Aplicada en `afull-dev`. |
| `0011_iva_disenos` | (A) `presupuesto.iva_gs` (IVA 10 % aparte, congelado al enviar). (B) `diseno_version` (enlace de Drive, origen cliente/diseñadora, una pendiente por OT, una sola revisión, inmutable). Aplicada en `afull-dev`. |
| `0012_procesos_margen` | Catálogo `tipo_tarea` (procesos administrables, `tarea.tipo` pasa de `CHECK` a FK, 26 procesos iniciales de las planillas); margen **sobre la venta** (`CHECK margen_pct < 100`, default 30) y `precio_final_gs` (redondeo manual) congelado al enviar. Aplicada en `afull-dev`. |
| `0013_insumos_consumos` | (Loop 5, sin stock) `insumo`, `insumo_precio` (historial inmutable), `consumo_insumo` (inmutable, costo congelado, corrección por negativo, tarea de la misma OT por FK compuesta). Aplicada en `afull-dev`. |
| `0014_costeo` | (Loop 6) `ot_costeo`: snapshot **inmutable** del costo real (mano de obra, material, km, total, venta, margen) generado en la misma transacción que pasa la OT a TERMINADO o CANCELADO; único redondeo. Índices para viajes por hoja y paradas por OT. Aplicada en `afull-dev`. |
| `0015_permisos` | (Loop 8) `solicitud_permiso` (formulario de la empresa; solo cambian estado y descuento; número `PER-AAAA-NNNN`; idempotente) y `solicitud_permiso_evento` (firmas, inmutable). Aplicada en `afull-dev`. |
| `0016_portal` | (Loop 9) `portal_acceso` (token solo como SHA-256, vence, se revoca sin reactivar) y `pedido` (`PED-AAAA-NNNN`, local del mismo cliente por FK compuesta, se resuelve una vez en OT o presupuesto del mismo cliente o se descarta con motivo); `uq_ot_id_cliente` en `orden_trabajo`. Aplicada en `afull-dev`. |
| `0017_sin_senal` | (Loop 4, L4.E4) Marcas "sin señal" y hora real de lo cargado sin conexión: `marcacion_asistencia.sin_senal` y `recibida_at`, `viaje.inicio_sin_senal`/`cierre_sin_senal` (con el trigger de cierre protegiendo el del inicio), `hoja_ruta_parada.cierre_sin_senal`. Aplicada en `afull-dev`. |
| `0018_archivos` | (Loop 4, L4.E3) `archivo` (odómetro, evidencia de parada, muestra de tarea, comprobante de permiso, foto de pedido; una sola referencia por `CHECK`; solo `PENDIENTE → SUBIDO`; sin `DELETE`/`TRUNCATE`; una foto de odómetro por viaje y momento) y bucket privado `afull-archivos` en `storage.buckets` (10 MB, JPEG/PNG/WebP/PDF; se saltea sin Storage y avisa sin fallar si no hay permiso). **Aplicada en `afull-dev` el 2026-11-09** (conector de Supabase, con su fila en `drizzle.__drizzle_migrations`); bucket creado privado. |

| `0019_hoja_ruta_ot` | (Loop 11) Hoja de ruta por OT: `orden_trabajo.hoja_estado` (BORRADOR/ACTIVA/CERRADA, default ACTIVA para lo existente), `hoja_notas`, `hoja_activada_at`, `hoja_whatsapp_at`, `hoja_cerrada_at`; plan de la tarea: `fecha_trabajo`, `cantidad` (> 0), `unidad`, `minutos_estimados` (1–10000); índice por persona y día. |

| `0020_tanda_compartida` | (Loop 12) `tanda` y `tanda_tarea` (inmutables), `tarea_intervalo.tanda_id` (inmutable por trigger) y vista `v_mano_obra` (`security_invoker`): mano de obra por tramo cerrado y tarea, repartida por m² en las tandas. Toda consulta de costo de mano de obra lee de la vista. |

| `0021_diseno_autoverificacion` | (Loop 19) `diseno_version`: `autoverificada`, `motivo_cambio`, `anulada_por/at`, `motivo_anulacion`, `observado_por/at`, estado `ANULADA`; trigger de revisión ampliado (pendiente → aprobada/observada/anulada una vez; autoverificada → observada por la oficina una vez). |

| `0025_rol_respaldo` | (Loop 0, cierre) rol `afull_respaldo` de solo lectura (`BYPASSRLS`, `SELECT` en `public` y `drizzle`, también en las tablas futuras) para `pg_dump`; sin clave en la migración. |
| `0024_constancia_entrega` | (Loop 17) `hoja_ruta_parada`: `receptor_nombre`, `receptor_cargo`, `completada_por` (fijos una vez cargados, trigger); `orden_trabajo.lleva_remision`; `archivo` tipo `REMISION_PARADA` (una subida por parada). |
| `0028_montaje_logistica` | (Loop 22, ajuste) el montaje va en Logística: Montaje / colocación y Reparación pasan a `LOGISTICA`, se suman Desmontaje e Instalación y sale el área `MONTAJE` del `CHECK`. |
| `0027_areas_trabajo` | (Loop 22) `tipo_tarea.area` con las 10 áreas de aFull (`ck_tipo_tarea_area`), nombre único por área (`uq_tipo_tarea_area_nombre`), `con_medidas` (antes `TIPOS_CON_MERMA` en el código), renombres según la lista de José, "Carpintería" (proceso) desactivado y 16 procesos nuevos. |
| `0026_recibos` | (Loop 21) `empresa_dato` (una fila: datos de aFull para el encabezado), `factura_cliente` (número `001-001-0000123` único; solo cambian las columnas de anulación), `recibo` (número `REC-AAAA-NNNN`, clave de idempotencia; solo cambian las de anulación) y `recibo_aplicacion` (inmutable; FK compuestas para no mezclar clientes). Trigger que no deja cobrar más que el monto de la factura ni cobrar una anulada; anular no se deshace; no se anula una factura con cobros vigentes. Vista `v_factura_saldo`. Sin `DELETE`. |
| `0023_asistencia_cuadrilla` | (Loop 16) `marcacion_asistencia`: `origen` (PROPIA/CUADRILLA/REMOTO), `marcada_por`, `hoja_ruta_id`, `motivo_remoto`; CHECK por origen. Sigue inmutable; permisos sin cambios. |
| `0022_correccion_horas` | (Loop 13) `tarea_intervalo`: `origen` (RELOJ/MANUAL), `cargado_por`, `motivo_manual`, `cerrado_por`, `motivo_correccion`, motivo de cierre `CORRECCION`; tabla inmutable `intervalo_correccion` (solo acorta, una por tramo); vista `v_tramo` (hora de fin efectiva) y `v_mano_obra` sobre ella. Toda consulta de tiempo lee `v_tramo` / `v_mano_obra`. |

Notas de `0004`: `cliente` no lleva `token_portal` todavía (es del Loop 8; guardarlo **hasheado**, como las sesiones). `orden_trabajo` no lleva `presupuesto_id` ni `pedido_id` todavía; se agregan con `ALTER TABLE` cuando existan esas tablas. Verificar que `pg_trgm` en el esquema `extensions` funcione en el proyecto.

---

## 6. Estado por loop

Orden (decisión del usuario, 2026-11-02; ver `docs/MAPA_REQUISITOS.md`): 0 Base → 1 Clientes + OT → 2 Tareas, cronómetro y Control en Vivo → 3 Comercial (presupuestos y proyectos) → 4 Campo offline y flota → 5 Stock → 6 Costeo → 7 Pre-prensa → 8 RR.HH. → 9 Portal B2B.
(Costeo se corre al Loop 6 porque se nutre de Comercial, Campo y Stock; Comercial entra en Loop 3 para ordenar el origen de las OTs).

### Loop 0: Base (22/22 tests + CA-0.1 en caliente y CA-0.10 por HTTP en Vercel verificados; CA-0.1 cerrado con excepción; pendientes tests-dev.yml y restore manual de CA-0.9)

Tareas: 1 decidir API (Vercel Node, cerrada) · 2 repo + reglas de lint · 3 dos proyectos Supabase · 4 conexión y migraciones · 5 migraciones 0001–0003 y 0005 · 6 auth · 7 capacidades + seed del primer admin · 8 auditoría · 9 CI · 10 backups · 11 deploy y prueba de humo.

Criterios de aceptación:
- **CA-0.1** Login con Argon2id, cookie segura, fila en `sesion`; **medido en el entorno desplegado (`gru1`, Node 22)**: ráfaga de 9 muestras cálidas entre `147 ms` y `163 ms` (mediana `152 ms`, promedio `153 ms`, total con red incluida sobre `a588fbb`, dentro del objetivo de `100–300 ms`), cookie con `HttpOnly; Secure; SameSite=Lax`; el arranque en frío real del login con Argon2 + DB dio `1253 ms` (sobre `703c0ec` tras >23 min sin tráfico), seguido de `318 ms` en la 2.ª llamada inmediata. (**Verificado en caliente; cold start de 1253 ms aceptado por el usuario el 2026-11-02 como excepción documentada en Sección 3**)
- **CA-0.2** Desactivar un usuario invalida su cookie en la siguiente request (401). (**Verificado**)
- **CA-0.4** Sin la capacidad: 403. (**Verificado**)
- **CA-0.5** Toda acción sensible genera `evento_auditoria`; si la mutación falla, la auditoría se revierte con ella. (**Verificado**)
- **CA-0.6** CI: `tsc --noEmit`, lint y Vitest en verde. (**Verificado en GitHub Actions**)
- **CA-0.7** Con la `anon key`, ninguna tabla responde ni acepta escrituras (test recorre `information_schema` y verifica error `42501` en PostgREST); las funciones no se invocan por RPC. (**Verificado**)
- **CA-0.8** `UPDATE`/`DELETE`/`TRUNCATE` sobre `evento_auditoria` fallan, y `afull_api` no puede hacer `DROP`/`DISABLE TRIGGER`. (**Verificado**)
- **CA-0.9** Backup diario con restore verificado automáticamente **más un restore manual completo hecho una vez por una persona**. Sin ese restore manual, no está cumplido. (Pendiente)
- **CA-0.10** 20 requests simultáneas por el pooler sin errores de prepared statements ni de conexiones. (**Verificado a nivel DB, en `ot-api.test.ts` y por HTTP en Vercel `gru1`: 20/20 `GET /api/clientes` responden `200 OK` en `754 ms` de pared; observación: la distribución `228–752 ms`, mediana `704 ms`, sugiere atención casi en serie**)
- **CA-0.11** El CI falla si algún archivo supera 250 líneas. (**Verificado**)
- **CA-0.3 (cronómetros concurrentes) se movió al Loop 2**: necesita tablas que aún no existen.

Tests: `tests/loop0/{anon,auditoria,usuarios,secuencia,auth,auditoria.service,seed}.test.ts`. El test de la `anon key` no corre en CI (necesita la API REST de Supabase); correrá a diario contra `dev` en `tests-dev.yml` (pendiente). Los tests tienen un guard `TEST_ENV=dev` y **nunca se corren contra `prod`**.

### Loop 4 (L4.E4): Sin señal en la calle — IMPLEMENTADO (Claude Code, 2026-11-03), sin commit

Cola en el celular para marcación, viajes, paradas y material; se manda sola al volver la señal, en orden, con la hora real (acotada y marcada "sin señal"); la app abre sin señal (service worker). Detalle: `docs/LOOP_4_DISENO.md` §6. **Falta probarlo en celulares reales.**

### Loop 4 (L4.E3): Fotos y archivos — EN MAIN (`6ad91b3`) Y VERIFICADO CONTRA SUPABASE REAL (2026-11-09)

Migración `0018_archivos.sql`: tabla `archivo` (inmutable salvo `PENDIENTE → SUBIDO`) y bucket **privado** `afull-archivos` en Supabase Storage (lo crea la migración). La foto va del celular directo a Storage con URL firmada; la API confirma mirando el tamaño y tipo reales (CA-4.7). Cuatro usos: **odómetro obligatorio** al iniciar y cerrar el viaje + evidencias de montaje por parada, muestras de impresión por tarea, comprobante de permiso (foto o PDF) y fotos del pedido desde el portal. Sin señal, las fotos quedan en el celular (IndexedDB) y suben solas después de las acciones. **Requiere `SUPABASE_SECRET_KEY` en Vercel** (sin ella: 503). Detalle y supuestos: `docs/LOOP_4_DISENO.md` §7.

### Loop 9: Portal del cliente — COMPLETO (en main, `ae180f8`)

Enlace sin contraseña (token en el fragmento, hasheado en la base, header `Authorization: Portal`, sin cookies), el cliente ve sus OTs sin montos y pide trabajos por local; Comercial los convierte en OT o presupuesto o los descarta. Detalle y supuestos: `docs/LOOP_9_DISENO.md`. **No dar enlaces a clientes reales hasta salir a producción** (bloqueo §12).

### Loop 8: RR.HH. — COMPLETO (en main, `a9780e1`)

Solicitudes de permiso como el formulario de papel: el empleado pide → el jefe (admin) autoriza → RR.HH. registra con descuento sí/no; firmas inmutables, plazo de 24 h marcado, comprobante por enlace. Pantalla de asistencia para RR.HH. Detalle y supuestos: `docs/LOOP_8_DISENO.md`.

### Loop 6: Costeo real — COMPLETO (en main, `650a0fe`)

Costo real por OT = horas cronometradas × tarifa vigente del día + material con costo congelado + km de viajes repartidos entre las OTs de la hoja. Se congela (único redondeo) al terminar o cancelar la OT. Sección en la OT y en el proyecto, y listado "Rentabilidad". Solo admin y comercial. Supuestos a confirmar en `docs/LOOP_6_DISENO.md` §6.

### Loop 5: Insumos y consumos — COMPLETO (en main: `2613f63`, `074988d`, `4683c1c`); catálogo real importado en `afull-dev`

Sin stock (decisión del usuario): cada operario carga lo que usó, con costo congelado; merma de bobina y plancha compartida para Edu; importador del Excel de insumos (246 listos, 15 a revisar; **no aplicado** por el bloqueo de datos reales). Pantallas: Material en "Mi trabajo" y "En la calle", Merma y Compartido para impresión/ploteo/corte, sección "Material usado" en la OT con corrección por negativo, catálogo `/insumos` (admin). Recorrido `scripts/prueba-loop5.cjs` 7/7. **Precios solo para admin y comercial** (filtrado en la API). **Catálogo real:** el usuario autorizó importarlo en `afull-dev` (2026-11-03): 255 insumos (1 sin precio). Detalle: `docs/LOOP_5_DISENO.md`.

### Loop 7: Diseño y verificación — IMPLEMENTADO (Claude Code, 2026-11-03), sin commit

Se adelantó por decisión del usuario. Enlace de Drive por versión, verificación obligatoria de Juan o Sofi (también para el diseño del cliente), cola "Para producir" de Edu, carga desde "Mi trabajo" para Nachi. Detalle: `docs/LOOP_7_DISENO.md`. Además: **IVA aparte** en presupuestos y selector de markup en el borrador.

### Loop 4: Campo y flota — BASE, API Y PANTALLAS (Claude Code, 2026-11-03); pantallas sin commit

L4.E1 (`0009` + fórmulas geo) y L4.E2 (API de flota, hojas de ruta, campo y asistencia) con pruebas `tests/loop4/` (CA-4.1 a CA-4.6). L4.E3 y L4.E4 implementadas después (ver arriba). Supuestos a confirmar en `docs/LOOP_4_DISENO.md` §0.

### Loop 3: Comercial — IMPLEMENTADO (Claude Code, 2026-11-03), pendiente de commit y confirmación

Presupuestos (borrador, ítems con sucursal opcional, enviar con total exacto calculado en el servidor, versiones, rechazar, anular, aprobar todo o nada), aprobación → 1 OT o proyecto + 1 OT por sucursal con monto presupuestado (Σ = total exacto), proyectos (cerrar/cancelar solo con OTs finales), OT directa asociable a un proyecto, hoja de impresión/PDF desde el navegador. Criterios CA-3.1 a CA-3.10 con pruebas en `tests/loop3/` y `scripts/prueba-loop3.cjs`. Detalle: `docs/LOOP_3_DISENO.md` §11.

### Loop 1: Clientes y OT (Loop 1A y Loop 1B CERRADOS)

Partido en dos. **1A** (base y API, **CERRADO**): migración `0004`, esquemas y máquina de estados en `shared` (`puedeTransicionar`, `esEstadoFinal`), infraestructura común (`ErrorApp`, `traducirErrorPg`, paginación), módulos `clientes` y `comercial`, tests (`busqueda.test.ts`, `clientes.test.ts`, `ot.test.ts`, `ot-api.test.ts`). **1B** (frontend, **CERRADO**): shell (React 19, Vite 8, TanStack Router y Query v5, login, layout accesible), componente genérico `TablaAdmin<T>` con 4 estados, hooks `useClientes`/`useOTs`/`useOT`, modales de alta, edición y transición con control 409 y confirmación atómica, formato de fechas sin desfase (D7), deploy a Vercel `gru1` y prueba de humo automatizada de 9 puntos en verde.

Criterios 1A (**todos verificados**): CA-1.1 paginación fija de 25 · CA-1.2 búsqueda < 100 ms **en la base** con 5000 registros · CA-1.3 GPS en Paraguay (Zod y base) · CA-1.4 máquina de estados aplicada (400 salto inválido y bloqueo de edición en estados finales, 409 dato viejo) · CA-1.5 código de OT sin duplicados ni huecos bajo concurrencia · CA-1.6 sucursal del cliente de la OT · CA-1.7 sin borrado físico (`42501` en `DELETE`) · CA-1.8 `ot_evento` en la misma transacción y coherente con el estado · CA-1.9 test de `anon key` sigue en verde (`42501`) · CA-1.10 todos los endpoints exigen `comercial` o `admin`.

Criterios 1B (**todos verificados**):
- **CA-1.11** Tabla con búsqueda con debounce 300 ms, filtros y paginador fijo de 25 con bordes deshabilitados y región `aria-live`; todos los archivos del frontend y monorepo cumplen estrictamente ≤ 250 líneas (`max-lines: 250`).
- **CA-1.12** Expulsión limpia: sesión expirada o usuario desactivado revoca acceso inmediatamente (401), limpia caché y redirige a `/login` con retorno seguro; caída de API renderiza pantalla con botón de reintento sin expulsar.
- **CA-1.13** Control de concurrencia optimista visible (409): modal de edición detalla campos modificados por otro usuario y preserva los inputs locales para permitir sobreescritura informada sin reintento ciego.
- **CA-1.14** Formato estricto de fechas y moneda: fecha prometida `2026-11-05` renderiza `05/11/2026` sin desfase de zona horaria (`formatearFechaDate`); moneda en Guaraníes sin decimales (`formatearGs`).
- **CA-1.15** Sub-recursos y pertenencia: sucursales con GPS en Paraguay, contacto principal con conmutación atómica sin dobles principales, marcas.
- **CA-1.16** Máquina de estados de OT en UI: modales restringen opciones a `transicionesDesde`, motivo obligatorio al cancelar, línea de tiempo ordenada de `ot_evento`, búsqueda cruzada de OTs por nombre de cliente.

Limitaciones conocidas: la búsqueda trigram no ignora acentos ("Cañete" ≠ "Canete"); si molesta, agregar `unaccent` en un loop posterior. Los datos `zz_test_*` de OT no se pueden limpiar (historial inmutable), así que `dev` acumula residuo esperable.

---

## 7. Verificaciones pendientes (cosas que se dieron por probables, no comprobadas)

- [x] Login y hash en Vercel: tiempo de 100–300 ms, **incluyendo cold start**; que `@node-rs/argon2` cargue en el runtime Node de Vercel (CA-0.1): **Cumplido en caliente en `gru1` (Node 22, commit `a588fbb`)** (`@node-rs/argon2` carga y verifica; 9 muestras cálidas `147–163 ms`, mediana `152 ms` con red incluida). **Cold start en frío (`1253 ms` sobre `703c0ec`) aceptado como excepción documentada por el usuario el 2026-11-02 en Sección 3.**
- [x] Comportamiento del pooler de transacciones (puerto 6543 con `sinPipelining` y `fetch_types: false`) desde funciones serverless de Vercel bajo peticiones concurrentes: **VERIFICADO en `gru1` (commit `a588fbb`)**. 20 requests simultáneas a `GET /api/clientes` con cookie válida devuelven **20/20 `200 OK`** en `754 ms` de pared (`min: 228 ms | mediana: 704 ms | max: 752 ms`). *Observación (sin causa confirmada):* el escalonamiento `228–752 ms` frente a ~150–200 ms de una petición cálida sugiere atención casi en serie (cola en una sola instancia/hilo o en el pooler).
- [ ] Términos del plan Vercel Hobby para uso comercial antes de operar con personal real.
- [x] Que Supabase permita `CREATE ROLE afull_api` y cómo se escribe el usuario en el pooler: **VERIFICADO**. Supabase permite `CREATE ROLE` sin error y el usuario en el transaction pooler 6543 es `afull_api.<ref-proyecto>`.
- [x] Que el rol funcione con RLS como se espera (políticas por rol): **VERIFICADO**. 16 tests de Loop 0 en verde contra Supabase `dev`.
- [x] Si `pg_dump` conecta desde runners de GitHub (IPv4): **VERIFICADO en corrida #2 de GitHub Actions (`cbd4a7c`)**. Conecta al Session Pooler puerto 5432 sin errores.
- [ ] Rutas y respuestas de la API de Storage en `backup-storage.mjs`. **Desde L4.E3 la app sube archivos**: el respaldo de Storage pasa a ser necesario antes de producción (sigue sin probar).
- [x] L4.E3 contra Supabase real (2026-11-09, desde el navegador sobre Vercel con un usuario `zz_test_`): subida firmada 200, confirmación con tamaño real, descarga firmada 200 `image/jpeg`; URL pública del objeto → 400 (bucket privado); 6 MB declarados como 1000 bytes → 400 y objeto borrado. Pendiente: `scripts/prueba-fotos.cjs` completo contra Vercel (desde acá la red no llega a `vercel.app`).
- [x] Artefactos en repo público: Actions sin costo y retención máxima de 90 días (docs de GitHub, verificado 2026-11-17). **Ojo:** en repo público los cron se apagan tras 60 días sin actividad; `backup-db.yml` se reactiva solo por API (sin verificar que alcance).
- [ ] Que el proyecto Supabase no se pause en un feriado largo: el respaldo diario de demo hace consultas reales todos los días (Supabase cuenta la actividad de la base); `afull-dev` tiene la corrida diaria de `tests-dev.yml`. Confirmar después de un feriado.
- [ ] Limitar el esquema expuesto de la API de datos de Supabase (la app no usa PostgREST): tercera barrera, ver dónde está la opción en el panel.
- [ ] Hacer un restore manual completo y escribir `RESTAURAR.md`: `RESTAURAR.md` y `.github/workflows/backup-db.yml` implementados; corridas automáticas verificadas; pendiente simulacro manual en Supabase `afull-restore-drill`.
- **Dato conocido de `pg_default_acl` en Supabase:** el default ACL de `postgres` para tablas en `public` incluye `service_role=Dxtm` (`DELETE, TRUNCATE, REFERENCES, TRIGGER, MAINTAIN`, además de ignorar RLS). No afecta a `afull_api` (que no tiene `DELETE`) y el `TRUNCATE` sobre tablas inmutables sigue bloqueado por triggers, pero confirma que la `service_role key` jamás debe salir de GitHub Secrets.

---

## 8. Backlog por loop (renumerado por decisión del usuario; ver `docs/MAPA_REQUISITOS.md`)

- **Loop 2 (CERRADO):** CA-0.3, CA-2.1 a CA-2.9 cumplidos. Bloqueo de OT final con tareas en curso, prohibición de inicio en OT final, bloqueo de desactivación de persona con intervalo abierto, guarda de rutas por capacidad en AppLayout, reloj con desfase simulado y recorrido Playwright 9/9 OK.
- **Loop 3: Comercial (presupuestos y proyectos; diseño en `docs/LOOP_3_DISENO.md`):** presupuesto (borrador, ítems con sucursal opcional, enviar, versiones, aprobación todo o nada), proyecto como contenedor de N OTs multi-local, cálculo y monto presupuestado por OT con ajuste de resto, impresión/PDF limpio desde navegador.
- **Loop 4: Campo offline y flota (antes Loop 3):** cola Dexie, blobs de fotos en Storage, viajes con odómetro y GPS, asistencia con geocerca de 100 m, fotos de evidencia de montaje y muestras de impresión (REQ-03), reparto de km entre OTs.
- **Loop 5: Stock e insumos (antes Loop 4):** consumo_insumo con movimiento_stock en la misma transacción, merma y aprovechamiento de material (REQ-04), prorrateo de planchas entre OTs.
- **Loop 6: Costeo real (antes Loop 5):** snapshot de costeo al cierre de OT (horas × tarifa + insumos + km × costo por km), margen real por OT y consolidado por proyecto.
- **Loop 7: Pre-prensa y diseño (antes Loop 6):** máquina de estados de aprobación Nachi → Sofi → Juan (REQ-06), botón "Abrir original en Drive" para Edu.
- **Loop 8: RR.HH. y permisos (antes Loop 7):** permisos y justificaciones con comprobante.
- **Loop 9: Portal B2B de clientes (antes Loop 8):** token_portal hasheado, acceso por enlace sin contraseña, aquí nace pedido por local con foto.
- **Fuera de v1, con punto de enganche anotado:** retrabajos y garantías, mantenimiento de vehículos, notificaciones al cliente (WhatsApp/email). Pantalla propia de Edu (REQ-02) a evaluar tras uso de Mi trabajo; OCR de planillas (REQ-07) descartado por costo/fiabilidad.

---

## 9. Diferencias entre el documento maestro y lo decidido después

El documento maestro (`ARQUITECTURA_V3.md` en la raíz) se escribió antes de varias correcciones. Si hay conflicto, **gana este archivo (`TRASPASO.md`)**. Actualizar el maestro con un registro de cambios en lugar de pretender que es definitivo.

- El maestro menciona `postgres_changes`: se reemplazó por **Broadcast**.
- Los criterios CA-0.7 a CA-0.11 y el rol `afull_api` se agregaron después; el maestro puede no tenerlos.
- CA-0.3 se movió al Loop 2.
- `0004` omite `token_portal`, `presupuesto_id` y `pedido_id` en `cliente` / `orden_trabajo` (llegan con sus loops).
- El maestro dice que el SSE y `pg-boss` quedan fuera; confirmado: no se usan.

---

## 10. Variables de entorno y secretos

Nunca en el repo. Locales en `.env` y `.env.test` (en `.gitignore`); en producción, en Vercel y en GitHub Secrets.

| Variable | Uso |
| :--- | :--- |
| `DATABASE_URL` | La API (rol `afull_api`, pooler 6543) |
| `DATABASE_URL_ADMIN` | Migraciones y tests (rol `postgres`, directa o pooler en modo sesión) |
| `DATABASE_URL_API` | Tests (rol `afull_api`) |
| `APP_ORIGIN` | Verificación de `Origin` (CSRF) |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Test de la `anon key` y cliente Realtime |
| `SUPABASE_SECRET_KEY` | (L4.E3) Fotos y archivos: firmar subidas y descargas en Storage. **Solo en Vercel** (servidor); nunca en el frontend ni en el chat. Sin ella, `/api/archivos` responde 503 |
| `STORAGE_BUCKET` | Opcional (por defecto `afull-archivos`) |
| `ALMACENAMIENTO` | Solo local: `memoria` imita Storage para probar sin Supabase. Ignorada en producción |
| `TEST_ENV` | Debe ser `dev` para que corran los tests |
| GitHub Secrets | `DEV_*`, `PROD_DATABASE_URL_BACKUP`, `BACKUP_PASSPHRASE`, `PROD_SUPABASE_URL`, `PROD_SUPABASE_SERVICE_KEY`, `RCLONE_CONF` |

**Guardá `BACKUP_PASSPHRASE` también en un gestor de contraseñas.** Si solo existe en GitHub y se pierde el acceso, los respaldos cifrados son inútiles. La `service_role key` da acceso total: solo en secrets de un repositorio **privado**, nunca en el frontend.

---

## 11. Cómo trabajar (para Claude Code o una sesión nueva)

1. Leer este archivo (`TRASPASO.md`) y el documento maestro (`ARQUITECTURA_V3.md`) completos. Resumir el estado en 10 líneas para confirmar alineación.
2. Tratar todo lo "sin verificar" como tal. Marcar con claridad lo que no se pudo ejecutar.
3. No reabrir decisiones de la sección 3 sin un problema real; si lo hay, explicarlo.
4. Verificar precios, límites y versiones actuales de servicios externos antes de afirmarlos.
5. Antes de cerrar una tarea: tests en verde, lint en verde, archivo ≤ 250 líneas, y actualizar la sección 0 y "Siguiente paso".
6. Los fallos de tests no se "ajustan para que pasen": primero se investiga si revelan un permiso o una restricción mal puestos.

---

## 12. Siguiente paso

> **Excepción al principio 7 (2026-11-02, decisión del usuario):** se inició y cerró Loop 1B con el Loop 0 abierto en dos puntos: (a) CA-0.9, el simulacro manual de restore en `afull-restore-drill`; (b) los secrets `DEV_*` restantes y la corrida de `tests-dev.yml`. **Bloqueo:** no se crea `afull-prod` con datos reales ni se carga ningún dato real hasta cerrar (a) y (b). Nota: los artefactos de backup duran 30 días; si el simulacro se hace después del 2026-12-02, volver a correr `backup-db.yml`.


> **Excepción al bloqueo (2026-11-03, decisión del usuario):** se importa el catálogo real de insumos en `afull-dev` (solo dev). `afull-prod` y el resto de los datos reales siguen bloqueados.

0. **Reunión con Sofi (10/11, notas del 17/11): primero lo de la reunión.** Loops 18 (cm, medida total y L18.E2 desperdicio aprovechado) y 19 (Nachi, `0021`) en `main`. **Orden del usuario (17/11):** 13 corregir horas (hecho, `0022`) → planilla de horas para pagar y pre-factura en Excel (Loop 20, hecho, sin migración) → 14 panel de Gerardo (hecho, sin migración) → 15 historial (hecho, sin migración) → 16 cuadrilla (hecho, `0023`) → 17 constancia de entrega (hecho, `0024`). **Lista completa.** Guía de uso al día (17/11). Loop 0 de respaldos hecho en código (`0025`); faltan los 2 secretos del usuario, la primera corrida real y su simulacro. **Decisión del usuario (17/11): todo sigue en plan free** (no Vercel/Supabase Pro). **Loop 21 (18/11, pedido de Juan): recibos de dinero y cobranzas (`0026`).** Supuestos a confirmar con Juan: numeración propia `REC-AAAA-NNNN`, solo guaraníes, lista de medios, retenciones como un monto, cobrador = quien emite. Siguen: `search_path` de los triggers viejos. La calculadora de adhesivo del viejo queda cubierta por el Loop 18.
0. **Loop 12 (tanda compartida) en `main` con `0020`.**
0. **Loops 12 a 17 diseñados (2026-11-10, decisión del usuario, en este orden):** 12 horas de máquina compartidas (`docs/LOOP_12_HORAS_COMPARTIDAS_DISENO.md`), 13 corregir y cargar horas a mano, 14 panel de Gerardo, 15 historial de terminadas del operario, 16 asistencia de cuadrilla y marcación remota, 17 constancia de entrega. Cada diseño tiene sus supuestos a confirmar. Después: reportes exportables (planilla de horas para pagar y pre-factura). Loop 11 y `0019` ya en `afull-dev` y `afull-demo`.
0. **Después de la demo (2026-11-09):** `search_path` fijo en las 14 funciones de trigger; prueba en celulares reales; backup de `afull-demo` si se sigue usando; Vercel Pro y Supabase Pro antes de operar con datos reales; sincronizar `D:\sistema-afull`.
0. **L4.E3 cerrada en `afull-dev` (2026-11-09):** commit `6ad91b3`, CI verde, `0018` aplicada, `SUPABASE_SECRET_KEY` cargada en Vercel por el usuario, subida real verificada. Siguen: menú lateral plegable en el celular; `search_path` fijo en las funciones de trigger (aviso del linter de Supabase, 14 funciones); prueba en celulares reales.
1. **Commit del Loop 3 completo** (L3.E1-fix, L3.E2, L3.E3, L3.E4; archivos de Claude Code en el disco, ver `MESA_CLAUDE.md`) y aplicar `0008` en `afull-dev` con `pnpm db:migrate`. Correr `node scripts/prueba-loop3.cjs` contra Vercel.
2. **Confirmación del usuario** del cierre del Loop 3 (CA-3.1 a CA-3.10) y del supuesto de **IVA incluido**.
3. **Loop 4:** confirmar los supuestos de `docs/LOOP_4_DISENO.md` §0 (geocerca disuasiva por sede, odómetro con 1 decimal, alerta de desvío al 30 %, permisos). Cargar la sede real (fábrica) y los vehículos. L4.E3 y L4.E4 ya están implementadas (el bucket se llama `afull-archivos` y lo crea la migración `0018`). Mantener bloqueo sobre producción y datos reales hasta el cierre de (a) y (b).

---

## 13. Bitácora histórica de commits (`main`)

| Fecha | Commit | Resumen | Verificación |
| :--- | :--- | :--- | :--- |
| 2026-12-29 | Loop 13 (ajuste) | Un reloj todavía abierto se puede cerrar con su hora real aunque tenga más de 31 días (tope 16 h por tramo). Lo ya cerrado y lo cargado a mano siguen con 31 días. Sin migración. | CA-13.7 1/1; API 290/290 sin `anon` |
| 2026-12-29 | Loop 14 (ajuste) | El Panel avisa un reloj de más de 12 h seguidas aunque la persona no haya marcado salida. Sin migración. | CA-14.8 1/1; API 289/289 sin `anon`, web 229/229, recorridos 28/28 |
| 2026-11-26 | Loop 22 (ajuste) | El montaje va en Logística (Montaje, Desmontaje, Instalación, Reparación), a pedido de José. Migración `0028`. | CA-22.8 1/1; API 290/291 (anon), web 228/228, recorridos 29/29 |
| 2026-11-24 | Loop 22 | Áreas de trabajo de aFull, procesos de su lista, "Medidas en cm" por proceso, horas por área en la OT y reporte OT × área. Migración `0027`. | API 5/5, web 3/3, recorrido 6/6; totales API 289/290 (anon), web 228/228 |
| 2026-11-18 | Loop 21 | Cobranzas: facturas emitidas con saldo, recibos de dinero como el de Prosegur (A4, importe en letras, retenciones, varias facturas), portal del cliente y saldo en la ficha. Migración `0026`. | API 6/6 + letras 16/16, web 3/3, recorrido 7/7; totales API 284/285 (anon), web 225/225 |
| 2026-11-17 | Loop 0 (cierre) | Respaldos en plan free: rol `afull_respaldo` (`0025`), cron diario de demo que restaura el archivo cifrado y prueba la API, respaldo de Storage, `RESTAURAR.md` al día. | Tests 4/4 + 4/4, ensayo local del workflow en verde; totales API 262/263 (anon), web 222/222 |
| 2026-11-17 | Loop 17 | Constancia de entrega: "Hecha" pide remisión firmada (desmarcable por OT) y quién recibió; sección Entrega en la OT; el portal muestra quién recibió. Migración `0024`. | API 6/6, web 4/4, recorrido 4/4; totales API 254/255 (anon), web 222/222 |
| 2026-11-17 | Loop 16 | Cuadrilla: el conductor marca por los de su salida; fuera de zona pide motivo (REMOTO); RR.HH. ve origen y motivo. Migración `0023`. | API 7/7, web 5/5, recorrido 5/5; totales API 248/249 (anon), web 218/218 |
| 2026-11-17 | Loop 15 | Mi trabajo → Terminadas: tareas terminadas con su tiempo (tanda y corrección incluidas) y "Esta semana trabajaste…". Sin migración. | API 4/4, web 5/5, recorrido 4/4; totales API 241/242 (anon), web 213/213 |
| 2026-11-17 | Loop 14 | Panel de Gerardo (`/panel`): sin tarea, trabajando, en pausa, no marcaron; asignar tarea activando la hoja; eventos en vivo de tarea, hoja y asistencia. Sin migración. | API 6/6, web 3/3, recorrido 5/5; totales API 237/238 (anon), web 208/208 |
| 2026-11-17 | Loop 20 | Menú Reportes: registros como el Excel de Juan con descarga `.xlsx`, horas para pagar (rrhh) y pre-factura con margen, IVA e impresión A4. Sin migración. | API 7/7, web 3/3, recorrido 6/6; totales API 231/232 (anon), web 205/205 |
| 2026-11-17 | Loop 13 | Corregir y cargar horas a mano desde Personas → Horas (cerrar con hora, corregir fin, cargar a mano); hora efectiva en `v_tramo`. Migración `0022`. | API 6/6, web 3/3, recorrido 5/5; totales API 224/225 (anon), web 202/202 |
| 2026-11-17 | Loop 19 | Nachi verifica su propio diseño (Edu lo ve enseguida) y sube versiones corregidas con motivo; la oficina puede observar lo autoverificado. Migración `0021`. | API 6/6, web 5/5, recorrido 6/6; totales API 215/216 (anon), web 198/198 |
| 2026-11-17 | Loop 18 | Edu carga en cm la medida total del material y las piezas de cada trabajo; desperdicio calculado y repartido por m². "Medidas (cm)" reemplaza a Merma y Compartido en la tarjeta. | API 7/7, web 3/3, recorrido 5/5; totales API 209/210 (anon), web 193/193 |
| 2026-11-10 | Loop 12 | Tanda compartida: un reloj para varias OTs; el tiempo de máquina se reparte por m² (`v_mano_obra`). Migración `0020`. | API 7/7, web 4/4, recorrido 6/6; totales API 202/203 (anon), web 190/190 |
| 2026-11-10 | Loop 11 | Hoja de ruta de Gerardo en cada OT: Borrador → Activa (o por WhatsApp) → Cerrada; tareas con día, cantidad y tiempo; "Mi trabajo" por día; "Hojas de ruta" de la camioneta pasa a "Salidas". Migración `0019`. | API 4/4, web 10/10, recorrido 7/7; totales API 195/196 (anon), web 186/186 |
| 2026-11-10 | L2.E5 | El reloj de la tarea suma lo acumulado al reanudar (antes volvía a cero en pantalla; las horas no se perdían). `segundos_acumulados` en `/api/mi-trabajo`. | API 3/3, web 3/3, recorrido 5/5 (con el código viejo falla en "volvió a cero"); totales API 191/192 (anon), web 176/176 |
| 2026-11-10 | L4.E5 | Agregar un proyecto entero a la hoja de ruta (`POST /api/hojas-ruta/:id/paradas-proyecto`); en `afull-demo`, `gerardo` pasa a admin (asigna tareas y arma hojas). | API 4/4, web 4/4, recorrido 4/4; totales API 188/189 (anon), web 173/173 |
| 2026-11-09 | `97effd4`…`0d52b5f` | Usuarios y "Mi clave"; menú plegable en el celular; tablero de Inicio (`/api/inicio`); rentabilidad coherente; ajustes de celular y portal. Vercel pasa a `afull-demo` con datos de demo. | Vitest API (inicio 1/1, costeo), web 155/155, lint y tipos en verde; recorrido en Vercel escritorio y celular |
| 2026-11-02 | `2352a53` | Seed idempotente del primer admin (`scripts/seed-admin.ts`, `seed.ts`, `seed.test.ts`) y bloqueo real `42501` en `anon.test.ts`. | 25/25 tests en `dev`, CI Run `#4` green |
| 2026-11-02 | `b9d0d58` | **Loop 1A — Entrega 1:** CRUD completo de clientes, sucursales, contactos (principal atómico) y marcas; `busqueda.test.ts` (CA-1.2 real) y `clientes.test.ts` (CA-1.1, CA-1.7 `42501`, CA-1.10 `app.routes`). | 29/29 tests en `dev`, CI Run `#5` green |
| 2026-11-02 | `cc6a1b4` | Registro de Entrega 1 y conteo de líneas en `TRASPASO.md`. | CI Run `#6` green |
| 2026-11-02 | `ed0621b` | **Loop 1A — Entrega 2 (Cierre Loop 1A):** Detalle de OT con `ot_evento` (CA-1.8), filtro `clienteId`, edición de OT con `409` y bloqueo `400` en estados finales (`esEstadoFinal`), CA-1.10 global sobre `app.routes` y CA-0.10 (20 requests HTTP simultáneas en `ot-api.test.ts`). | 34/34 tests en `dev`, CI Run `#7` green |
| 2026-11-02 | `f672ea4` | Mitigación de fondo del pooler 6543 (`sinPipelining` en `client.ts`), auditoría de consultas en `apps/api/src`, tests de 40 consultas mixtas y auditoría estática en `secuencia.test.ts`, y creación de `.github/workflows/tests-dev.yml`. | 36/36 tests en `dev`, CI Run `#8` green |
| 2026-11-02 | `b34a5a8` | Fijación de versión exacta `postgres@3.4.9` (sin `^`), entrypoint de Vercel (`api/index.js`, `apps/api/src/vercel.ts`, `vercel.json` en `gru1`) con precompilación de `@afull/shared` y `@afull/api`. | CI Run `#9` green |
| 2026-11-02 | `ba3e970` | Ajuste de build para Vercel (`public/index.html`, `outputDirectory: "public"` en `vercel.json` y `"engines": { "node": "22.x" }` en `package.json`). | CI Run `#10` green |
| 2026-11-02 | `a588fbb` | Fix de body stream en Vercel Node runtime (`api.bodyParser: false` en `api/index.js` y puente `req.body → req.rawBody` en `apps/api/src/vercel.ts`; resuelto, causa exacta sin aislar). | **CA-0.1 en caliente y CA-0.10 por HTTP verificados en `gru1`:** 9 muestras cálidas 147–163 ms (mediana 152 ms), 20 GET concurrentes 20/20 `200 OK` en 754 ms |
| 2026-11-02 | `56ddd08` | Registro de mediciones de Vercel `gru1` en `TRASPASO.md`. | CI Run `#12` green |
| 2026-11-02 | `703c0ec` | Refinamiento en `TRASPASO.md`: distinción entre login cálido y cold start pendiente, observación de serialización en las 20 concurrentes y checklist de cierre del Loop 0. | CI Run `#13` green |
| 2026-11-02 | `e896d54` | Medición de cold start de login (`1253 ms` sobre `703c0ec`), sincronización de `CLAUDE.md` y copia de `ARQUITECTURA_V3.md` en la raíz. | CI Run `#14` green |
| 2026-11-02 | `752d8f4` | ci(backup): agregar workflow backup-db.yml y guia RESTAURAR.md (CA-0.9). | CI Run `#41474185921` green |
| 2026-11-02 | `cbd4a7c` | fix(backup): anteponer /usr/lib/postgresql/17/bin en GITHUB_PATH para usar pg_dump 17. | CI Run `#41477871806` green, Backup Run #2 green |
| 2026-11-02 | `cfb5767` | feat(security): migracion 0005 default privileges funciones, test loop0 y D5-1 en backup. | 38/38 tests en dev, CI Run `#41482469212` green |
| 2026-11-02 | `82f4921` | fix(backup): corregir sintaxis bash en roles dinamicos y chequeo D5-1, cerrar CA-0.1 con decision de cold start. | CI Run `#41484116136` green |
| 2026-11-02 | `e24dc12` | fix(backup): filtrar comando multi-sentencia para extraer valor booleano en chequeo D5-1. | CI Run `#41485136748` green, Backup Run #5 (`#41485209561`) green |
| 2026-11-02 | `0ae475b` | fix(security): agregar tests CSRF, prefijo zz_test_u_ con auto-desactivacion y script de limpieza. | CI Run `#41504830491` green |
| 2026-11-02 | `c9ee07b` | feat(web): implementar Entrega E2 (TablaAdmin generica, clientes, modales, CA-1.11, CA-1.13 y test de contrato). | CI Run `#41508351425` green |
| 2026-11-02 | `b32f63a` | fix(web): PATCH en clientes, mensajes de error y aviso de 409 (auditoria E2). | CI Run `#41510053245` green |
| 2026-11-02 | `2570c07` | feat(api): incluir nombres de cliente y sucursal en OTs y habilitar busqueda por cliente (E3.1). | CI Run `#41511309493` green |
| 2026-11-02 | `2ea59d8` | feat(web): implementar detalle de cliente con sucursales, contactos y marcas (E3.2). | CI Run `#41512140776` green |
| 2026-11-02 | `078ca00` | feat(web): implementar OTs lista, detalle, modales de transicion y edicion (E3.3). | CI Run `#41513931532` green |
| 2026-11-02 | `2546057` | test(smoke): agregar script de prueba de humo automatizada de 9 puntos en Vercel (E3). | — |
| 2026-11-02 | `5de4ec4` | fix(smoke): tipado local y limite de lineas en script de prueba de humo. | CI Run `#41515506474` green |
| 2026-11-02 | `99151ff` | fix(web): sesión completa tras login y campos opcionales vacíos (auditoría E3). | CI Run `#41519975658` green |
| 2026-11-02 | `fd38c0b` | test(ui): recorrido Playwright de 15 pasos en Vercel y remoción de Toaster duplicado. | 15/15 pasos Playwright UI en Vercel green |
| 2026-11-02 | `ec3a77a` | feat(api): implementar migracion 0006, maquinas y API de personas y tarifas (L2.E1). | 47/47 tests backend en dev, Backup Run #6 green |
| 2026-11-02 | `f52a42f` | fix(api): auditoría en transacción y 409 al vincular usuario ya asignado (auditoría L2.E1). | 50/50 tests backend en dev, 45/45 web, CI Run `#41` green |
| 2026-11-02 | `beb5cdf` | docs: registrar evidencia de backup run 6 y ci run 41 en mesa de trabajo. | CI Run `#42` green |
| 2026-11-02 | `e1fc4ad` | **Loop 2 — Entrega L2.E2:** Tareas en OT, cronómetro atómico con auto-pausa (`CAMBIO_TAREA`), vista `/api/mi-trabajo`, y tests CA-0.3, CA-2.1, CA-2.2, CA-2.3, CA-2.5. | 56/56 tests backend en dev, 45/45 web, CI Run `#43` green |
| 2026-11-02 | `afa9510` | docs: reportar entrega L2.E2 y actualizar bitacora de traspaso. | CI Run `#44` green |
| 2026-11-02 | `d38e9b7` | **Loop 2 — Entrega L2.E3:** Módulo live (servidor y cliente), broadcast REST y endpoint `/api/live/estado` (CA-2.6). | 59/59 tests backend en dev, 47/47 web, CI Run `#45` green |
| 2026-11-02 | `0d5ed28` | docs: reportar entrega L2.E3 y actualizar bitacora de traspaso. | CI Run `#46` green |
| 2026-11-02 | `3ffd125` | fix(api,web): live sin claves fijas, día de Asunción, idempotencia de pausar/finalizar y bloqueo de reasignación en curso (auditoría L2.E2/E3). | 61/61 tests backend en dev, 47/47 web, CI Run `#47` green |
| 2026-11-02 | `cf2cf95` | docs: registrar resolucion de auditoria L2.E2/E3 en mesa y bitacora. | CI Run `#47` green |
| 2026-11-02 | `bcbdc07` | **Loop 2 — Entrega L2.E4:** Frontend completo de Loop 2 (Mi trabajo, tareas en OT, En vivo, Personas), reloj simulado (CA-2.7), usuarios vinculables y recorrido Playwright CA-2.9 (9/9 pasos OK en Vercel). | 64/64 tests backend en dev, 76/76 web, CI Run `#48` (`#41555637358`) green, Playwright Vercel 9/9 OK |
| 2026-11-02 | `546d9c3` | docs: reportar entrega L2.E4 y actualizar bitacora de traspaso. | CI Run `#41556206008` green |
| 2026-11-02 | `8fccd02` | fix(loop2): cronómetro no queda abierto en OT final ni persona inactiva; guarda de rutas por capacidad (auditoría Claude Code). | 65/65 tests backend en dev, 76/76 web, CI Run `#49` (`#41565305619`) green, Playwright Vercel 9/9 OK |
| 2026-11-02 | `e595e9e` | docs: incorporar diseno de Loop 3 Comercial y mapa de requisitos renumerado. | CI Run `#50` green |
| 2026-11-03 | `780fe04` | **Loop 3 Comercial — Entrega L3.E1:** Migración 0007 (proyecto, presupuesto, ítems con sucursal opcional y eventos), máquina de estados, fórmulas puras (reparto multi-sucursal con absorción de resto) y suites CA-3.1, 3.2, 3.3, 3.8, 3.9. | 87/87 tests backend en dev, 76/76 web, CI Run `#41575493940` green |
| 2026-11-03 | `6d75aa5` | **Loops 3 y 4 (parte 1):** Circuito comercial completo (presupuestos, proyectos, pantallas, impresión, CA-3.1..CA-3.10) y base/API de campo y flota (sedes, vehículos, hojas de ruta, viajes, asistencia inmutable, CA-4.1..CA-4.6). | 117 tests backend en CI, 84 tests web, CI Run `#41636411667` green, Playwright CA-3.10 9/9 OK en Vercel |
| 2026-11-03 | `befe856` | **Ajuste roles reales (Claude Code):** Migración 0010 (tipo de tarea DISENO), capacidad `diseno` en Mi trabajo, live y personas asignables. | 118 tests backend en CI, 84 tests web, CI Run `#41639067401` green |
| 2026-11-03 | `ef7ad00` | **Loop 7 y ajuste comercial:** Migración 0011, IVA 10 % aparte, selector de markup en borrador, y cola de diseños (Drive, verificación Juan/Sofi, lista para producir de Edu). | 123 tests backend en CI, 86 tests web, CI Run `#41643172308` green, Playwright Loop 7 (5/5) y Loop 3 (9/9) OK en Vercel |
| 2026-11-03 | `b84d640` | **Loop 4 — Entrega L4.E4 (pantallas de campo):** Pantallas En la calle (`/calle`), hojas de ruta (`/hojas-ruta`), flota y sedes (`/flota`), y suite de campo Playwright. | Web 99/99 tests |
| 2026-11-03 | `cbcdd4e` | **Margen sobre venta, procesos y cronómetro Comercial:** Migración 0012, margen sobre venta (30 % default, costo ÷ (1 - margen)), precio final redondeado, catálogo de 26 procesos administrables (`/procesos`), y cronómetro en Mi trabajo para Comercial. | 125 tests backend en CI, 99 tests web, CI Run `#41654974092` green, Playwright Loop 3 (9/9), Loop 4 (7/7) y Loop 7 (5/5) OK en Vercel |
| 2026-11-03 | `2613f63` | **Loop 5 (parte 1 — insumos y consumos sin stock):** Migración 0013, catálogo de insumos, historial de precios inmutable, consumos por OT con costo congelado, fórmulas de merma y plancha compartida, e importador de Excel. | 134 tests backend en CI, 99 tests web, CI Run `#41682727337` green |
| 2026-11-03 | `074988d` | **Loop 5 (parte 2 — pantallas de material):** Pantalla `/insumos`, modales de carga de material, merma de rollo, plancha compartida, y sección en detalle de OT. | Web 110/110 tests, Playwright Loop 5 (7/7) OK en Vercel |
| 2026-11-03 | `4683c1c` | **Loop 5 (parte 3 — precios protegidos y catálogo real):** Precios visibles únicamente para admin y comercial (servidor bloquea montos a taller/montaje/diseño); importación autorizada de 255 insumos reales en `afull-dev`. | 138 tests backend en CI, 110 tests web, CI Run `#41692783914` green, Playwright Loop 5 (7/7) OK en Vercel |
| 2026-11-03 | `650a0fe` | **Loop 6 (costeo real por OT, consolidado de proyecto y rentabilidad):** Migración 0014 (ot_costeo con trigger inmutable), costeo a la fecha por OT (mano de obra con tarifa histórica + material congelado + km repartidos equitativamente), snapshot congelado al cerrar OT, vista `/rentabilidad` protegida para admin y comercial, y sección de costo real en detalle de OT y proyecto. | 142 tests backend en CI (144 en dev), 115 tests web, CI Run `#41697246949` green, Playwright Loop 6 (5/5) OK en Vercel |
| 2026-11-03 | `a9780e1` | **Loop 8 (RR.HH. — permisos y asistencia):** Migración 0015 (`solicitud_permiso` y eventos inmutables), flujo de permisos de 11 tipos con firmas (solicitante, jefe autorizador y RR.HH. con descuento sí/no), aviso de plazo 24h, pantalla `/asistencia` con filtro de marcaciones fuera de sede. | 146 tests backend en CI (148 en dev), 122 tests web, CI Run `#41707638174` green, Playwright Loop 8 (6/6) OK en Vercel |
| 2026-11-03 | `ae180f8` | **Loop 9 (portal del cliente y pedidos):** Migración 0016 (`portal_acceso` y `pedido`), acceso público por token seguro sin contraseña con vigencia 180 días, visualización de trabajos sin montos, formulario de pedidos para locales del cliente, bandeja de pedidos en Comercial con conversión a OT o presupuesto en borrador, y revocación inmediata de accesos. | 150 tests backend en CI (152 en dev), 135 tests web, CI Run `#41719591518` green, Playwright Loop 9 (7/7) OK en Vercel |
| 2026-11-03 | `15656f4` | **Loop 4 (L4.E4 — sin señal en la calle y service worker):** Migración 0017 (`sin_senal` y `servidor_recibido_en` con validación de reloj $\pm 72$ h), cola offline en localStorage con auto-sincronización idempotente en orden al recuperar conexión, `sw.js` para recarga sin conexión en `apps/web/public/`. | 152 tests backend en CI (154 en dev), 141 tests web, CI Run `#41725271653` green, Playwright sin señal (4/4) y recarga SW OK en Vercel |
| 2026-11-09 | `6ad91b3` | **Loop 4 (L4.E3 — fotos y archivos):** Migración 0018 (`archivo` + bucket privado `afull-archivos`), subida directa a Storage con URL firmada y confirmación con tamaño/tipo reales, cola de fotos en el celular, odómetro obligatorio, montaje, muestras, comprobantes y fotos del portal. | 164 backend local, 155 web, CI `42626244889` green, Vercel deploy OK, subida real contra Supabase OK, recorrido local fotos 8/8 |
