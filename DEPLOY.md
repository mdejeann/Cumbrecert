# Publicar Cumbrecert 24/7 en cumbrecert.com.ar

Arquitectura (todo en planes gratuitos, salvo el dominio):

| Pieza | Servicio | Costo |
|---|---|---|
| Servidor Node/Express + cliente Vite | [Render](https://render.com) — Web Service free | $0 |
| Base de datos SQLite remota | [Turso](https://turso.tech) — plan Free (5 GB, sin tarjeta) | $0 |
| DNS del dominio | [Cloudflare](https://dash.cloudflare.com/sign-up) — plan Free | $0 |
| Mantener el servicio despierto | [cron-job.org](https://cron-job.org) — ping cada 10 min a `/healthz` | $0 |
| Dominio `cumbrecert.com.ar` | [NIC Argentina](https://nic.ar) | arancel anual (ver nic.ar) |

Por qué así:
- Render free apaga el servicio tras 15 min sin tráfico. Un ping externo cada 10 min a `/healthz` lo mantiene encendido. Un mes tiene ~744 h y Render da 750 h gratis por workspace, así que alcanza para **un solo** servicio 24/7 (no crear otro servicio free en el mismo workspace).
- El disco de Render free se borra en cada reinicio/deploy, por eso la base va en Turso.

## 1. Base de datos (Turso)

1. Crear cuenta: https://app.turso.tech (con GitHub, sin tarjeta).
2. Crear una base `cumbrecert` en la región **AWS us-east-1 (Virginia)**.
3. Copiar la URL (`libsql://cumbrecert-<usuario>.turso.io`) y crear un token (“Create token”, sin vencimiento, lectura/escritura).
4. No hace falta correr migraciones: el servidor aplica `drizzle/sqlite` y carga `server/_data/seed.json` la primera vez que arranca con la base vacía.

## 2. Servidor (Render)

1. Crear cuenta: https://dashboard.render.com/register (con GitHub, sin tarjeta).
2. **New → Blueprint** → elegir el repo `mdejeann/cumbrecert`. Render lee `render.yaml`.
3. Completar las variables que pide:
   - `DATABASE_URL` = URL de Turso
   - `DATABASE_AUTH_TOKEN` = token de Turso
   - `ADMIN_EMAILS` = tu email (te da rol admin al registrarte/ingresar)
4. Deploy. Verificar `https://cumbrecert.onrender.com/healthz` → `{"ok":true}`.

## 3. Dominio (NIC Argentina) — único paso pago

1. Requisitos: CUIT/CUIL y Clave Fiscal ARCA nivel 2 o superior.
2. Ingresar a https://nic.ar → “Ingresar” (con Clave Fiscal) → buscar `cumbrecert.com.ar` → registrar y pagar el arancel (tarjeta = alta en minutos; Rapipago/Pago Mis Cuentas = hasta 72 h hábiles). Aranceles vigentes: https://nic.ar/es/dominios/aranceles

## 4. DNS (Cloudflare)

1. Crear cuenta en Cloudflare → “Add a domain” → `cumbrecert.com.ar` → plan Free.
2. Cloudflare muestra 2 nameservers (`xxx.ns.cloudflare.com`).
3. En nic.ar → Mis dominios → `cumbrecert.com.ar` → **Delegar** → cargar esos 2 nameservers → Guardar → **Ejecutar cambios**. Tarda de 1 a 48 h.
4. En Render → servicio `cumbrecert` → Settings → **Custom Domains** → agregar `cumbrecert.com.ar` y `www.cumbrecert.com.ar`.
5. En Cloudflare → DNS → Records, con **Proxy status: DNS only** (nube gris):
   - `CNAME` `@` → `cumbrecert.onrender.com`
   - `CNAME` `www` → `cumbrecert.onrender.com`
6. Volver a Render y tocar **Verify**. Render emite el certificado HTTPS solo.

## 5. Mantenerlo encendido (cron-job.org)

1. Crear cuenta: https://console.cron-job.org/signup
2. **Create cronjob** → URL `https://cumbrecert.com.ar/healthz` → cada **10 minutos** → Guardar.
3. Activar la notificación por email si falla: sirve además como monitor de caídas.

## Limitaciones conocidas

- **PDFs subidos desde el admin**: sin `BUILT_IN_FORGE_API_URL` se guardan en `data/uploads` del disco local, que en Render free se borra en cada deploy/reinicio. Hasta mover el almacenamiento a un bucket (p. ej. Cloudflare R2), conviene servir los PDFs desde `client/public`.
- **Datos actuales del sitio en Manus** (usuarios, progreso, leads) no se migran automáticamente; la base nueva arranca con el contenido de `seed.json`.
- Render indica que el plan free no está pensado para producción. Si se necesita más garantía, el plan Starter de Render (pago) elimina el apagado y el ping deja de ser necesario.
