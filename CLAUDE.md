# Vero Estrada · Intenciones y Sabores: sitio web

Sitio web de **Vero Estrada, Intenciones y Sabores**, una repostería artesanal en Colombia. El sitio está en español. Su objetivo es mostrar los postres y llevar a las personas a pedir por **WhatsApp**. No tiene carrito ni pagos en línea.

- Dueña: Vero Estrada
- WhatsApp: +57 316 296 2476 → `https://wa.me/573162962476`
- Instagram: [@veroestradaintencionesysabores](https://www.instagram.com/veroestradaintencionesysabores/)
- Antes se llamaba "Punto de Caramelo". **No mencionarlo en el sitio** (lo pidió la dueña).

---

## Estructura del proyecto

```
index.html            ← todo el sitio: HTML + CSS + JS en un solo archivo, sin dependencias
assets/               ← logo y fotos de los postres
  logo.png              logo completo (fondo crema #EAEEDB)
  torta-caramelo.webp   foto principal del inicio
  cupcakes.webp         flota en el inicio + tarjeta de producto
  torta-chocolate.jpg   flota en el inicio + "Torta personal de chocolate"
  torta-flores.webp     "Tortas decoradas" + foto del bloque de contacto
  torta-limon.webp      "Torta de limón y frambuesas"
  galletas-nueces.jpg   "Galletas de nueces"
  mini-tortas.jpg       "Mini tortas"
  frasco-galletas.jpg   sección Regalos
  vero-cocina.jpg       foto de Vero en su cocina (sección Nosotros)
  galletas-movimiento.gif  imagen animada, fondo del manifiesto (3.4 MB)
.claude/launch.json   ← configuración para ver el sitio en local desde Claude Code
.claude/serve.ps1     ← servidor local mínimo en PowerShell (puerto 5173)
```

No tiene build, npm ni frameworks. Se abre `index.html` y funciona. Lo único externo son las fuentes de Google Fonts.

### Cómo verlo en local
- **Lo más simple:** doble clic en `index.html`.
- **Con Claude Code:** pedir "abre la vista previa" (usa `.claude/launch.json`, que corre `serve.ps1` en http://localhost:5173).
- **Con Python o Node** (este computador no los tiene): `python -m http.server 5173` o `npx http-server -p 5173`.

---

## Secciones de la página (en orden)

1. **Nav fija:** se vuelve sólida al hacer scroll y subraya la sección activa. En celular (< 880px) tiene menú hamburguesa.
2. **Hero / Inicio:** "Postres hechos con *intención*." Torta de chocolate y caramelo en forma de arco. Cupcakes y porción de torta flotan con efecto parallax al mover el mouse. Sello café que gira con "Intenciones y sabores · hecho a mano".
3. **Franja animada (marquee):** valores del manual (Dulzura, Placer, Sentido, Compartir, Artesanal, Hogar, Alegría).
4. **Nosotros:** foto de Vero en la cocina, frase de la marca y el texto de su publicación "Gratitud" ("Disfrutar lo que hacemos con alegría…"), firmado "— Vero". Debajo, etiquetas de valores.
5. **Nuestros postres:** subtítulo destacado "Algunos de los favoritos", filtros (Todos / Tortas / Para compartir / Eventos) y una cuadrícula de 8 tarjetas. Al tocar una tarjeta se abre una ventana (`<dialog>`) con foto, descripción y el botón "Pedir este postre", que abre WhatsApp con el nombre del producto.
6. **Manifiesto:** el GIF animado de galletas de fondo, con velo café y parallax al hacer scroll. Frase: *"Creemos que el sabor dulce está conectado con el afecto, el amor, la alegría, el placer y el disfrute."*
7. **Regalos con intención:** foto del frasco de galletas y botones de ocasiones. Cada ocasión abre WhatsApp con "Quiero un postre para: …".
8. **Cómo pedir:** 3 pasos (Escríbenos → Elige tu postre → Disfruta).
9. **Contacto:** tarjeta inspirada en la tarjeta impresa, con borde ondulado y la foto de la torta de flores.
10. **Footer** y **botón flotante de WhatsApp**, que muestra "Haz tu pedido" al pasar el mouse.

### Cómo editar contenido
- **Productos:** están en el arreglo `productos` dentro del `<script>` al final de `index.html` (campos: `nombre`, `cat` = tortas | compartir | eventos, `tag`, `img`, `corto`, `desc`). Si `img` está vacío, la tarjeta muestra el ícono de la torta.
- **Ocasiones:** arreglo `ocasiones` en el mismo script.
- **Número de WhatsApp:** constante `WA` en el script. Todos los enlaces con atributo `data-wa="mensaje"` se arman solos.
- **Animación de aparición:** los elementos con clase `.reveal` aparecen al hacer scroll. Respeta `prefers-reduced-motion`.

---

## Decisiones de diseño

### Colores (variables CSS en `:root`)
| Variable | Valor | Uso |
|---|---|---|
| `--cacao` | `#7A4E3E` | café principal: textos, botones, bandas |
| `--cacao-dark` | `#5E3A2D` | hover de botones, degradados |
| `--crema` | `#EAEEDB` | fondo principal (verde crema) |
| `--crema-2` | `#F4F6EC` | fondo alterno de secciones y tarjetas |
| `--hueso` | `#E8E8E3` | tarjeta de contacto (como la tarjeta impresa) |
| `--texto` | `#4A2F25` | texto base |
| `--suave` | `#7d6a60` | texto secundario |

Se usan los colores de los **impresos de 2025** (adhesivos y tarjeta, de WeTransfer), que coinciden con `logo.png`. El **manual de marca (2021)** tiene un café más oscuro (`#633A2C`) y un crema más verde limón (`#F3F8DA`). Si se quiere migrar a esos, basta cambiar las variables, pero el logo PNG quedaría con un tono distinto.

### Tipografías (Google Fonts)
- **Fredoka** (500/600/700): títulos, subtítulos, etiquetas y la franja animada. Es la más parecida al estilo redondeado del logo.
- **Montserrat** (400/500/600): cuerpo de texto. Es la misma de los impresos.
- El wordmark "VERO ESTRADA" del logo es una fuente propia y solo existe como imagen (`logo.png`). En la nav se escribe con Fredoka en mayúsculas.

### Elementos gráficos
- **Ícono de la torta:** redibujado a mano como SVG (`<symbol id="cake">`). Se usa en la nav, el favicon, el sello, la franja, el manifiesto y el footer.
- **Borde ondulado** (como en el adhesivo y la tarjeta): separadores `.wave` entre secciones y el borde de la tarjeta de contacto.
- Esquinas muy redondeadas (`--radius: 28px`), botones tipo píldora y sombras suaves cafés.

---

## Manual de marca (resumen)
Manual hecho por Sr. Wheel (nov. 2021). El archivo original es `VeroEstrada_Keynote.pdf`, que **no está en el repo**: estaba en Descargas del otro PC.
- **Beneficio funcional:** "Somos una repostería de intenciones y sabores."
- **Beneficios emocionales:** Dulzura, Placer, Sentido, Voluntad, Compartir, Artesanal, Lenta.
- **Valores:** Salud, Bienestar, Sabor, Hogar, Noble.
- **Palabras clave:** Tranquilo, Hogar, Familia, Vida, Amoroso, Divertido, Cocina, Cool, Creatividad, Repostería, Energía, Noble.
- **Propósito:** "Subir la frecuencia de las personas."
- **Manifiesto:** "Queremos ser felices respetando amorosamente a los demás, llevamos emociones hechas con dulzura a las mesas de las familias, preparamos alimentos conscientes llenos de buenas intenciones que no solo alimentan el cuerpo sino que también elevan nuestra energía, creemos que el sabor dulce está conectado con el afecto, el amor, la alegría, el placer y el disfrute."
- **Aplicaciones del manual:** papelería, tarjetas, delantal, servilletas, bolsas y empaques, todos con el borde ondulado y el café sobre verde crema.

## Preferencias de contenido de la dueña (respetar siempre)
- Decir **"Cheesecake"**, nunca "tartas de queso crema".
- **No** promocionar el mousse de chocolate.
- **No** mencionar "Punto de Caramelo".
- **No** decir "en pequeñas cantidades". El texto aprobado es: "Trabajamos por pedido, con ingredientes de verdad y mucho cariño en cada capa."
- "Algunos de los favoritos" va como **subtítulo destacado** en la sección de postres.
- No inventar precios, tiempos de entrega ni zonas de cobertura: no se han definido.

---

## Historial de lo que se ha hecho
1. **v1 (5 oct 2026):** primera página a partir del logo, los impresos de WeTransfer y el Instagram. Secciones, colores y botones de WhatsApp.
2. **v2 (6 oct 2026):** ajustes de texto pedidos por la dueña: se quitó "en pequeñas cantidades" y "Punto de Caramelo", Cheesecake en vez de tartas, sin mousse, subtítulo destacado. Se agregaron los valores y el manifiesto del manual de marca.
3. **v3 (13 oct 2026):** rediseño más profesional e interactivo con las fotos reales: hero con fotos y parallax, franja animada, Nosotros con la foto de Vero y su texto "Gratitud", galería con filtros y ventanas de pedido, GIF animado de fondo en el manifiesto, sección Regalos con ocasiones que abren WhatsApp, menú móvil y botón flotante.

## Pendientes / por confirmar con la dueña
- [ ] **Confirmar nombres de productos** inventados a partir de las fotos: "Torta de chocolate y caramelo", "Torta de limón y frambuesas", "Galletas de nueces", "Mini tortas" (blancas con corazones plateados).
- [ ] **Foto del Cheesecake:** hoy su tarjeta muestra el ícono de la torta.
- [ ] **Confirmar** que le gusta usar el texto de "Gratitud" en la sección Nosotros.
- [ ] **Optimizar `galletas-movimiento.gif`** (3.4 MB): convertirlo a MP4/WebM en un `<video autoplay muted loop playsinline>` para que cargue mucho más rápido.
- [ ] Optimizar las fotos JPG grandes (`frasco-galletas.jpg` mide 2000 px) a WebP de ~1200 px.
- [ ] Definir si se agregan precios, tiempo mínimo de anticipación y zona de entrega.
- [ ] **Publicar el sitio:** GitHub Pages (gratis, desde este repo), Netlify Drop o Vercel. Opcional: dominio propio (ej. veroestrada.com).
- [ ] Después de publicar: cambiar `og:image` a una URL absoluta para que la vista previa se vea bien al compartir el enlace en WhatsApp e Instagram.
- [ ] Ideas a futuro: galería conectada a Instagram, testimonios reales de clientes, formulario de pedido que arme el mensaje de WhatsApp, Google Analytics.

## Notas para retomar en otro computador
- Clonar el repo y abrir la carpeta con Claude Code: este archivo da todo el contexto.
- En el PC original las fotos venían de `C:\Users\mlope\Downloads` (zip de WeTransfer con los impresos `.ai`/`.pdf`, el manual PDF y las fotos). Esos originales **no están en el repo**. Solo están las versiones ya usadas en `assets/`.
- Algunas imágenes (por ejemplo la del frasco y el GIF) parecen generadas con IA (Gemini). Sirven de referencia, pero conviene reemplazarlas por fotos reales cuando las haya.
- La vista previa del navegador de Claude a veces muestra capturas desactualizadas: verificar con JavaScript si algo "no aparece".
- No hay contraseñas, claves API ni datos sensibles en el proyecto (revisado el 19 dic 2026).
