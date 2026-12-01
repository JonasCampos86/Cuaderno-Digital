# 📚 Cuaderno Digital

Un espacio personal para organizar, consultar y repasar apuntes de desarrollo web. Cada bloque reúne lecciones con explicaciones, ejemplos y conceptos clave, mientras el propio proyecto sirve para practicar lo aprendido.

**[Abrir el cuaderno](https://cuaderno-digital-apuntes.netlify.app)** · **[Ver el repositorio](https://github.com/JonasCampos86/Cuaderno-Digital)**

## Contenidos

| Bloque | Qué encontrarás |
| --- | --- |
| [JavaScript](pages/javascript/index.html) | DOM, objetos del navegador, promesas, asincronía, Fetch y autenticación. |
| [TypeScript](pages/typescript/index.html) | Fundamentos del lenguaje, tipos, interfaces y herramientas. |
| [SQL](pages/sql/index.html) | MySQL, tablas, consultas, agrupaciones, relaciones, subconsultas y optimización. |
| [Python](pages/python/index.html) | SQLAlchemy ORM: modelos, sesiones, transacciones, operaciones CRUD y relaciones. |
| [React](pages/react/index.html) | Componentes, estado, formularios, efectos, estilos, API y reutilización de lógica. |
| [Diseño con IA](pages/diseno-ia/index.html) | Criterio visual, jerarquía, color y legibilidad para mejorar interfaces con ayuda de IA. |

Los contenidos crecen a medida que avanzo en mi formación. Cada sección tiene su propio índice y sus lecciones independientes.

## El proyecto

Cuaderno Digital tiene un doble propósito: ser una herramienta de estudio y un proyecto real sobre el que practicar. Está construido como un sitio multipágina con HTML, Sass y JavaScript, y utiliza Vite para el desarrollo y la compilación.

Los estilos están organizados en componentes compartidos y la navegación parte de una portada hacia los índices y las lecciones. Vite detecta los archivos HTML de forma recursiva para incluirlos en el build.

## Estructura

```text
Cuaderno-Digital/
├── index.html              # Portada
├── pages/
│   ├── index.html          # Índice general
│   ├── javascript/
│   ├── typescript/
│   ├── sql/
│   ├── python/
│   ├── react/
│   └── diseno-ia/
├── src/
│   ├── js/                 # Comportamiento compartido
│   └── styles/             # Estilos Sass
├── public/
├── vite.config.js
├── netlify.toml
└── package.json
```

## Desarrollo local

Necesitas Node.js y npm instalados. Clona el repositorio e instala las dependencias:

```bash
git clone https://github.com/JonasCampos86/Cuaderno-Digital.git
cd Cuaderno-Digital
npm install
npm run dev
```

Abre en el navegador la dirección que indique Vite en la terminal.

Para generar y revisar la versión de producción en local:

```bash
npm run build
npm run preview
```

## Despliegue

El cuaderno está publicado en [Netlify](https://cuaderno-digital-apuntes.netlify.app). La configuración del proyecto utiliza `npm run build` y publica el contenido generado en `dist`.

## Evolución

El proyecto sigue en desarrollo y se amplía con contenido real de mi formación. Entre las ideas para más adelante están mejorar la portada y explorar un buscador para todo el cuaderno.

## Autor

**Jonás Campos** · Desarrollo web full stack en formación  
[GitHub: @JonasCampos86](https://github.com/JonasCampos86)
