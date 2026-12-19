# CouponHunter

Página pública de cupones (sin códigos cargados todavía).

## Publicar en GitHub Pages

1. En github.com (cuenta JojaiseJose): **New repository** → nombre `couponhunter` → Public → **Create repository** (sin README, sin .gitignore).
2. En el repo vacío: **uploading an existing file** → subir `index.html` (y `.nojekyll`) de esta carpeta → **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → **Save**.
4. En 1-2 minutos queda en: https://jojaisejose.github.io/couponhunter/
5. AdSense: en AdSense → Sitios → Añadir sitio → `jojaisejose.github.io` y seguir la verificación; pegar el código ca-pub en `index.html` donde está el comentario de AdSense.

Alternativa por terminal (con sesión de GitHub iniciada): `gh repo create couponhunter --public --source=. --push` y luego activar Pages en Settings.
