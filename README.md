# ✨ CSS Visual Effects — Píldora Formativa

Una demostración práctica de efectos visuales en CSS puro: gradientes, sombras, transiciones y transformaciones aplicados sobre una tarjeta interactiva.

---

## 📋 Descripción del tema

Esta píldora cubre cuatro propiedades CSS que trabajan juntas para crear interfaces modernas y con vida:

| Propiedad         | Para qué sirve |
| `linear-gradient` | Fondos con degradado de color |
| `box-shadow`      | Sombras con profundidad y color |
| `transition`      | Suaviza cualquier cambio de estilo |
| `transform`       | Mueve, escala o rota elementos |

El ejemplo es una tarjeta de perfil (`card`) que reacciona al hover: se eleva, crece y muestra un botón animado — todo con CSS puro, sin JavaScript.

---

## 🚀 Cómo ejecutar el proyecto

No necesitas instalar nada. Solo:

1. Clona el repositorio:
   bash
   git clone https://github.com/TU_USUARIO/TU_REPO.git
   cd TU_REPO
   

2. Abre el archivo `index.html` en tu navegador:
   - Doble clic sobre el archivo, o
   - Con extensión **Live Server** en VS Code (botón derecho → *Open with Live Server*)

---

## 📁 Estructura del proyecto

/
├── index.html    → Estructura de la tarjeta
├── style.css     → Todos los efectos visuales
├── slides.html   → Diapositivas de la presentación
└── README.md     → Este archivo


---

## 🧠 Conceptos clave

### `linear-gradient`
css
background: linear-gradient(to right, #7f77dd, #97c459);

Crea un fondo que va de morado a verde. La dirección puede ser `to right`, `to bottom`, o un ángulo como `135deg`.

### `box-shadow`
css
box-shadow: 0 5px 15px rgba(127, 119, 221, 0.5);

Proyecta una sombra debajo del elemento. Usando el color del propio gradiente, la sombra se integra de forma más natural.

### `transition`
css
transition: transform 0.4s ease;
Prepara la animación: indica *qué* propiedad animar, durante *cuánto tiempo* y con *qué ritmo*. Sin esto, los cambios son instantáneos.

### `transform` + `:hover`
css
.card:hover {
  transform: translateY(-10px) scale(1.05);
}

Al pasar el ratón, la tarjeta sube 10px y crece un 5%. El movimiento es suave gracias al `transition` definido antes.

---

## ✅ Buenas prácticas

- Definir siempre `transition` **antes** del `:hover`, no dentro de él.
- Usar `rgba()` con el color del gradiente en `box-shadow` para mayor coherencia visual.
- Animar preferiblemente `transform` y `opacity` — son las propiedades más eficientes para el rendimiento del navegador.
- Evitar animar propiedades como `width`, `height` o `margin` en hover: fuerzan recálculo del layout (reflow).

---

