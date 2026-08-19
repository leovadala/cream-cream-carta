# Cream&Cream - Carta Online

Página de carta/menú responsiva y minimalista para Cream&Cream, lista para Linktree.

## 🎯 Características

- ✅ Diseño elegante y minimalista (blanco, negro, verde salvia)
- ✅ Totalmente responsivo (funciona en móvil y desktop)
- ✅ Hero section con branding
- ✅ Categorías de productos: Café de Especialidad, Pastelería, Otras Opciones
- ✅ Carruseles visuales con auto-scroll
- ✅ Fácil de actualizar precios y productos
- ✅ Sin dependencias (HTML puro + CSS + JavaScript vanilla)

## 🚀 Cómo Deployar en Vercel

### Opción 1: Deploy Directo (Recomendado - 2 minutos)

1. Ve a [vercel.com/new](https://vercel.com/new)
2. Selecciona **"Import Git Repository"**
3. Pega la URL de tu repo: `https://github.com/tu-usuario/cream-cream-carta`
4. Haz clic en **"Import"**
5. Vercel deployará automáticamente
6. ¡Obtendrás una URL como `cream-cream-carta.vercel.app`!

### Opción 2: Desde la Terminal (Alternativa)

```bash
npm install -g vercel
vercel
```

Sigue las instrucciones interactivas en tu terminal.

## 📝 Cómo Actualizar Precios y Productos

1. Abre el archivo `index.html` en tu editor de texto
2. Busca el precio que quieras cambiar (ej: `$4.900`)
3. Cámbialo por el nuevo valor
4. Guarda el archivo
5. Haz un commit y push a GitHub:
   ```bash
   git add index.html
   git commit -m "Actualizar precios"
   git push
   ```
6. **Vercel redeploya automáticamente en ~1 minuto** ✨

## 🖼️ Cómo Agregar Imágenes a los Carruseles

Los carruseles actualmente tienen emojis. Para cambiarlos por fotos:

1. Obtén URLs de tus imágenes (puedes hostearlas en tu servidor, Google Drive, o usar un servicio como Imgur)
2. Abre `index.html`
3. Busca la sección `<!-- CARRUSEL CAFÉ -->` (línea ~380)
4. Reemplaza cada `carousel-slide` con:
   ```html
   <div class="carousel-slide">
       <img src="TU-URL-DE-IMAGEN" style="width: 100%; height: 100%; object-fit: cover;">
   </div>
   ```
5. Repite para los otros carruseles (Pastelería, Otras Opciones)
6. Guarda y haz push a GitHub

## 🔗 Para Linktree

1. Una vez deployada en Vercel, copia tu URL (ej: `cream-cream-carta.vercel.app`)
2. Abre tu Linktree
3. Agrega un nuevo enlace con:
   - **Título:** "Nuestra Carta"
   - **URL:** `https://cream-cream-carta.vercel.app`
4. ¡Listo! Tu carta está lista para compartir.

## 📋 Estructura del Proyecto

```
cream-cream-carta/
├── index.html          # La página completa (HTML + CSS + JS)
└── README.md          # Este archivo
```

## ⚙️ Personalización Avanzada

Si quieres hacer cambios más grandes (colores, fuentes, layouts):

- **Colores principales:** Busca `#5a7a71` (verde salvia) en el CSS
- **Hero section:** Busca `.hero` en el CSS
- **Estilos de carruseles:** Busca `.carousel` en el CSS

## 🔄 Historial de Cambios

- **v1.0** (Agosto 2026): Lanzamiento inicial con 3 categorías, carruseles y footer

## 📧 Soporte

Para cambios o preguntas, contacta a Leo Vadala (leovadala@gmail.com)

---

**Cream&Cream · Cremas Artesanales · Monte Grande, Buenos Aires**
