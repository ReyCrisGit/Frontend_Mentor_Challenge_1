# Frontend Mentor - Product preview card component solution

Esta es una solución al desafío [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa).
Los desafío de Frontend Mentor te ayudan a mejorar tus habilidades de codifición mediante la construcción de proyectos realistas. 

## Table of contents

- [Descripcion](#descripcion)
  - [El desafio](#el-desafio)
  - [Captura de pantalla](#captura-de-pantalla)
  - [Enlaces](#enlaces)
- [Mi proceso](#mi-proceso)
  - [Tecnologias utilizadas](#tecnologias-utilizandas)
  - [Lo que aprendi](#lo-que-aprendi)
  - [Desarrollo continuo](#desarrollo-continuo)
  - [Recursos utiles](#recursos-utiles)
- [Autor](#autor)
- [Reconocimientos](#reconocimientos)

## Descripcion

### El desafio

Los usuarios deberían poder:

- Ver la distribución óptima dependiendo del tamaño de la pantalla del dispositivo.
- Ver los estados de :hover (al pasar el cursor) y :focus (al seleccionar) para los elementos interactivos.

### Captura de pantalla

![](./screenshot.jpg)

### Enlaces

- URL de la solución: [GitHub](https://github.com/ReyCrisGit/Frontend_Mentor_Challenge_1)
- URL del sitio en vivo: [GitHubPages](https://reycrisgit.github.io/Frontend_Mentor_Challenge_1/)

## Mi proceso

### Tecnologias utilizadas

- Marcado semántico HTML5
- Propiedades personalizadas de CSS
- Flexbox
- Mobile-first workflow

### Lo que aprendi

Aprendí a utizar el elemento picture, que permite incluir uno o más elementos source para especificar las posibles funtes de imagen condicionando las dimenciones en que puede presentar.

```html
<picture>
  <source
  media="(min-width: 768px)"
  srcset="./images/image-product-desktop.jpg"
  />
  <img src="./images/image-product-mobile.jpg" alt="perfume" />
</picture>
```

### Desarrollo continuo

Dominio de Flexbox, también el uso correcto de identificadores personalizados como id y class, y Mobile-first.

### Recursos utiles

- Los videos de [Jordan Alexander](https://www.youtube.com/@AlexCGDesign)

## Author

Sitio web - [Cristian Barrios](https://github.com/ReyCrisGit)
Frontend Mentor - [Cristian Barrios](https://www.frontendmentor.io/profile/ReyCrisGit)

## Reconocimientos

Al Instructor Jordan Alexander