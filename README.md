# Proyecto: Formulario de Login Animado

Este proyecto es un formulario de login responsive con animaciones de fondo. El objetivo era practicar técnicas de CSS moderno y una estructura de HTML semántica.

### ✨ Características Principales

* **Diseño Mobile-First:** La estructura se construyó pensando primero en dispositivos móviles.
* **Animaciones Interactivas:** El formulario reacciona a los estados `:active` y `:focus` para una experiencia de usuario más interactiva.
* **HTML Semántico y BEM:** Se utilizó una estructura HTML lo más semántica posible y se nombraron las clases siguiendo la metodología BEM.
* **CSS Fluido (Responsive):** Se usa `clamp()` para que los tamaños de fuente y contenedores sean fluidos y se adapten a la pantalla, minimizando la necesidad de media queries.
* **Manejo de Interacción Dual:** Se usa `@media (hover: hover)` para aplicar efectos `:hover` solo en dispositivos con mouse, evitando conflictos con el `:active` en móviles.