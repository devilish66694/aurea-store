# AUREA — generador de tienda en Python

Clon funcional de una tienda online de estética editorial premium (en el espíritu
de temas como *Prestige*), construido **íntegramente con Python** que genera un
sitio estático **HTML / CSS / JS**. Incluye **base de datos SQLite** y un
**checkout simulado** completo.

> Implementación original: el código, los estilos, los textos y las imágenes
> (generadas con Pillow) son propios. No reutiliza recursos ni código de ningún
> tema comercial; solo reproduce las *convenciones de diseño* del género.

La carpeta `output/` y la base de datos `store.db` **no se versionan**: se generan
con `python build.py`. En GitHub, el sitio se construye y publica solo mediante
GitHub Actions (ver "Publicar en GitHub Pages").

## Qué incluye

- **Generador estático** (`build.py`) que lee el catálogo de SQLite y renderiza
  el sitio con Jinja2.
- **Base de datos** (`store.db`) con colecciones, productos, variantes, imágenes
  y tabla de pedidos.
- **16 productos** en **4 colecciones**, con datos de ejemplo.
- **Páginas**: inicio, índice de colecciones, página de colección (con orden),
  página de producto (galería, variantes, acordeón, relacionados), checkout,
  confirmación y "La maison".
- **Carrito** persistente (localStorage) con *drawer* lateral animado, contador,
  control de cantidades y cálculo de envío.
- **Checkout simulado**: validación de formulario, resumen, número de pedido y
  pantalla de confirmación. No se envía ningún dato a ningún servidor.
- **Imágenes placeholder** generadas con Pillow (degradados duotono + glifos),
  por lo que la tienda funciona **100 % offline**.
- Diseño **responsive**, accesible (focus visible, `prefers-reduced-motion`).

## Requisitos

- Python 3.9+
- `pip install -r requirements.txt`  (Jinja2 y Pillow)

## Uso

```bash
# 1. Instalar dependencias
pip install -r requirements.txt

# 2. Generar la tienda en ./output
python build.py

# 3. Previsualizar (sirve desde la raíz de output)
python -m http.server -d output 8000
# Abre http://localhost:8000
```

Para regenerar todo desde cero (incluida la base de datos y las imágenes),
simplemente vuelve a ejecutar `python build.py`.

## Publicar en GitHub

El proyecto ya está inicializado como repositorio Git con un commit inicial.
Solo falta crear el repositorio remoto y subirlo.

Con GitHub CLI (`gh`):

```bash
gh repo create aurea-store --public --source=. --remote=origin --push
```

O de forma manual (crea antes el repo vacío en github.com):

```bash
git remote add origin https://github.com/TU_USUARIO/aurea-store.git
git branch -M main
git push -u origin main
```

## Publicar en GitHub Pages

El workflow `.github/workflows/deploy.yml` construye el sitio y lo publica
automáticamente en cada `push` a `main`. Para activarlo:

1. En el repositorio: **Settings → Pages → Build and deployment → Source:
   GitHub Actions**.
2. Haz `push` a `main` (o lanza el workflow desde la pestaña **Actions**).
3. La URL queda en `https://TU_USUARIO.github.io/aurea-store/`.

El sitio usa rutas relativas, así que funciona correctamente bajo el subdirectorio
del repositorio en Pages.

## Estructura

```
aurea-store/
├── build.py                 # generador estático (punto de entrada)
├── requirements.txt
├── LICENSE                  # MIT
├── .gitignore               # ignora output/ y store.db (generados)
├── .github/workflows/
│   └── deploy.yml           # CI: build + deploy a GitHub Pages
├── app/
│   ├── database.py          # esquema y consultas
│   ├── seed.py              # datos de ejemplo + poblado
│   └── images.py            # imágenes placeholder con Pillow
├── templates/               # plantillas Jinja2
│   ├── base.html
│   ├── index.html  collection.html  collections.html
│   ├── product.html  checkout.html  confirmation.html  about.html
│   └── partials/  (header, footer, drawer, card)
├── static/
│   ├── css/style.css
│   └── js/  (cart.js, checkout.js, site.js)
└── output/                  # sitio generado (no versionado)
```

## Cómo adaptarlo

- **Catálogo**: edita las listas `COLLECTIONS`, `PRODUCTS` y `VARIANT_SETS` en
  `app/seed.py` y reconstruye.
- **Marca y textos**: las plantillas de `templates/` y los parciales contienen
  todos los textos y el nombre de la tienda.
- **Diseño**: los *tokens* (color, tipografías, medidas) están al inicio de
  `static/css/style.css`, en `:root`.
- **Imágenes reales**: sustituye los `.jpg` de `output/assets/` por fotos reales
  manteniendo los nombres, o cambia `app/images.py` por tu propia fuente.
- **Backend real**: la tabla `orders` de `database.py` ya modela los pedidos;
  conecta el formulario del checkout a un servidor (Flask/FastAPI) para
  persistirlos en lugar de simularlos en el navegador.

## Notas

Es una demo educativa: los pagos no son reales y ningún dato sale del navegador.
