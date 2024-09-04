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


