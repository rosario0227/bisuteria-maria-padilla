# Bisutería María Padilla: cómo poner en marcha tu catálogo

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página completa |
| `logo-circulo.png` | Logo circular recortado, con fondo transparente |
| `diamante.png` | Diamante rubí recortado, con fondo transparente |
| `favicon.png` / `apple-touch-icon.png` | El ícono de la pestaña y el del celular |
| `og-imagen.jpg` | La imagen que se ve al compartir el link por WhatsApp |
| `planilla-ejemplo/` | Las 3 pestañas de ejemplo (productos, categorias, config) |

Todos estos archivos tienen que quedar **juntos en la misma carpeta**.

Si abrís `index.html` con doble clic ya vas a ver la página funcionando con productos de ejemplo. Arriba aparece un aviso negro de "Modo demostración", que se va solo cuando conectás tu planilla.

---

## Paso 1: Crear la planilla en Google Sheets

1. Entrá a [sheets.new](https://sheets.new) para crear una planilla nueva y ponele de nombre "Catálogo María Padilla".
2. Andá a **Archivo → Importar → Subir** y elegí `planilla-ejemplo/productos.csv`.
   - En "Ubicación de importación" elegí **Insertar hojas nuevas** y tocá **Importar datos**.
3. Repetí lo mismo con `categorias.csv` y con `config.csv`.
4. Revisá que las pestañas de abajo se llamen exactamente **productos**, **categorias** y **config**. Para renombrar una, hacé doble clic en el nombre. Podés borrar la pestaña vacía "Hoja 1".
5. En la pestaña **config**, completá:
   - `whatsapp`: tu número con código de país, sin + ni espacios. Ej: `5491112345678`
   - `instagram`: tu usuario. Ej: `@bisuteriamariapadilla`
   - `frase_portada`, `banner_texto`, `texto_envios`: los textos que quieras. `texto_envios` se muestra completo en el pie de página y debajo del botón de WhatsApp de cada producto.
   - `mensajes_barra`: los mensajes que van rotando en la barra de arriba (uno cada 4 segundos), separados por `|`. Ej: `📍 Somos de Colonia Caroya | 🚚 Envíos a Jesús María y alrededores | 💬 Consultas por WhatsApp`. Si la dejás vacía, se usan esos tres. Conviene que cada mensaje sea corto (unas 35 letras) para que entre en el celular.

### Cómo se completa la pestaña "productos"

| Columna | Qué poner |
|---|---|
| id | Un número único por producto (1, 2, 3…). Es el que aparece en el link del producto: `#producto/12`. **No lo cambies una vez publicado.** |
| nombre | Nombre del producto |
| precio | `12500` o `12.500`, como prefieras |
| categoria | Aros, Collares, Pulseras, Anillos… (tiene que coincidir con la pestaña categorias) |
| material | Texto corto para la etiqueta. Ej: `Baño de oro` |
| material_detalle | Detalle que aparece en la ficha. Ej: `Baño de oro 18k sobre bronce` |
| caracteristicas | Separadas con barra vertical: `Largo: 45 cm \| Baño de oro \| No se oscurece` |
| imagen1 a imagen4 | Links de las fotos (de 1 a 4; las vacías no se muestran) |
| nuevo | Ya no se usa: podés borrarla o dejarla, la página la ignora. **Novedades** muestra solo los últimos 8 productos que cargaste (las filas de más abajo), el más reciente primero |
| disponible | `si` o `no`. Con "no" aparece atenuado, con "Sin stock" y sin botón de pedido |
| orden | Número opcional para ordenar. Los que no tienen número van al final |

En la pestaña **categorias**, si una categoría no tiene foto aparece un círculo champagne con la inicial en rojo. "Novedades" y "Todo" son especiales: Novedades muestra los últimos 8 productos cargados (para cambiar ese número, en `index.html` buscá `CANTIDAD_NOVEDADES`) y Todo muestra todos.

---

## Paso 2: Publicar cada pestaña como CSV

1. En la planilla, andá a **Archivo → Compartir → Publicar en la web**.
2. En el primer desplegable elegí la pestaña **productos**. En el segundo elegí **Valores separados por comas (.csv)**.
3. Tocá **Publicar** y aceptá.
4. **Copiá el link** que aparece (empieza con `https://docs.google.com/spreadsheets/d/e/...`).
5. Repetí los pasos 2 a 4 para **categorias** y para **config**. Te quedan 3 links.
6. Abrí `index.html` con el Bloc de notas (clic derecho → Abrir con → Bloc de notas). Buscá `const CONFIG` (con Ctrl+F) y pegá cada link entre las comillas:

```js
URL_PRODUCTOS:  'https://docs.google.com/spreadsheets/d/e/....../pub?gid=0&single=true&output=csv',
URL_CATEGORIAS: 'https://docs.google.com/spreadsheets/d/e/....../pub?gid=123&single=true&output=csv',
URL_CONFIG:     'https://docs.google.com/spreadsheets/d/e/....../pub?gid=456&single=true&output=csv',
```

7. Guardá el archivo.

> **Sobre los cambios:** desde ahora, todo lo que cambies en la planilla aparece en la página sin tocar el código. Google puede tardar **hasta 5 minutos** en actualizar la versión publicada, así que si no ves un cambio, esperá un ratito y recargá.

---

## Paso 3: Subir las fotos a Google Drive

1. Entrá a [drive.google.com](https://drive.google.com) y creá una carpeta "Fotos catálogo".
2. Subí las fotos. Conviene que sean **cuadradas** (por ejemplo 1000×1000), porque la página las recorta en cuadrado.
3. Hacé clic derecho en la **carpeta** → **Compartir** → en "Acceso general" elegí **Cualquier persona con el enlace** (como Lector) → **Listo**.
   Así todas las fotos que subas a esa carpeta quedan visibles.
4. Para cada foto: clic derecho → **Compartir → Copiar vínculo**.
5. Pegá ese link en la columna `imagen1` (o 2, 3, 4) del producto. **No hace falta modificarlo**: la página convierte sola los links de Drive.

También funcionan los links directos que terminan en `.jpg`, `.png` o `.webp`. Si una foto no carga (por ejemplo porque no está compartida), en su lugar aparece un diamante gris en vez del ícono de imagen rota.

---

## Paso 4: Publicar la página gratis

### Opción A: Netlify (la más fácil, arrastrar y soltar)

1. Entrá a [app.netlify.com/drop](https://app.netlify.com/drop) y creá una cuenta gratis.
2. **Arrastrá la carpeta completa** `bisuteria-maria-padilla` a la página.
3. En unos segundos te da un link del tipo `https://nombre-raro.netlify.app`.
4. Para cambiar el nombre, andá a **Site configuration → Change site name** y poné, por ejemplo, `bisuteria-mariapadilla`.
5. Si más adelante cambiás el `index.html`, entrá a tu sitio → **Deploys** y arrastrá la carpeta de nuevo.

### Opción B: GitHub Pages

1. Creá una cuenta en [github.com](https://github.com) y tocá **New repository**. Ponele un nombre (ej. `catalogo`), marcalo **Public** y tocá **Create**.
2. Tocá **uploading an existing file**, arrastrá **todos los archivos** de la carpeta y tocá **Commit changes**.
3. Andá a **Settings → Pages**. En "Branch" elegí **main** y **/(root)**, y tocá **Save**.
4. En 1 o 2 minutos tu página va a estar en `https://TU-USUARIO.github.io/catalogo/`.

### Último detalle: la vista previa al compartir por WhatsApp

Cuando ya tengas tu link, abrí `index.html` y buscá `og:image`. Cambiá `og-imagen.jpg` por la dirección completa:

```html
<meta property="og:image" content="https://bisuteria-mariapadilla.netlify.app/og-imagen.jpg">
```

Después volvé a subir la carpeta. WhatsApp necesita la dirección completa para mostrar el logo en la vista previa. (WhatsApp guarda la vista previa un tiempo; si no se actualiza enseguida, es normal.)

---

## Cambios rápidos en el código (opcional)

- **Colores:** al principio del `<style>` están las variables (`--rubi`, `--negro`, `--dorado`, `--champagne`…).
- **Textos por defecto, WhatsApp e Instagram:** en `const CONFIG`. Lo que pongas en la pestaña **config** de la planilla tiene prioridad.
- **Saludo del mensaje de WhatsApp:** `SALUDO: '¡Hola María Padilla!'`.

## Si algo no funciona

| Problema | Solución |
|---|---|
| Aparece "No pudimos cargar el catálogo" | Revisá que la pestaña esté publicada como **CSV** y que el link esté bien pegado, entre comillas. |
| Sigue el aviso de "Modo demostración" | Falta pegar `URL_PRODUCTOS` en `CONFIG`, o no guardaste el archivo. |
| Una foto muestra el diamante gris | La foto no está compartida como "Cualquier persona con el enlace", o el link está mal copiado. |
| No veo un cambio de la planilla | Esperá unos minutos y recargá: Google tarda en actualizar. |
| El link de un producto dejó de funcionar | Seguramente cambió su `id`. Volvé a poner el número que tenía antes. |
