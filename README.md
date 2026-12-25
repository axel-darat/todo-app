# Todo App

Aplicación web sencilla para crear y gestionar tareas. Está basada en el patrón TodoMVC y permite mantener una lista de pendientes directamente desde el navegador.

Se realizó a través de un curso de Fernando Herrera

## Capturas

### Vista principal

![Lista de tareas pendientes](screenshots/todo-app.png)

### Tarea completada

![Ejemplo de una tarea completada](screenshots/todo-app-completada.png)

## ¿Qué hace?

- Permite agregar tareas escribiendo una descripción y pulsando **Enter**.
- Marca tareas como completadas o pendientes.
- Elimina tareas individuales.
- Elimina todas las tareas completadas de una vez.
- Filtra la lista entre **Todos**, **Pendientes** y **Completados**.
- Muestra la cantidad de tareas pendientes.
- Guarda las tareas y el filtro seleccionado en `localStorage`, por lo que se conservan al recargar la página.

Al iniciar la aplicación por primera vez se carga un conjunto inicial de ejemplo. Cuando existe un estado guardado en el navegador, este se recupera automáticamente.

## Tecnologías

- JavaScript (módulos ES)
- HTML y CSS
- [Vite](https://vitejs.dev/) para el entorno de desarrollo y la compilación
- `uuid` para generar identificadores únicos
- `localStorage` para persistir el estado

## Uso

### Requisitos

- Node.js y npm instalados.

### Instalación y ejecución

```bash
npm install
npm run dev
```

Luego abre la dirección que indique Vite en la terminal.

### Compilar para producción

```bash
npm run build
```

Los archivos compilados se generan en `dist/`.

### Vista previa de la compilación

```bash
npm run preview
```

## Organización del proyecto

```text
.
├── index.html
├── main.js
├── style.css
├── screenshots/
│   ├── todo-app.png
│   └── todo-app-completada.png
└── src/
    ├── store/
    │   └── todo.store.js       # Estado y operaciones sobre las tareas
    └── todos/
        ├── app.js              # Interfaz y controladores de eventos
        ├── app.html            # Plantilla de la aplicación
        ├── models/
        └── use-cases/          # Renderizado y creación de elementos HTML
```

## Funcionamiento general

`main.js` inicializa el almacén y monta la aplicación en la página. `todo.store.js` contiene el estado de las tareas y las operaciones de agregar, cambiar, eliminar y filtrar. Los módulos dentro de `src/todos/use-cases/` transforman ese estado en elementos HTML. Los eventos de la interfaz llaman a las operaciones del almacén y vuelven a renderizar la vista después de cada cambio.
