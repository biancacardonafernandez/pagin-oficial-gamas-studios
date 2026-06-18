# 🎨 GAM+ - Agencia Creativa

Bienvenido a la página web de **GAM+**, una agencia creativa moderna, profesional y de diseño limpio. Con una estética contemporánea inspirada en la paleta de colores del logo de la agencia.

---

## 📋 Estructura del Proyecto

```
Hito 5 Pagina Examen Bianca Cardona/
│
├── index.html                 # Página Principal
├── contacto.html              # Página de Contacto
├── portfolio.html             # Página de Portafolio
│
├── assets/
│   ├── css/
│   │   └── styles.css         # Estilos principales (Diseño moderno)
│   ├── js/
│   │   └── script.js          # Funcionalidad (filtros, formularios, etc.)
│   └── images/                # Carpeta para tus fotos y videos
│
└── README.md                  # Este archivo
```

---

## 🎯 Páginas Incluidas

### 1. **INDEX.HTML** - Página Principal
Contiene:
- ✅ **Hero Section**: Título principal "IDEAS QUE CONECTAN" con gráfico
- ✅ **Sección de Valores**: INNOVACIÓN, SEGURIDAD, INTEGRIDAD
- ✅ **Nuestros Proyectos**: 3 proyectos destacados
- ✅ **Misión y Visión**: Dos tarjetas con propósito de la agencia
- ✅ **4 Integrantes del equipo**: Con espacios para fotos y cargos
- ✅ **Call to Action**: Sección para contacto

### 2. **CONTACTO.HTML** - Página de Contactos
Contiene:
- ✅ **Formulario completo**: Nombre, Email, Teléfono, Empresa, Mensaje
- ✅ **Validación de formulario**: Se requieren campos obligatorios
- ✅ **Mensaje de Agradecimiento**: "Gracias por tu mensaje. Te responderemos a la brevedad posible para cotizar tu pedido"
- ✅ **Información de contacto**: Dirección, teléfono, email, horarios
- ✅ **Redes sociales**: Enlaces a todas las plataformas
- ✅ **Sección de servicios**: Qué ofrece GAM+

### 3. **PORTFOLIO.HTML** - Página de Portafolio
Contiene:
- ✅ **Galería filtrable**: 3 categorías principales
- ✅ **Filtros funcionales**:
  - 🎯 **Todos**: Muestra todo el contenido
  - 📣 **Campañas**: Para imágenes de campañas
  - 🎬 **Audiovisual**: Para videos
  - 🎨 **Piezas Gráficas**: Para diseños gráficos
- ✅ **Espacios para contenido**: 4 ejemplos en cada categoría
- ✅ **CTA**: Sección de conversión a contacto

---

## 🎨 Colores & Diseño

El nuevo diseño utiliza una estética moderna con:

| Elemento | Color | Código |
|----------|-------|--------|
| 🟠 Primario (Botones, énfasis) | Naranja | `#FF6B35` |
| 🟢 Secundario (Acentos) | Turquesa | `#1DD1A1` |
| 🟡 Detalles | Amarillo | `#FFD93D` |
| ⚫ Texto principal | Oscuro | `#2c3e50` |
| ⚪ Fondo claro | Gris claro | `#f9fafb` |

### Características de Diseño:
- **Header blanco**: Limpio y moderno
- **Hero en 2 columnas**: Texto + gráfico ilustrativo
- **Tarjetas elevadas**: Con sombras sutiles
- **Tipografía moderna**: Poppins para toda la página
- **Responsive**: Se adapta perfectamente a móviles, tablets y desktop
- **Animaciones sutiles**: Transiciones suaves y profesionales

---

## 🔧 Cómo Personalizar

### 📸 Agregar Fotos de Integrantes (INDEX.HTML)

1. Busca la sección "TEAM SECTION" en `index.html`
2. Reemplaza en cada miembro:

**De esto:**
```html
<div class="member-image">
    📸 Miembro 1
</div>
```

**A esto:**
```html
<div class="member-image">
    <img src="assets/images/miembro1.jpg" alt="Nombre del Miembro">
</div>
```

3. Actualiza la información:
```html
<h4>Juan Pérez</h4>
<p class="member-position">Director Creativo</p>
<p class="member-description">Especialista en diseño y estrategia</p>
```

### 📷 Agregar Imágenes al Portafolio (PORTFOLIO.HTML)

**Para agregar una imagen de campaña:**
```html
<div class="gallery-item" data-category="campaigns">
    <img src="assets/images/campana1.jpg" alt="Campaña">
    <span class="category-badge">Campaña</span>
</div>
```

**Para agregar un video:**
```html
<div class="gallery-item" data-category="audiovisual">
    <video controls>
        <source src="assets/images/video1.mp4" type="video/mp4">
    </video>
    <span class="category-badge">Audiovisual</span>
</div>
```

**Para agregar diseño gráfico:**
```html
<div class="gallery-item" data-category="graphics">
    <img src="assets/images/diseno1.jpg" alt="Diseño">
    <span class="category-badge">Gráfica</span>
</div>
```

### 🖼️ Agregar Proyectos Destacados (INDEX.HTML)

En la sección "PROJECTS SECTION":
```html
<div class="project-card">
    <div class="project-image">
        <img src="assets/images/proyecto1.jpg" alt="Proyecto">
    </div>
    <div class="project-info">
        <p class="project-category">Branding</p>
        <h3 class="project-title">Nombre del Proyecto</h3>
    </div>
</div>
```

### 📝 Editar Información de Contacto

En `contacto.html`, busca y reemplaza:
- **Dirección**: `Calle Principal #123`
- **Teléfono**: `+1 (234) 567-890`
- **Email**: `info@gamplus.com`

### 🔗 Actualizar Enlaces de Navegación

El menú de navegación en el header ahora incluye:
- Inicio
- Servicios
- Proyectos
- Nosotros
- Contacto
- Botón "Hablemos"

Personaliza estos enlaces según sea necesario.

---

## 💻 Estructura de Carpetas para Medios

```
assets/
└── images/
    ├── equipo/
    │   ├── miembro1.jpg
    │   ├── miembro2.jpg
    │   ├── miembro3.jpg
    │   └── miembro4.jpg
    ├── proyectos/
    │   ├── proyecto1.jpg
    │   ├── proyecto2.jpg
    │   └── proyecto3.jpg
    └── portfolio/
        ├── campanas/
        │   └── *.jpg
        ├── audiovisual/
        │   └── *.mp4
        └── graficas/
            └── *.jpg
```

---

## ⚙️ Funcionalidades Implementadas

✅ **Navegación moderna**: Header limpio con logo gradient  
✅ **Hero responsivo**: En 2 columnas en desktop  
✅ **Sección de valores**: Con iconos y descripción  
✅ **Galería filtrable**: Por categorías (campañas, audiovisual, gráficas)  
✅ **Formulario de contacto**: Con validación y mensaje de éxito  
✅ **Tarjetas de proyecto**: Con información y categoría  
✅ **Equipo de 4 miembros**: Con fotos, nombre y cargo  
✅ **Animaciones suaves**: En scroll y hover  
✅ **Redes sociales integradas**: Botones del footer  
✅ **Responsive 100%**: Mobile, tablet y desktop  
✅ **Botón "Hablemos"**: En el header para CTA rápida  

---

## 📱 Responsividad

La página se adapta perfectamente a:
- 📱 **Móviles**: 320px - 768px (1 columna, diseño stacked)
- 📱 **Tablets**: 768px - 1024px (2 columnas)
- 🖥️ **Desktop**: 1024px+ (diseño completo)

---

## 🚀 Cómo Abrir la Página

1. **Opción 1**: Haz doble clic en `index.html`
2. **Opción 2**: Click derecho en `index.html` → "Abrir con" → Tu navegador
3. **Opción 3**: Arrastra `index.html` a la ventana del navegador

---

## 🎓 Notas Importantes

- Los colores siguen la paleta del logo de GAM+ (naranja, turquesa, amarillo)
- El diseño es moderno, limpio y profesional
- Todas las fuentes provienen de Google Fonts (Poppins)
- Los iconos son de Font Awesome (CDN)
- El formulario NO envía datos a servidor (solo valida)
- La página es totalmente responsive
- Compatible con todos los navegadores modernos

---

## 📞 Próximos Pasos (Opcionales)

Para mejorar aún más:

1. **Integrar servicio de formulario**: Formspree, EmailJS o backend propio
2. **Agregar animaciones avanzadas**: AOS o GSAP
3. **Optimizar para SEO**: Metadata, Open Graph, schema markup
4. **Google Analytics**: Rastrear usuarios
5. **Implementar PWA**: Instalar como app
6. **Agregar blog**: Sección de noticias/articles

---

## ✅ Checklist de Personalización

- [ ] Actualizar nombres de los 4 integrantes
- [ ] Agregar fotos de los integrantes
- [ ] Actualizar información de contacto
- [ ] Agregar 3 proyectos destacados
- [ ] Llenar galería de portafolio (campañas, audiovisual, gráficas)
- [ ] Actualizar enlaces de redes sociales
- [ ] Cambiar los enlaces de "Servicios" y "Nosotros" si es necesario
- [ ] Revisar todos los textos y descripciones
- [ ] Probar en móvil, tablet y desktop

---

## 🎉 ¡Está Listo!

Tu página web de **GAM+** está completa, moderna y profesional.

Solo necesitas:
1. Agregar las fotos de tus integrantes
2. Actualizar la información de contacto
3. Llenar la galería de portafolio con tus trabajos

**¡Que la disfrutes! 🚀**

---

**Creado con ❤️ para GAM+ - Agencia Creativa**
