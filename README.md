# LTask — Lista de pendientes

Aplicación sencilla de tareas creada con Nuxt 4 y Vue 3 para practicar componentes reutilizables, reactividad y comunicación mediante eventos.

## Funcionalidades

- Agregar una tarea con Enter o el botón Agregar.
- Evitar tareas vacías y recortar espacios al principio y al final.
- Eliminar tareas de la lista.

La lista se mantiene en memoria durante la sesión; este proyecto no utiliza una base de datos ni guarda las tareas al recargar.

## Estructura

- `pages/index.vue`: página principal y estado de las tareas.
- `componentes/TaskInput.vue`: formulario de entrada.
- `componentes/TaskList.vue`: listado de pendientes.
- `componentes/TaskItem.vue`: vista individual y eliminación.

## Ejecutar localmente

Requisitos: Node.js compatible con la versión de Nuxt del proyecto y npm.

Desde el directorio del repositorio:

```bash
npm ci
npm run dev
```

Abrir [http://localhost:3000](http://localhost:3000).

Para compilar y previsualizar localmente:

```bash
npm run build
npm run preview
```

Consulta la [documentación de Nuxt](https://nuxt.com/docs/getting-started/introduction) para conocer más sobre el framework y su [guía de despliegue](https://nuxt.com/docs/getting-started/deployment).

