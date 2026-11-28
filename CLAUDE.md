# CLAUDE.md — Santavila

Tienda Shopify de mobiliario de exterior. Se aplican las reglas de la agencia (workspace `CLAUDE.md`):
reutilizar antes de crear, producción es sagrada, secretos nunca a la vista, no inventar.

## La tienda

- **Admin:** `mueblesexterior.myshopify.com` · **Público:** `santavila.com` · plan Basic · EUR · precios con IVA incluido.
- **Proveedores (dropshipping):** Hevea y Balliu. El campo `vendor` guarda el proveedor real; no se expone al cliente.
- **Repo:** `github.com/manusantana/santavila` (rama `main`). Git es la fuente de verdad, también del tema (`theme/`).

## Por dónde empezar una sesión

1. `git fetch` + estado frente a `origin/main`.
2. Leer, en este orden: `docs/santavila/ESTADO_PROYECTO.md` → el `ESTADO_Y_TRASPASO_*.md` más reciente → cabecera de `docs/santavila/JOURNAL.md`.
3. ClickUp: espacio UBICUO → carpeta «Santavila - Outdoor Luxury» → lista «Santavila - Muebles Exterior Premium» (`901523608823`). Solo lectura salvo OK de Sergio.
4. Contrastar las cifras de los documentos con la Admin API antes de darlas por buenas: los documentos se quedan atrás.

## Reparto

- **Sergio:** imagen de producto (galerías, alts), decisiones de negocio y de publicación.
- **Manu:** GEO/SEO, títulos y descripciones, home y configuración en el editor del tema en vivo.
- No tocar títulos ni descripciones desde el frente de imagen, ni al revés.

## Acceso

- **Admin API:** token `shpat_…` en `.envlocal` (`SHOPIFY_ACCESS_TOKEN`), app «Santavila Admin», GraphQL `2026-01`.
  Permisos: productos, ficheros, inventario, pedidos, publicaciones, envíos, contenido, temas, traducciones.
  **No tiene** `read_markets` ni acceso a `fulfillmentOrders`.
- Algunos scripts antiguos leen `.env` o `.env.local`; en esta máquina solo existe `.envlocal`.
- **Google (GSC, GA4, Merchant):** requiere `token.json`, `client_secret*.json` y `.venv/`. Merchant correcto: `5781655181`.
- **Tema:** PRODUCCIÓN `189222715716` · STAGING `189491151172`. El resto de temas de la tienda son restos; no usarlos.

## Reglas que no se saltan

- **Tema:** todo va primero a STAGING con `scripts/push_theme_assets.py --theme staging`. A producción solo con OK
  explícito de Sergio (`--prod-confirm`). Subir solo los ficheros tocados; nunca arrastrar los `.json` del editor
  (`templates/index.json`, `config/settings_data.json`…), que son trabajo en vivo de Manu.
  Detalle: `docs/santavila/WORKFLOW_STAGING_PRODUCCION.md`.
- **Catálogo:** solo se vende lo que está en `Santavila.xlsx`, hoja `20260508 -Todos ` (columna F = PVP con IVA).
  Publicar exige coste. Cambios masivos: backup en `backups/`, dry-run, y después `--apply`.
- **Publicador de galerías:** `scripts/publicar_galeria_producto.py` está desarmado (`ACTIVA = {}`). Un `--apply` sin
  `--anadir` borra los media previos. Crear siempre un dict nuevo; pasar `scripts/auditar_reglas_galeria.py --reglas`.
- **Imagen con IA:** manda `.claude/skills/santavila-imagen-producto/`; no se genera un producto del que no hay foto real.
  El gasto de créditos de una tanda se confirma antes.
- **Fotos Balliu pequeñas:** son las fotos de acabado por variante y se conservan a propósito (decisión del 22-08-2026).
- **Naming:** `<Tipología> <material> · <medida> cm · <Modelo>`; SKU `SV-<MODELO>-<atributos>`.

## Dónde está cada cosa

| Tema | Documento |
|---|---|
| Estado en una página | `docs/santavila/ESTADO_PROYECTO.md` |
| Traspasos y bitácora | `docs/santavila/ESTADO_Y_TRASPASO_*.md`, `docs/santavila/JOURNAL.md` |
| Qué se pierde al cambiar de tema | `Agents-IA/NOTAS-IMPORTANTES.md` |
| Estrategia, plan y prompts | `Agents-IA/` (`INDEX.md`, `PROYECTO.md`, `plan_santavila.md`) |
| Pendientes con proveedores | `docs/santavila/PENDIENTES_PROVEEDOR.md` |
| GEO / SEO | `docs/santavila/GEO-*.md`, `GEO-AUDIT-REPORT.md`, `SEO-BASELINE.md` |
| RRSS | `docs/santavila/GEO-SOCIAL-CONTENT-PACK.md`, `content/social/` |
