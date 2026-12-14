## Descripción del Proyecto

PROYECTOFINAL-LENGUAJE es un sitio web informativo y de exhibición dedicado al mundo del hardware retro y los componentes emblemáticos de ordenador de mediados y finales de la década de los 2000. El objetivo principal de la página es funcionar como un escaparate visual donde los entusiastas de la informática clásica pueden explorar, consultar y recordar piezas históricas que marcaron una época en el rendimiento y el diseño de PC.

Desarrollada íntegramente con HTML5 y CSS3, la web ofrece una navegación intuitiva y estructurada en diferentes secciones temáticas para facilitar la búsqueda de información y el análisis detallado de cada componente.

## ¿Qué ofrece la página web?

Página de Inicio (index.html): Funciona como carta de presentación del sitio. Introduce al visitante en la temática del hardware clásico, presenta los artículos más destacados y cuenta con contenido multimedia integrado (como el vídeo promocional de lanzamiento de la NVIDIA GeForce GTX TITAN) para enriquecer la experiencia visual.

Catálogo General (catalogo.html): Es el núcleo de la plataforma. Reúne una extensa colección visual de hardware organizada por categorías, permitiendo echar un vistazo rápido a décadas de evolución tecnológica:

Tarjetas Gráficas: Desde modelos clásicos como la ATI Radeon 9800 o la NVIDIA GeForce 6600, hasta monstruos de doble GPU como la EVGA GeForce 9800 GX2 y la Radeon HD 3870 X2, pasando por las GTX 280 y GT 710.

Procesadores: Una comparativa visual de la histórica rivalidad entre Intel (Pentium 4 551, Core 2 Duo E6600, Core 2 Quad) y AMD (Athlon 64 X2 4200+, 6000+, Phenom II X4 955).

Placas Base, Memoria y Periféricos Internos: Placas legendarias como la ASUS A8N32-SLI, ASUS P8P67, Gigabyte EP45 o EVGA nForce; módulos de memoria Corsair XMS2 y Kingston HyperX; fuentes modulares como la Corsair HX520W y chasis icónicos como la Cooler Master HAF 932 y la Thermaltake Armor.

Fichas Técnicas Detalladas: Para los componentes más representativos (EVGA 9800 GX2, Intel Core 2 Quad y Radeon HD 3870 X2), el sitio dispone de páginas individuales que profundizan en sus especificaciones técnicas, arquitectura e impacto en el mercado.

Sección de Contacto (contacto.html): Un espacio dedicado para que los usuarios puedan enviar consultas, sugerencias o ponerse en contacto con el administrador del portal.


## Estructura del Proyecto

```text
PROYECTOFINAL-LENGUAJE/
├── index.html              # Página principal de presentación y destacados
├── catalogo.html           # Catálogo completo de componentes de hardware
├── contacto.html           # Formulario y sección de contacto
├── estilos.css             # Hoja de estilos principal
├── productos/              # Fichas técnicas detalladas de productos destacados
│   ├── evga9800.html
│   ├── intelcorequad.html
│   └── radeon3870x2.html
├── img/                    # Recursos gráficos e imágenes
│   ├── avatar.svg
│   ├── evga9800gx2.jpg
│   ├── fotograma-1.png
│   ├── intelcorepreview.webp
│   ├── logo.png
│   └── productos/          # Imágenes de productos, miniaturas de catálogo y logotipos SVG
│       ├── catalogo/       # Capturas individuales de cada componente
│       └── logos/          # Logotipos de fabricantes (AMD, EVGA, Microsoft, MSI, NVIDIA)
└── vid/                    # Contenido multimedia
    └── GeForce_GTX_TITAN_Announcement.mp4