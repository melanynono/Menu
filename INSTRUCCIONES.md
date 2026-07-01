# 📖 Instrucciones de Uso - Portfolio Melany Nono

## 🎉 ¡Tu portafolio está listo!

Este documento te guiará para usar y personalizar tu portafolio.

---

## 📁 Archivos del Proyecto

### Archivos Principales
✅ **index.html** - Estructura HTML del portafolio  
✅ **style.css** - Todos los estilos CSS  
✅ **particles.js** - Sistema de partículas animadas  

### Imágenes
✅ **avatar.png** - Tu foto de perfil (1.7MB)  
✅ **limon.png** - Ícono del Juego de Limones (1.5MB)  
✅ **gato.png** - Ícono del Juego Cazando (1.9MB)  

### Documentación
✅ **README.md** - Documentación principal  
✅ **ASSETS.md** - Guía de imágenes  
✅ **INSTRUCCIONES.md** - Este archivo  
✅ **prompts/** - Historial de todos los prompts usados  

---

## 🚀 Cómo Visualizar el Portafolio

### Opción 1: Abrirlo Localmente
1. Navega a la carpeta del proyecto
2. Haz doble clic en `index.html`
3. Se abrirá en tu navegador predeterminado

### Opción 2: Servidor Local
```bash
# Si tienes Python instalado
python -m http.server 8000

# Si tienes Node.js con npm
npx serve
```
Luego abre: `http://localhost:8000`

---

## 🎨 Personalización

### Cambiar Colores
Abre `style.css` y modifica las variables al inicio:

```css
:root {
    --pink-soft: #FFB3D9;     /* Rosa pastel */
    --pink-main: #FF6B9D;     /* Rosa vibrante */
    --purple-soft: #C8B1E4;   /* Púrpura suave */
    --purple-main: #9B72CB;   /* Púrpura elegante */
    --mint: #A8E6CF;          /* Verde menta */
    --peach: #FFABAB;         /* Durazno */
    --lavender: #E0BBE4;      /* Lavanda */
    --cream: #FFF5E4;         /* Crema */
}
```

### Cambiar Textos
Abre `index.html` y edita:
- **Nombre**: Línea 24
- **Nickname**: Línea 28
- **Descripción del curso**: Líneas 41-47
- **Descripciones de proyectos**: Líneas 68-71 y 92-95

### Cambiar Enlaces
```html
<!-- Juego de Limones (línea 77) -->
<a href="TU_ENLACE_AQUI" target="_blank" class="btn-neon">

<!-- Juego Cazando (línea 101) -->
<a href="TU_ENLACE_AQUI" target="_blank" class="btn-neon">
```

### Cambiar Redes Sociales
En el footer (líneas 113-128), cambia los `#` por tus enlaces:
```html
<a href="https://github.com/TU_USUARIO" class="social-icon">
<a href="https://linkedin.com/in/TU_PERFIL" class="social-icon">
<a href="https://twitter.com/TU_USUARIO" class="social-icon">
<a href="mailto:TU_EMAIL@ejemplo.com" class="social-icon">
```

---

## 🖼️ Cambiar Imágenes

### Avatar
1. Prepara tu foto (500x500px mínimo)
2. Nómbrala `avatar.png`
3. Reemplaza el archivo en la carpeta raíz

### Íconos de Proyectos
1. Prepara tus imágenes (300x300px, fondo transparente)
2. Nómbralas `limon.png` y `gato.png`
3. Reemplaza los archivos en la carpeta raíz

**💡 Tip:** Usa [Remove.bg](https://remove.bg/) para quitar fondos

---

## 📱 Probar Responsive

### Desde el Navegador
1. Abre el portafolio
2. Presiona `F12` para abrir DevTools
3. Click en el ícono de dispositivo móvil (📱)
4. Prueba diferentes tamaños:
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1200px+)

---

## 🌐 Publicar en Vercel

### Paso 1: Crear cuenta en Vercel
1. Ve a [vercel.com](https://vercel.com)
2. Regístrate con GitHub

### Paso 2: Subir a GitHub
```bash
git init
git add .
git commit -m "Initial commit - Portfolio"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

### Paso 3: Desplegar
1. En Vercel, click "New Project"
2. Importa tu repositorio
3. Click "Deploy"
4. ¡Listo! Tu portafolio está en línea

---

## ✨ Optimización de Imágenes

Tus imágenes actuales son grandes. Optimízalas:

### Herramientas Recomendadas
- **[TinyPNG](https://tinypng.com/)** - Reduce PNG sin perder calidad
- **[Squoosh](https://squoosh.app/)** - Convierte a WebP
- **[Compressor.io](https://compressor.io/)** - Compresión avanzada

### Tamaños Objetivo
```
avatar.png:  500x500px → ~100KB (actualmente 1.7MB)
limon.png:   300x300px → ~50KB (actualmente 1.5MB)
gato.png:    300x300px → ~50KB (actualmente 1.9MB)
```

---

## 🐛 Solución de Problemas

### Las imágenes no se ven
- ✅ Verifica que los archivos estén en la raíz
- ✅ Nombres exactos: `avatar.png`, `limon.png`, `gato.png`
- ✅ Formato PNG

### Las animaciones van lentas
- ⚠️ Optimiza las imágenes (son muy pesadas)
- ⚠️ Cierra otras pestañas del navegador

### El diseño se ve mal en móvil
- ✅ Limpia el cache del navegador
- ✅ Verifica que `style.css` esté cargando

### Las partículas no se ven
- ✅ Asegúrate de que `particles.js` esté cargando
- ✅ Abre la consola (F12) y busca errores

---

## 📊 Checklist Antes de Publicar

- [ ] ✅ Todas las imágenes optimizadas
- [ ] ✅ Enlaces de redes sociales actualizados
- [ ] ✅ Enlaces de proyectos funcionando
- [ ] ✅ Textos revisados sin errores
- [ ] ✅ Probado en móvil y desktop
- [ ] ✅ Favicon agregado (opcional)
- [ ] ✅ Meta tags para SEO (opcional)

---

## 🎯 Siguientes Pasos

1. **Optimiza las imágenes** (importante para velocidad)
2. **Personaliza los textos** según tus preferencias
3. **Agrega tus enlaces de redes sociales**
4. **Prueba en diferentes navegadores**
5. **Haz commit de los cambios**
6. **Publica en Vercel**
7. **Comparte tu portafolio** ¡Estás lista! 🎉

---

## 💡 Ideas para Mejorar

### Futuras Mejoras
- Agregar más proyectos
- Sección de habilidades/skills
- Formulario de contacto
- Blog personal
- Modo oscuro/claro toggle
- Animaciones al scroll
- Testimonios
- Certificaciones

---

## 📞 Soporte

Si tienes dudas:
1. Revisa la documentación en `README.md`
2. Consulta `ASSETS.md` para imágenes
3. Revisa `prompts/prompt1.txt` para ver el historial

---

## 🎨 Diseño

Este portafolio fue diseñado específicamente para una mujer programadora con:
- ✨ Estética femenina profesional
- 💖 Colores suaves y elegantes
- 🌸 Animaciones delicadas
- 💎 Diseño moderno y limpio

---

¡Disfruta tu hermoso portafolio! 💖✨

**Última actualización:** 30 de Junio, 2026
