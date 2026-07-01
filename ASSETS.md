# 🖼️ Guía de Assets e Imágenes

## Imágenes Utilizadas

### 1. Avatar (avatar.png)
- **Ubicación**: Raíz del proyecto
- **Uso**: Foto de perfil principal
- **Dimensiones recomendadas**: 500x500px mínimo
- **Formato**: PNG con fondo transparente o circular
- **Implementación**: 
  - Se muestra en un contenedor circular de 200x200px
  - Tiene borde brillante rosa
  - Animación de levitación
  - Efecto glow suave

**Código HTML:**
```html
<div class="avatar-circle">
    <img src="avatar.png" alt="Melany Nono" class="avatar-img">
</div>
```

**Estilos aplicados:**
- Border-radius: 50% (circular)
- Object-fit: cover
- Hover: scale(1.1)
- Box-shadow con colores rosa y púrpura

---

### 2. Limón (limon.png)
- **Ubicación**: Raíz del proyecto
- **Uso**: Ícono del Juego de Limones
- **Dimensiones recomendadas**: 300x300px
- **Formato**: PNG con fondo transparente
- **Implementación**:
  - Contenedor de 140x140px con gradiente rosa-púrpura
  - Animación de rebote
  - Padding interno de 10px

**Código HTML:**
```html
<div class="project-icon-neon">
    <img src="limon.png" alt="Juego de Limones" class="project-img">
</div>
```

**Estilos aplicados:**
- Width/Height: 100%
- Object-fit: contain
- Drop-shadow blanco
- Hover: scale(1.1) + rotate(5deg)

---

### 3. Gato (gato.png)
- **Ubicación**: Raíz del proyecto
- **Uso**: Ícono del Juego Cazando
- **Dimensiones recomendadas**: 300x300px
- **Formato**: PNG con fondo transparente
- **Implementación**:
  - Contenedor de 140x140px con gradiente púrpura-mint
  - Animación de rebote (delay 0.5s)
  - Padding interno de 10px

**Código HTML:**
```html
<div class="project-icon-neon">
    <img src="gato.png" alt="Juego Cazando" class="project-img">
</div>
```

**Estilos aplicados:**
- Width/Height: 100%
- Object-fit: contain
- Drop-shadow blanco
- Hover: scale(1.1) + rotate(5deg)

---

## Recomendaciones para Optimización

### Tamaños Óptimos
```
avatar.png:  500x500px  (máx 200KB)
limon.png:   300x300px  (máx 100KB)
gato.png:    300x300px  (máx 100KB)
```

### Formato
- **PNG**: Para imágenes con transparencia
- **JPG**: Si no requiere transparencia (avatar)
- **WebP**: Alternativa moderna para mejor compresión

### Herramientas de Optimización
- [TinyPNG](https://tinypng.com/) - Compresión PNG
- [Squoosh](https://squoosh.app/) - Compresión avanzada
- [Remove.bg](https://remove.bg/) - Remover fondos

---

## Cómo Cambiar las Imágenes

### 1. Reemplazar Avatar
1. Nombra tu nueva imagen como `avatar.png`
2. Colócala en la raíz del proyecto
3. Reemplaza el archivo existente
4. Recarga la página

### 2. Reemplazar Íconos de Proyectos
1. Para el juego de limones: `limon.png`
2. Para el juego cazando: `gato.png`
3. Mantén el fondo transparente
4. Usa dimensiones cuadradas (1:1)

---

## Estructura Visual

```
┌─────────────────────────────────────┐
│                                     │
│    ┌─────────────────────┐         │
│    │    avatar.png       │         │
│    │   (200x200 circle)  │         │
│    └─────────────────────┘         │
│                                     │
│         MELANY NONO                 │
│         @DevMelany                  │
│                                     │
└─────────────────────────────────────┘

        MIS PROYECTOS

┌──────────────────┐  ┌──────────────────┐
│                  │  │                  │
│  ┌────────────┐  │  │  ┌────────────┐  │
│  │ limon.png  │  │  │  │  gato.png  │  │
│  │  (140x140) │  │  │  │  (140x140) │  │
│  └────────────┘  │  │  └────────────┘  │
│                  │  │                  │
│  Juego Limones   │  │  Juego Cazando   │
└──────────────────┘  └──────────────────┘
```

---

## Paleta de Colores de las Imágenes

Para mantener coherencia visual, considera usar estos tonos:

**Avatar:**
- Tonos cálidos
- Rosa, púrpura, durazno
- Buena iluminación

**Íconos de Proyectos:**
- Colores brillantes
- Alto contraste
- Fondo transparente

---

## Troubleshooting

### La imagen no se muestra
1. Verifica que el nombre del archivo sea exacto (distingue mayúsculas/minúsculas)
2. Asegúrate de que esté en la carpeta raíz
3. Verifica que el formato sea PNG

### La imagen se ve pixelada
1. Usa una imagen con mayor resolución
2. Mínimo 500x500px para avatar
3. Mínimo 300x300px para íconos

### La imagen se deforma
1. Usa imágenes cuadradas (ratio 1:1)
2. El CSS usa `object-fit: cover/contain`
3. No uses imágenes rectangulares

---

💖 Diseñado con atención al detalle
