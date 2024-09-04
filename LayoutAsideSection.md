# Documentación del Componente LayoutAsideSection
### Descripción
`LayoutAsideSection` es un componente de diseño flexible que permite organizar una página con una sección principal y un aside (barra lateral). El componente ofrece la opción de posicionar el aside a la izquierda o a la derecha del contenido principal.

Este componente es ideal para páginas que requieren una disposición con una barra lateral fija, como blogs, paneles de administración, o páginas con menús adicionales.

### Props
* **aside **(React.ReactNode): Contenido que se muestra en la barra lateral (aside). Puede ser cualquier nodo de React, como menús, listas o widgets.
  Requerido: Sí
* **children** (React.ReactNode): Contenido principal que se muestra en el artículo (article). Puede ser cualquier nodo de React, como texto, imágenes o 
  componentes.
 Requerido: Sí
* **asidePosition** ('left' | 'right'): Define si la barra lateral se posiciona a la izquierda o a la derecha del contenido principal.
  Predeterminado: 'left'

### Ejemplo de uso
`<LayoutAsideSection`
 `aside={<NavigationMenu />}`
 `asidePosition="right"`
`>`
 `<ContentArea />`
`</LayoutAsideSection>`

