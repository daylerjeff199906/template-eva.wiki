# Documentación del Componente HeaderSection
### Descripción
HeaderSection es un componente de interfaz de usuario que proporciona una estructura estándar para los encabezados de secciones dentro de una aplicación Next.js. Incluye un título, un subtítulo, botones de acción y secciones personalizables en los lados izquierdo y derecho.

Este componente es útil cuando se necesita un encabezado consistente en varias páginas o secciones, que permita al usuario navegar hacia atrás, agregar elementos o mostrar información adicional en secciones personalizadas.

### Uso
`import { HeaderSection } from '@/components/HeaderSection';`
`import { IHeaderSection } from '@/types';`

`// Ejemplo de uso`
`const ExamplePage = () => {`
  `return (`
    `<HeaderSection`
      `title="Gestión de Usuarios"`
      `subtitle="Administra los usuarios del sistema"`
      `showBackButton={true}`
      `disableAddButton={false}`
      `labelAddButton="Agregar Usuario"`
      `hrefAddButton="/usuarios/nuevo"`
      `renderLeftSection={<CustomLeftComponent />}`
      `renderRightSection={<CustomRightComponent />}`
    `/>`
  `);`
`};`

### Props
* **title (string):** Título principal que se muestra en la sección del encabezado. 
  Predeterminado: 'Header Section'
* **subtitle (string):** Subtítulo que se muestra debajo del título principal.
  Predeterminado: 'Subtitle'
* **showBackButton (boolean):** Si es true, muestra un botón de retroceso que lleva al usuario a la página anterior.
  Predeterminado: false
* **disableAddButton (boolean)**: Si es true, deshabilita el botón de agregar nuevo elemento.
  Predeterminado: false
* **labelAddButton (string):** Etiqueta del botón de agregar nuevo elemento.
  Predeterminado: 'Create'
* **hrefAddButton (string):** URL de redirección del botón de agregar nuevo elemento.
  Predeterminado: '/'
* **renderLeftSection (React.ReactNode):** Componente o elementos adicionales que se muestran en la sección izquierda, al lado del título y subtítulo.
  Predeterminado: null
* **renderRightSection (React.ReactNode):** Componente o elementos adicionales que se muestran en la sección derecha, junto al botón de agregar nuevo 
  elemento.
  Predeterminado: null

### Comportamiento
* **Botón de Retroceso:** Si `showBackButton` es true, un botón de retroceso aparecerá en la parte izquierda del encabezado. Al hacer clic en este botón, se ejecutará router.back() para navegar a la página anterior.

* **Botón de Agregar**: Si `disableAddButton` es false, un botón para agregar un nuevo elemento aparecerá en la parte derecha del encabezado. Este botón redirigirá a la URL especificada en hrefAddButton y mostrará la etiqueta proporcionada en labelAddButton.

* **Secciones Personalizables**: Puedes agregar contenido adicional en las secciones izquierda (renderLeftSection) y derecha (renderRightSection), lo que te permite personalizar el encabezado según las necesidades específicas de tu página o sección.
