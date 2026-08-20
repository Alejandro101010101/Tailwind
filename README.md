# CircuitoVivo — Landing page con Tailwind CSS

Landing page construida con **Tailwind CSS**, desarrollada como proyecto práctico para el Seminario-Taller de Tecnologías Actuales y Emergentes para el Desarrollo Frontend, curso de Desarrollo Web.

Temáticamente vinculado a diagnóstico de circuitos electrónicos, electromecánica de motos y redes de infraestructura — un taller técnico ficticio que combina utility-first CSS con un diseño oscuro tipo "garaje electrónico".

## Demo en vivo

Si GitHub Pages está activado en este repositorio, el proyecto puede verse en:
`https://alejandro101010101.github.io/Tailwidn/`

## Tecnologías utilizadas

- **Tailwind CSS v4** — instalado localmente vía su CLI oficial (npm)
- **HTML5** semántico
- **Node.js / npm** para la gestión de dependencias

## Estructura del proyecto

```
├── index.html              # Landing page principal
├── comparacion.html         # Comparativa CSS puro vs Tailwind (antes/después)
├── src/
│   └── input.css            # Archivo fuente de Tailwind (@import + @theme)
├── output.css                # CSS compilado, generado por el CLI de Tailwind
├── package.json
├── package-lock.json
└── .gitignore
```

## Características del proyecto

- **Landing page** con sección hero y 3 tarjetas de servicios (circuitos, electromecánica de motos, redes)
- **Diseño responsive** mobile-first, usando el sistema de grid de Tailwind (`grid-cols-1` → `md:grid-cols-3`)
- **Tema personalizado** definido en `src/input.css` mediante la directiva `@theme` (colores `copper`, `trace`, `base`, y tipografías `JetBrains Mono` + `Inter`)
- **Página comparativa** (`comparacion.html`) que contrasta un mismo botón implementado con CSS puro vs Tailwind CSS

## Instalación y uso local

Clona el repositorio:

```bash
git clone https://github.com/Alejandro101010101/Tailwidn.git
cd Tailwidn
```

Instala las dependencias:

```bash
npm install
```

Compila el CSS en modo watch (recompila automáticamente al guardar cambios):

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./output.css --watch
```

Abre `index.html` en el navegador (recomendado: extensión **Live Server** de VS Code).

## Dos formas de usar Tailwind CSS

| Método | Uso |
|---|---|
| **CDN** | `<script src="https://cdn.tailwindcss.com"></script>` — cero configuración, ideal para pruebas rápidas |
| **CLI / npm** (usada en este proyecto) | Instalación local real, genera `node_modules`, `input.css` y `output.css` — la forma que se usa en proyectos de producción |

## Contexto académico

- **Universidad:** Universidad Mariano Gálvez de Guatemala — Centro Universitario Cuilapa, Santa Rosa
- **Carrera:** Ingeniería en Sistemas de Información y Ciencias de la Computación
- **Curso:** Desarrollo Web
- **Catedrático:** Ing. José Luis Xiloj Pérez
- **Actividad:** Seminario-Taller: Tecnologías Actuales y Emergentes para el Desarrollo Frontend — Grupo B (Tailwind CSS)

## Autor

**Alejandro** — Estudiante de Ingeniería en Sistemas, UMG Cuilapa
