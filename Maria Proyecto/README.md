# Museo Otaku

Página web de un museo de anime. Es mi proyecto integrador individual de Aplicación Web. Empezó con las prácticas de JavaScript de clase y en esta segunda etapa le agregué gestión de información, buscador, validaciones y diseño responsive.

**Enlace de la página publicada:** (pega aquí la URL que te da Vercel)

## Tecnologías utilizadas

- HTML5
- CSS3 (variables, grid, flexbox, media queries)
- JavaScript (sin librerías)
- LocalStorage para guardar datos en el navegador
- GitHub para el repositorio y Vercel para publicar la página

## Funcionalidades

Las que ya tenía de las prácticas:

- Cambiar el mensaje del título
- Cambiar el color del sitio
- Mostrar y ocultar texto
- Anime del día con cambio de imagen y transición
- Contador "Mide tu poder"
- Pase VIP con validación del nombre
- Modo oscuro y modo claro

Las nuevas de esta etapa:

1. **Mi colección favorita:** agregar animes, ver la lista, eliminar uno y vaciar toda la colección.
2. **Guardado con LocalStorage:** la colección, el modo oscuro, el color del sitio, el contador y el nombre del pase VIP se conservan al recargar.
3. **Buscador en la Sala de leyendas:** filtra los animes mientras se escribe.
4. **Filtro por género:** funciona junto con el buscador.
5. **Botón de favoritos en cada tarjeta:** agrega o quita el anime de la colección.
6. **Validaciones:** el nombre del anime no puede ir vacío, debe tener entre 3 y 40 caracteres, debe llevar letras o números y no se puede repetir.
7. **Estadísticas de la colección:** muestra cuántos animes hay en total, cuántos son de la Sala de leyendas y cuántos agregó el usuario.
8. **Diseño responsive:** se adapta a computadora, tableta y celular.

## Estructura de carpetas

```
museo-otaku/
├── index.html
├── README.md
└── img/
    ├── dragon-ball.jpg
    ├── naruto.jpg
    ├── one-piece.jpg
    ├── hunter-x-hunter.jpg
    ├── fullmetal-alchemist.jpg
    ├── death-note.jpg
    ├── attack-on-titan.jpg
    ├── demon-slayer.jpg
    ├── cowboy-bebop.jpg
    └── spirited-away.jpg
```

Si falta alguna imagen, la página muestra un póster de colores en su lugar.

## Pasos de instalación

1. Descargar o clonar el repositorio.
2. Dejar `index.html` y la carpeta `img` juntos.
3. Abrir `index.html` en el navegador. No necesita instalar nada.

Para verla en internet: subir el repositorio a GitHub, entrar a Vercel, importar el repositorio y publicar.

## Autor

Andy Canseco Pino. Universidad Politécnica de Lázaro Cárdenas.
