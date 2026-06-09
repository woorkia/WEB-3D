# 🌐 Web de marca premium con IA — sin saber programar

Crea una web profesional con vídeo cinematográfico, scroll narrativo y diseño premium usando solo IA. Sin Webflow, sin Framer, sin pagar a un desarrollador.

**Caso de uso real:** vender estas webs a marcas pequeñas/medianas (precio orientativo: 1.500-5.000€ por web). Cero código. 100% replicable.

---

## 🛠️ Stack completo (todo gratis o muy barato)

| Herramienta | Para qué sirve | Coste |
|---|---|---|
| **11labs.io** | Generar imágenes + vídeos | Plan free + créditos |
| **Canva** | Unir los vídeos en uno solo | Gratis |
| **VS Code** | Editor donde corre Claude | Gratis |
| **Claude Code** | Genera el código de la web | Plan Pro/Max |
| **GitHub** | Almacenar el código | Gratis |
| **Vercel** | Publicar la web online | Gratis |

---

## 📋 Workflow completo (resumen)

```
9 imágenes  →  5 vídeos  →  Vídeo final  →  Claude Code  →  GitHub  →  Vercel
   (11labs)     (11labs)     (Canva)        (web .html)    (push)    (deploy)
```

Tiempo total: **2-4 horas** la primera vez. **45 min - 1h** cuando le coges el truco.

---

## 🎬 PASO 1 — Generar las 9 imágenes en 11labs

1. Entra en **[11labs.io](https://11labs.io)** y selecciona la opción **Creative**
2. Click en **Image and Video** → **Image**
3. Configura:
   - **Modelo:** GPT image 2 o Nano Banana 2
   - **Ratio:** 16:9
   - **Resolución:** 2K
   - **Cantidad:** 1-2 por prompt
4. Genera las 9 imágenes una a una usando los prompts del archivo `PROMPTS.md`
5. Descarga cada imagen y **renómbralas exactamente así**:
   ```
   image1.jpg
   image2.jpg
   image3.jpg
   ...
   image9.jpg
   ```

> ⚠️ El orden de los nombres importa. Cada imagen va a ser el frame inicial o final de un vídeo. Si te equivocas en el nombrado, los vídeos saldrán mal.

---

## 🎥 PASO 2 — Generar los 5 vídeos en 11labs

En 11labs, cambia al modo **Video**.

Para cada vídeo, configura:
- **Start frame:** sube la imagen correspondiente (ej: image1.jpg)
- **End frame:** sube la siguiente imagen (ej: image2.jpg)
- **Modelo:** VO 3.1 light (barato) o Seedance 2.0 (mejor calidad pero más créditos)
- **Aspect ratio:** 16:9
- **Resolución:** 1080p
- **Duración:** 6 segundos
- **Audio:** OFF
- **Prompt:** el correspondiente en `PROMPTS.md`

**Tabla de mapeo vídeo → imágenes:**

| Vídeo | Start frame | End frame | Nombre archivo final |
|---|---|---|---|
| V1 | image1 | image2 | `v1_intro.mp4` |
| V2 | image2 | image3 | `v2_transition.mp4` |
| V3 | image3 | image4 | `v3_detail.mp4` |
| V4 | image4 | image5 | `v4_breathing.mp4` |
| V5 | image5 | image6 | `v5_outro.mp4` |

> 💡 Adapta los nombres a tu marca. En el ejemplo del té son `v1_teabag.mp4`, `v2_herbs_falling.mp4`, etc.

---

## 🎞️ PASO 3 — Unir los vídeos en Canva

1. Entra en **[canva.com](https://canva.com)**
2. Crea nuevo diseño → **Vídeo horizontal** (Landscape Video)
3. Sube los 5 vídeos que descargaste de 11labs
4. Arrástralos al timeline en orden (v1, v2, v3, v4, v5)
5. Comparte → Descargar → **MP4 1080p**
6. Renombra el archivo descargado como **`final.mp4`**

---

## 💻 PASO 4 — Instalar Claude Code en VS Code

Si ya lo tienes instalado, salta al Paso 5.

1. Descarga **[VS Code](https://code.visualstudio.com/)** y instálalo
2. Abre VS Code
3. Ve a la pestaña de extensiones (lateral izquierdo, icono de cuadros)
4. Busca **"Claude Code"** y instala la extensión oficial de Anthropic
5. Inicia sesión con tu cuenta de Claude (necesitas plan **Pro o Max**)

---

## 🚀 PASO 5 — Generar la web con Claude Code

1. En VS Code, click en **File → Open Folder** y crea una carpeta nueva (por ejemplo `mi-marca-web`)
2. Abre la carpeta vacía
3. **Arrastra el archivo `final.mp4`** a la carpeta (debe aparecer en el panel izquierdo)
4. Abre Claude Code (icono lateral)
5. **Pega el Master Prompt** (lo tienes completo en `PROMPTS.md`)
6. Modifica el prompt con los datos de **TU marca** (nombre, descripción, productos, colores)
7. Pulsa Enter y espera

Claude Code genera el archivo `index.html` completo con:
- Vídeo de fondo full-screen
- Scroll narrativo con texto overlay
- Loading screen profesional
- Header fijo
- Barra de progreso de scroll
- Animaciones suaves

Tarda entre 3-8 minutos según el plan.

---

## 🖼️ PASO 6 — Añadir imágenes de producto

Tu web va a tener una sección de "cards" (tarjetas de producto). Necesitas 3 imágenes más para esto.

1. Genera 3 imágenes más en 11labs con los prompts de **product images** en `PROMPTS.md`
2. Renómbralas como `product_dawn.jpg`, `product_dusk.jpg`, `product_night.jpg` (o lo que mejor case con tu marca: morning/afternoon/evening, premium/standard/basic, etc)
3. Arrástralas a la carpeta del proyecto en VS Code
4. En Claude Code escribe:

```
Añade estas 3 imágenes a las tarjetas de producto:
- product_dawn.jpg → primera tarjeta
- product_dusk.jpg → segunda tarjeta  
- product_night.jpg → tercera tarjeta

Aplica un degradado de fondo en la parte inferior de cada imagen que se mezcle con el fondo de la tarjeta. Mantén el estilo actual de las tarjetas sin cambios.
```

Si las imágenes no aparecen al recargar, vuelve a Claude Code y di:
```
No veo las imágenes en las tarjetas. Aparecen vacías. ¿Puedes revisar qué está mal y arreglarlo?
```

---

## 📦 PASO 7 — Subir el proyecto a GitHub

1. Entra en **[github.com](https://github.com)** (cuenta gratuita)
2. Click en **New repository**
3. Nombre: el de tu proyecto (ej: `mi-marca-web`)
4. Descripción corta (ej: "Web premium generada con IA")
5. Click **Create repository**
6. Copia la URL del repo (será algo tipo `https://github.com/tuuser/mi-marca-web.git`)
7. Vuelve a Claude Code y escribe:

```
Haz push de todos los archivos de este proyecto al siguiente repo de GitHub:
[PEGA AQUÍ TU URL]
```

Claude Code te pedirá autenticación de GitHub la primera vez. Sigue los pasos en pantalla.

---

## 🌍 PASO 8 — Deploy gratis en Vercel

1. Entra en **[vercel.com](https://vercel.com)** y registrate gratis (puedes usar tu cuenta de GitHub)
2. Click en **Add New Project**
3. Te aparecen tus repos de GitHub. Selecciona el que acabas de crear → **Import**
4. Configuración por defecto → **Deploy**
5. Espera 1-2 minutos
6. Listo. Vercel te da una URL del tipo `mi-marca-web.vercel.app`

Esa es tu web pública. Cualquier cambio que hagas y subas a GitHub se despliega automáticamente.

---

## 💰 Cómo monetizarlo

Esta plantilla es vendible. Aquí precios orientativos en el mercado español:

| Servicio | Precio |
|---|---|
| Web básica de 1 página (como esta) | 500-1.500€ |
| Web con dominio personalizado + email setup | 1.500-2.500€ |
| Web + ecommerce básico (Stripe) | 2.500-5.000€ |
| Pack mensual (web + mantenimiento + cambios) | 200-500€/mes |

**Estrategia de outreach:**

1. Identifica marcas pequeñas con webs feas (Instagram → bio link → entra a la web → ¿es de 2018? bingo)
2. Genera la versión nueva con esta plantilla **antes de contactar**
3. Mándales la URL de Vercel por DM o email con frase tipo: *"He visto vuestra marca, hice una versión de cómo podría verse vuestra web. Sin compromiso. Si os gusta, hablamos."*
4. Cierras 1 de cada 10 que contactas, mínimo

---

## ❓ FAQ

**¿Necesito plan Pro de Claude?**
Sí, Claude Code requiere plan Pro o Max. No funciona en el plan gratuito.

**¿Cuántos créditos gasta 11labs?**
Aproximadamente 200-400 créditos por web completa (9 imágenes + 5 vídeos). Con el plan free no te llega; necesitas plan Creator (entre 5-22$/mes según uso).

**¿Puedo usar Higgsfield, Sora, Veo en lugar de 11labs?**
Sí. Cualquier generador imagen-a-vídeo funciona. Higgsfield es buena alternativa.

**¿Y si quiero ecommerce completo con pagos?**
Pídeselo a Claude Code después de generar la web base: *"Añade integración con Stripe para venta de los productos. Crea página de checkout."*

**¿Funciona en móvil?**
Sí. Claude Code genera la web responsive por defecto. Pero verifica siempre en móvil real antes de mandar a cliente.

**¿Cómo personalizo el dominio?**
Vercel deja conectar dominio personalizado gratis. Compra el dominio en Namecheap o Squarespace (5-15€/año) y lo apuntas a Vercel.

---

## 📲 ¿Dudas?

DM a **@ssergivalencia.ai** en Instagram.
