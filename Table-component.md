
---

## Componente `DataTable`

Este `DataTable` está compuesto por varios módulos reutilizables diseñados para gestionar y mostrar datos en una tabla de manera eficiente en una aplicación de React. Utiliza la biblioteca `@tanstack/react-table` para gestionar la tabla y otras bibliotecas como `@radix-ui/react-icons` y componentes personalizados para crear una interfaz rica y funcional.

### Instalación

```bash
npx shadcn@latest add table
```

```bash
npm install @tanstack/react-table
```

### Módulos y Componentes

1. **DataTableColumnHeader**
   - **Descripción**: Este componente renderiza la cabecera de una columna en la tabla. Si la columna es sortable (se puede ordenar), muestra un icono que indica el estado de la ordenación (ascendente, descendente o no ordenado).
   - **Props**:
     - `column`: Instancia de `Column` de `@tanstack/react-table`, representa la columna de datos.
     - `title`: Título de la columna que se muestra en la cabecera.
     - `className`: Clase adicional para estilos personalizados.
   - **Tipo**: `DataTableColumnHeaderProps<TData, TValue>` donde `TData` y `TValue` son genéricos.

2. **DataTableFacetedFilter**
   - **Descripción**: Componente que permite filtrar los datos en la tabla basándose en valores facetados. Ofrece un popover con opciones para seleccionar múltiples valores que se usan para filtrar la columna correspondiente.
   - **Props**:
     - `column`: Instancia de `Column` de `@tanstack/react-table` (opcional), para gestionar los valores filtrados.
     - `title`: Título del filtro.
     - `options`: Array de opciones con etiquetas, valores, e íconos opcionales para mostrar en el popover.
   - **Tipo**: `DataTableFacetedFilterProps<TData, TValue>`.

3. **DataTablePagination**
   - **Descripción**: Este componente maneja la paginación de la tabla, permitiendo a los usuarios seleccionar el número de filas por página y navegar entre páginas.
   - **Props**:
     - `table`: Instancia de `Table` de `@tanstack/react-table`, que maneja la lógica de paginación.
   - **Tipo**: `DataTablePaginationProps<TData>`.

4. **DataTableRowActions**
   - **Descripción**: Componente para mostrar un menú de acciones en cada fila de la tabla. Permite editar, copiar, marcar como favorito, y eliminar una fila.
   - **Props**:
     - `row`: Instancia de `Row` de `@tanstack/react-table`, que representa la fila en la tabla.
   - **Tipo**: `DataTableRowActionsProps<TData>`.

5. **DataTableToolbar**
   - **Descripción**: Barra de herramientas que ofrece opciones para filtrar por estatus, prioridad, y realizar búsquedas dentro de la tabla. Integra los filtros faceteados y otras opciones de visualización de columnas.
   - **Props**:
     - `table`: Instancia de `Table` de `@tanstack/react-table`.
     - `statusOptions`: Opciones para filtrar por estatus.
     - `priorityOptions`: Opciones para filtrar por prioridad.
     - `hasPriority`, `hasStatus`, `hasColumnFilters`, `hasSearch`: Banderas booleanas para habilitar o deshabilitar cada funcionalidad.
   - **Tipo**: `DataTableToolbarProps<TData>`.
  
6. **DataTableViewOptions**
   - **Descripción**: Selector que ofrece la opción para ver u ocultar la visualización de columnas.
   - **Props**:
     - `table`: Instancia de `Table` de `@tanstack/react-table`.

   - **Tipo**: `DataTableToolbarProps<TData>`.

### Estructura del Componente Table

Aquí te muestro un ejemplo básico de cómo podrías usar estos componentes en una página:

```tsx
imports ...

//! props table

interface DataTableProps<TData, TValue> {
  columns: ColumnDef<TData, TValue>[];
  data: TData[];
  hasPagination?: boolean;
  hasToolbar?: boolean;
  statusOptions?: IStatusOption[] | undefined;
  priorityOptions?: IPriorityOption[] | undefined;
  hasColumnFilters?: boolean;
  hasSearch?: boolean;
}

//! propiedades

export function DataTable<TData, TValue>({
  columns,
  data,
  hasPagination = true,
  hasToolbar = true,
  statusOptions = [],
  priorityOptions = [],
  hasColumnFilters = true,
  hasSearch = true,
}: DataTableProps<TData, TValue>) {

//! Estados internos

  const [rowSelection, setRowSelection] = React.useState({});
  const [columnVisibility, setColumnVisibility] =
    React.useState<VisibilityState>({});
  const [columnFilters, setColumnFilters] = React.useState<ColumnFiltersState>(
    []
  );
  const [sorting, setSorting] = React.useState<SortingState>([]);
 
//! Configuración de la Tabla
  
const table = useReactTable({
    data,
    columns,
    state: {
      sorting,
      columnVisibility,
      rowSelection,
      columnFilters,
    },
    enableRowSelection: true,
    onRowSelectionChange: setRowSelection,
    onSortingChange: setSorting,
    onColumnFiltersChange: setColumnFilters,
    onColumnVisibilityChange: setColumnVisibility,
    getCoreRowModel: getCoreRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFacetedRowModel: getFacetedRowModel(),
    getFacetedUniqueValues: getFacetedUniqueValues(),
  });

//! Renderizado del Componente

return (
    <div className="space-y-4">
      {hasToolbar && (
        <DataTableToolbar
          table={table}
          statusOptions={statusOptions}
          priorityOptions={priorityOptions}
          hasPriority={priorityOptions.length > 0}
          hasStatus={statusOptions.length > 0}
          hasColumnFilters={hasColumnFilters}
          hasSearch={hasSearch}
        />
      )}
      <div className="rounded-md border">
        <Table>
          <TableHeader>
            {table.getHeaderGroups().map((headerGroup) => (
              <TableRow key={headerGroup.id}>
                {headerGroup.headers.map((header) => {
                  return (
                    <TableHead key={header.id} colSpan={header.colSpan}>
                      {header.isPlaceholder
                        ? null
                        : flexRender(
                            header.column.columnDef.header,
                            header.getContext()
                          )}
                    </TableHead>
                  );
                })}
              </TableRow>
            ))}
          </TableHeader>
          <TableBody>
            {table.getRowModel().rows?.length ? (
              table.getRowModel().rows.map((row) => (
                <TableRow
                  key={row.id}
                  data-state={row.getIsSelected() && "selected"}
                >
                  {row.getVisibleCells().map((cell) => (
                    <TableCell key={cell.id}>
                      {flexRender(
                        cell.column.columnDef.cell,
                        cell.getContext()
                      )}
                    </TableCell>
                  ))}
                </TableRow>
              ))
            ) : (
              <TableRow>
                <TableCell
                  colSpan={columns.length}
                  className="h-24 text-center"
                >
                  No results.
                </TableCell>
              </TableRow>
            )}
          </TableBody>
        </Table>
      </div>
      {hasPagination && <DataTablePagination table={table} />}
    </div>
  );
}
```

Este componente de React, llamado `DataTable`, es una tabla dinámica y configurable que utiliza la librería `@tanstack/react-table` para gestionar la lógica interna de la tabla, incluyendo la clasificación, filtrado, selección, y paginación de datos. A continuación, te explico a detalle cada parte del código:

### Importaciones
- **React**: Se importa React para poder usar sus hooks y componentes.
- **@tanstack/react-table**: Esta librería proporciona un conjunto de utilidades para crear y gestionar tablas en React de manera eficiente y flexible. Algunas funciones y hooks clave que se utilizan incluyen `useReactTable`, `getCoreRowModel`, y `getSortedRowModel`.
- **Componentes de UI personalizados**: Se importan varios componentes de una biblioteca personalizada, como `Table`, `TableBody`, `TableCell`, etc., que probablemente están construidos utilizando una combinación de HTML y Tailwind CSS para el estilo.
- **Componentes adicionales**: `DataTableToolbar` y `DataTablePagination` son componentes personalizados que manejan la barra de herramientas de la tabla (para acciones como la búsqueda y el filtrado) y la paginación, respectivamente.

### Propiedades del Componente (`DataTableProps`)
El componente `DataTable` acepta varias props genéricas:

- **columns**: Un array de definiciones de columnas que especifican cómo se deben renderizar las columnas, incluyendo el contenido de las celdas y los encabezados.
- **data**: Un array de objetos que contiene los datos que se mostrarán en la tabla.
- **hasPagination**: Un booleano que indica si la tabla debe mostrar la paginación (por defecto es `true`).
- **hasToolbar**: Un booleano que indica si la tabla debe mostrar una barra de herramientas en la parte superior (por defecto es `true`).
- **statusOptions y priorityOptions**: Arrays de opciones para filtros personalizados, como estado y prioridad.
- **hasColumnFilters y hasSearch**: Booleanos que indican si la tabla debe soportar el filtrado de columnas y la búsqueda (por defecto es `true`).

### Estados Internos
El componente maneja varios estados internos para gestionar la lógica de la tabla:

- **rowSelection**: Maneja qué filas están seleccionadas.
- **columnVisibility**: Controla la visibilidad de las columnas.
- **columnFilters**: Almacena los filtros aplicados a las columnas.
- **sorting**: Define el estado de ordenación de las columnas.

### Configuración de la Tabla con `useReactTable`
El hook `useReactTable` se utiliza para inicializar la tabla y aplicar la configuración que controla su comportamiento:

- **data y columns**: Son los datos y las columnas que se pasan como props.
- **state**: Se utiliza para pasar los estados internos de la tabla como la ordenación, la visibilidad de columnas, la selección de filas, y los filtros.
- **enableRowSelection**: Habilita la selección de filas.
- **Callbacks**: Los callbacks como `onRowSelectionChange`, `onSortingChange`, etc., se utilizan para actualizar los estados correspondientes cuando ocurren cambios.
- **Modelos de fila**: Funciones como `getCoreRowModel`, `getSortedRowModel`, etc., se utilizan para obtener los modelos de filas según diferentes criterios (por ejemplo, filas filtradas o ordenadas).

### Renderizado del Componente
El componente renderiza la tabla utilizando los componentes personalizados de UI:

1. **Barra de Herramientas (`DataTableToolbar`)**: Si `hasToolbar` es `true`, se muestra una barra de herramientas en la parte superior, la cual puede incluir opciones de filtro y búsqueda.

2. **Tabla**:
   - **Encabezados (`TableHeader`)**: Se renderizan los encabezados de las columnas, iterando sobre los grupos de encabezados que el `table` genera.
   - **Cuerpo (`TableBody`)**: Se renderizan las filas de la tabla, iterando sobre las filas visibles generadas por `table`. Cada celda se renderiza utilizando la función `flexRender` para mostrar el contenido de la celda según su definición.
   - **Mensaje de "No resultados"**: Si no hay filas para mostrar, se renderiza una fila que indica que no hay resultados.

3. **Paginación (`DataTablePagination`)**: Si `hasPagination` es `true`, se incluye la paginación al final de la tabla para navegar entre páginas de datos.

### Uso

  - **Columna**:
  
  ```tsx
"use client";

import { ColumnDef } from "@tanstack/react-table";

import { DataTableSections } from "@/modules/core";
import { Task } from "@/utils/data/schema";

const { DataTableRowActions } = DataTableSections;

export const columns: ColumnDef<Task>[] = [
	  {
	    accessorKey: "id",
	    header: "Task ID",
	  },
	  {
	    accessorKey: "title",
	    header: "Title",
	  },
	  {
	    accessorKey: "status",
	    header: "Status",
	  },
	  {
	    accessorKey: "priority",
	    header: "Priority",
	  },
	  {
	    id: "actions",
	    cell: ({ row }) => <DataTableRowActions row={row} />,
	  },
];

```

- **Table Page**:
```tsx
import path from "path";
import { z } from "zod";
import { promises as fs } from "fs";
import { DataTable } from "@/modules/core";
import { columns } from "./column/columns";
import { taskSchema } from "@/utils/data/schema";

// Simulate a database read for tasks.
async function getTasks() {
  const data = await fs.readFile(
    path.join(process.cwd(), "src/utils/data/tasks.json")
  );

  const tasks = JSON.parse(data.toString());

  return z.array(taskSchema).parse(tasks);
}

export default async function DemoPage() {
  const tasks = await getTasks();
  return (
    <div className="container mx-auto py-10">
      <DataTable
        columns={columns}
        data={tasks}
        hasColumnFilters={false}
        hasPagination={false}
        hasSearch={false}
      />
    </div>
  );
}

```
- **Data**:

```tsx
[
    {
        "id": "TASK-8782",
        "title": "You can't compress the program without quantifying the open-source SSD pixel!",
        "status": "in progress",
        "label": "documentation",
        "priority": "medium"
    },
    {
        "id": "TASK-7878",
        "title": "Try to calculate the EXE feed, maybe it will index the multi-byte pixel!",
        "status": "backlog",
        "label": "documentation",
        "priority": "medium"
    },
    {
        "id": "TASK-7839",
        "title": "We need to bypass the neural TCP card!",
        "status": "todo",
        "label": "bug",
        "priority": "high"
    },
    {
        "id": "TASK-5562",
        "title": "The SAS interface is down, bypass the open-source pixel so we can back up the PNG bandwidth!",
        "status": "backlog",
        "label": "feature",
        "priority": "medium"
    },
    {
        "id": "TASK-8686",
        "title": "I'll parse the wireless SSL protocol, that should driver the API panel!",
        "status": "canceled",
        "label": "feature",
        "priority": "medium"
    },
    {
        "id": "TASK-1280",
        "title": "Use the digital TLS panel, then you can transmit the haptic system!",
        "status": "done",
        "label": "bug",
        "priority": "high"
    },
    {
        "id": "TASK-7262",
        "title": "The UTF8 application is down, parse the neural bandwidth so we can back up the PNG firewall!",
        "status": "done",
        "label": "feature",
        "priority": "high"
    },
]

```


### Documentación de referencia

* [Shadcn table component](https://ui.shadcn.com/docs/components/table)
* [Shadcn data table component](https://ui.shadcn.com/docs/components/data-table)
* [Tanstack table](https://tanstack.com/table/v8)
