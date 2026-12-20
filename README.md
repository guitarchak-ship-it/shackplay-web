# ShackPlay Web (`shackplay.cl`)

Sitio estático oficial de **ShackPlay** para alojar:
- Catálogo de aplicaciones Android (`/`)
- Páginas individuales de cada app (`/apps/<nombre-app>/`)
- Políticas de privacidad obligatorias para Google Play Console (`/politica-privacidad/<nombre-app>/`)
- Archivo `/app-ads.txt` obligatorio para verificación de Google AdMob

## ¿GitHub Pages o Vercel?
- **No es obligatorio usar Vercel** (al ser HTML/CSS estático puro funciona gratis en GitHub Pages).
- **Pero como ya tienes Vercel Pro**, desplegar este repositorio en Vercel te da SSL instantáneo, CDN global, vistas previas por commit, estadísticas integradas y configuración más cómoda con `nic.cl`.

## Cómo conectar tu dominio `shackplay.cl` (nic.cl)

### Opción A — Recomendada: Vercel (conectado a tu repo de GitHub)
1. Sube esta carpeta `shackplay-web` a un repositorio en GitHub (ej. `shackplay-web`).
2. En Vercel, importa el repositorio (`Framework Preset: Other`, sin build command, Output Directory: `.`).
3. En **Project Settings → Domains**, agrega `shackplay.cl` y `www.shackplay.cl`.
4. En **nic.cl** (panel de tu dominio `shackplay.cl`):
   - **Opción más simple (Nameservers de Vercel):** configura los DNS en `nic.cl` apuntando a:
     - `ns1.vercel-dns.com`
     - `ns2.vercel-dns.com`
   - *(O si mantienes un proveedor DNS externo: registro `A` `@` → `76.76.21.21` y `CNAME` `www` → `cname.vercel-dns.com`)*

### Opción B — Solo GitHub Pages (sin Vercel)
1. Sube el repo a GitHub y activa **Settings → Pages → Deploy from branch (`main` / `/root`)**.
2. El archivo `CNAME` ya viene configurado con `shackplay.cl`.
3. En tu gestor DNS (ej. Cloudflare gratuito conectado a nic.cl, ya que nic.cl solo gestiona Nameservers, no registros A/CNAME directamente):
   - Registros `A` para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Registro `CNAME` para `www`: `<tu-usuario>.github.io`
