# Ferretería 8A OCHOA — Sitio web

Página web moderna, sencilla y responsiva para **Ferretería 8A OCHOA**, Santiago de los Caballeros, República Dominicana.

## Contenido del sitio

- **Inicio**: nombre, eslogan y descripción breve.
- **Sobre Nosotros**: historia y valores del negocio.
- **Catálogo de Productos**: categorías (herramientas, construcción, plomería, electricidad). Sin carrito.
- **Horarios de Atención**: días y horas.
- **Ubicación**: dirección y mapa (OpenStreetMap).
- **Contacto**: botón WhatsApp, teléfono y formulario.
- **Preguntas Frecuentes**: disponibilidad, métodos de pago y consultas comunes.

## Cómo ver el sitio

1. Abre la carpeta del proyecto en tu editor o terminal.
2. **Opción A** — Con Node/npm:
   ```bash
   npm install
   npm start
   ```
   Se abrirá el navegador con la página principal (desde la raíz del proyecto).

3. **Opción B** — Abre directamente el archivo `index.html` (en la raíz del proyecto) con tu navegador.  
   Si usas **Live Server** en VS Code/Cursor, abre la raíz del proyecto y “Open with Live Server” en `index.html`.

## Estructura del proyecto

```
ferreteria-8a-website/
├── index.html          ← Página principal (todas las secciones)
├── data/
│   └── products.json   ← Datos del catálogo
├── assets/
│   ├── css/style.css
│   └── js/main.js
├── src/                ← Páginas antiguas (opcionales)
│   ├── about.html
│   ├── products.html
│   └── ...
├── package.json
└── README.md
```

## Diseño

- Diseño limpio, colores sobrios (azul oscuro, grises, toques dorados).
- Tipografía legible (DM Sans, Libre Baskerville).
- Adaptado a móviles (menú hamburguesa, secciones apiladas).

## Notas

- Sustituye el número de teléfono y el enlace de WhatsApp por los reales.
- La dirección en “Ubicación” se puede cambiar; el mapa está centrado en Santiago de los Caballeros.
- El formulario de contacto tiene `action="#"`; puedes conectarlo a un backend o servicio de correo más adelante.
