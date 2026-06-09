# 📝 Prompts listos para copiar y pegar

Este archivo contiene todos los prompts del workflow. Copia y pega tal cual, adaptando solo los datos de tu marca donde se indique.

---

## 🖼️ PROMPTS PARA IMÁGENES (11labs.io modo Image)

> **Nota:** estos prompts están en inglés porque los modelos de imagen funcionan mejor en inglés. No los traduzcas.

### Image 1 — Hero shot del producto principal
```
Ultra realistic cinematic photograph of [TU PRODUCTO PRINCIPAL], 
centered, premium product photography, soft natural lighting, 
warm golden hour atmosphere, subtle steam/mist around the product, 
shallow depth of field, luxurious aesthetic, 8K, hyper detailed, 
editorial style, 16:9 cinematic composition
```

### Image 2 — Ingredientes / materiales sueltos
```
Cinematic close-up of [INGREDIENTES/MATERIALES DE TU PRODUCTO] 
floating in the air, frozen in time, dramatic side lighting, 
dark moody background with golden highlights, 
hyperrealistic, macro photography style, 16:9 aspect ratio
```

### Image 3 — Producto en uso / contexto premium
```
Cinematic shot of [TU PRODUCTO] being used in a luxurious setting, 
hands gently holding/interacting with it, soft warm light, 
marble or wooden premium surface, blurred elegant background, 
high-end editorial photography, 16:9
```

### Image 4 — Detalle macro
```
Extreme macro photograph of [DETALLE DEL PRODUCTO], 
showing texture, color and craftsmanship, dramatic lighting, 
shallow focus, fine art product photography, 16:9
```

### Image 5 — Atmosphere shot
```
Atmospheric scene featuring [TU PRODUCTO] in a serene environment, 
soft natural light streaming through a window, 
minimalist setup, premium feel, calm mood, 16:9
```

### Image 6 — Pouring / action shot
```
Slow motion cinematic capture of [ACCIÓN PRINCIPAL DE TU PRODUCTO 
— pouring liquid, opening packaging, etc.], 
dramatic backlighting, particles suspended in the air, 
luxury commercial style, 16:9
```

### Image 7 — Ritual / moment
```
A pair of hands wrapped around [TU PRODUCTO en momento de uso], 
intimate close-up, soft warm light, sense of comfort and luxury, 
cinematic depth of field, 16:9
```

### Image 8 — Brand story shot
```
Cinematic wide shot of the origin/source of [TU PRODUCTO] — 
[describe el lugar: campo, taller artesanal, cocina, etc.], 
golden hour light, atmospheric, premium documentary style, 16:9
```

### Image 9 — Final hero / lifestyle
```
Hero lifestyle photograph of [TU PRODUCTO] in its final premium 
presentation, ready to be consumed/used, perfect lighting, 
luxurious composition, magazine cover quality, 16:9
```

---

## 🎥 PROMPTS PARA VÍDEOS (11labs.io modo Video)

> Configuración fija para todos: 16:9, 1080p, 6 segundos, audio OFF, modelo VO 3.1 light.

### Video 1 — Intro (Start: image1, End: image2)
```
Slow cinematic zoom-in towards the product, smooth camera movement, 
elegant pacing, premium commercial feel, soft warm lighting
```

### Video 2 — Transition (Start: image2, End: image3)
```
Smooth transition between ingredients falling and product reveal, 
slow motion particles, dramatic lighting shift, cinematic
```

### Video 3 — Detail reveal (Start: image3, End: image4)
```
Cinematic camera glide over product surface revealing details and 
texture, extreme close-up, slow elegant movement
```

### Video 4 — Atmosphere breathing (Start: image4, End: image5)
```
Subtle atmospheric movement, gentle steam/light particles flowing, 
breathing slow motion, peaceful and luxurious mood
```

### Video 5 — Outro hands wrap (Start: image5, End: image6)
```
Hands gently wrapping around the product in slow motion, 
intimate cinematic shot, soft warm lighting, sense of comfort 
and luxury
```

---

## 🤖 MASTER PROMPT PARA CLAUDE CODE

> Este es EL prompt clave. Copia tal cual y modifica solo las partes en `[MAYÚSCULAS]`.

```
You are building a luxury scroll-driven narrative website for [NOMBRE DE LA MARCA], 
a premium [TIPO DE PRODUCTO/SERVICIO] brand.

TECH STACK:
- Pure HTML, CSS, and vanilla JavaScript only
- No frameworks, no build process
- Single index.html file with all CSS and JS inlined
- Use the video file "final.mp4" attached in this folder as background

CORE MECHANIC:
- Full-screen cinematic video background that plays continuously
- Scroll-driven narrative: as the user scrolls, text overlays appear at specific scroll positions, fade in and out smoothly
- The video controls speed/playback based on scroll position when possible
- Premium editorial typography (use Playfair Display for headings, Inter for body)

ESSENTIAL SECTIONS:
1. Loading screen — minimalist, brand name appears with subtle fade-in animation, then disappears
2. Fixed header with brand logo (just text), transparent background, subtle blur effect
3. Scroll progress bar at the top (very thin, gold color #C8A876)
4. Hero section with full video background + first text overlay
5. Scroll-driven text overlays:
   - Section 1: "[FRASE 1 — sobre el origen/historia de la marca]"
   - Section 2: "[FRASE 2 — sobre el proceso/artesanía]"
   - Section 3: "[FRASE 3 — sobre la experiencia del producto]"
   - Section 4: "[FRASE 4 — promesa de marca]"
6. Product showcase section with 3 product cards (I'll add the images later)
7. Footer with brand name, simple navigation links (Story / Products / Contact), 
   and copyright

DESIGN SYSTEM:
- Primary color: deep [COLOR PRINCIPAL — ej: forest green #1a3d2e]
- Accent color: gold [COLOR ACENTO — ej: #C8A876]
- Background: cream [COLOR FONDO — ej: #FAF7F2]
- Typography: Playfair Display (display) + Inter (body)
- Smooth scroll behavior throughout
- Subtle parallax effects on text overlays
- All transitions: 0.6s ease-out

INTERACTIONS:
- Text overlays fade in when scrolled into view
- Video plays muted, autoplay, loop
- Smooth scroll snapping between major sections (optional)
- Hover effects on product cards: subtle scale and shadow

OUTPUT:
Generate a single, complete, production-ready index.html file with:
- All CSS in <style> tag in <head>
- All JavaScript in <script> tag before </body>
- Inline SVG icons where needed
- Responsive design (mobile-first, then tablet, then desktop)
- Smooth performance (no laggy scroll)

Make it feel like a $5,000 boutique brand website. Premium, editorial, 
cinematic. Like Aesop, Le Labo, or a luxury fashion house website.
```

---

## 🖼️ PROMPTS PARA IMÁGENES DE PRODUCTO (después del prompt principal)

Genera 3 imágenes más en 11labs con estos prompts:

### product_dawn.jpg (o variante 1)
```
Premium product shot of [TU PRODUCTO VARIANTE 1], 
soft morning light, golden hour, minimalist composition, 
luxurious aesthetic, white-cream background gradient, 
hyperrealistic, magazine quality, 1:1 square format
```

### product_dusk.jpg (o variante 2)
```
Premium product shot of [TU PRODUCTO VARIANTE 2], 
warm afternoon sunset light, deep amber tones, 
minimalist composition, luxurious aesthetic, 
warm background gradient, hyperrealistic, 1:1 square format
```

### product_night.jpg (o variante 3)
```
Premium product shot of [TU PRODUCTO VARIANTE 3], 
moody evening light, deep blue and gold tones, 
minimalist composition, luxurious aesthetic, 
dark background gradient, hyperrealistic, 1:1 square format
```

---

## 🔧 PROMPT PARA AÑADIR IMÁGENES A LAS TARJETAS

Una vez que tengas las 3 imágenes en la carpeta del proyecto y Claude Code haya generado la web base, pega esto:

```
Añade estas 3 imágenes a las tarjetas de producto en la sección 
de productos:

- product_dawn.jpg → primera tarjeta (variante "Dawn" o equivalente)
- product_dusk.jpg → segunda tarjeta (variante "Dusk" o equivalente)
- product_night.jpg → tercera tarjeta (variante "Night" o equivalente)

Aplica un degradado de fondo (gradient fade) en la parte inferior 
de cada imagen que se mezcle con el color de fondo de la tarjeta. 
Mantén el estilo actual de las tarjetas sin cambios (mismo tamaño, 
mismo padding, mismo hover effect).
```

---

## 🚀 PROMPT PARA HACER PUSH A GITHUB

Después de crear el repo vacío en GitHub:

```
Haz commit y push de todos los archivos de este proyecto al 
siguiente repositorio de GitHub:

[PEGA AQUÍ LA URL DE TU REPO]

Si es la primera vez, configura git con mi usuario:
- name: [TU NOMBRE]
- email: [TU EMAIL DE GITHUB]
```
