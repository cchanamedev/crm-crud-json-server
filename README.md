# 👥 CRM - Gestión de Clientes

Aplicación web desarrollada con **HTML5, CSS3, Tailwind CSS y JavaScript** que permite administrar la información de clientes mediante operaciones CRUD (Crear, Leer, Actualizar y Eliminar).

El proyecto utiliza **JSON Server** para simular una API REST, permitiendo almacenar y gestionar los registros de clientes desde un archivo JSON.

Este proyecto forma parte de mi aprendizaje de JavaScript y está enfocado en reforzar el consumo de APIs REST, la programación asíncrona con `async/await` y la organización del código mediante módulos de JavaScript.

## 📸 Vista previa

![Vista previa del CRM - Gestión de Clientes](./img/preview.png)

## ✨ Funcionalidades

- **Listado de clientes:** muestra los clientes registrados, incluyendo nombre, correo electrónico, teléfono y empresa.
- **Registro de clientes:** permite agregar nuevos clientes mediante un formulario.
- **Edición de clientes:** permite consultar y modificar la información de un cliente existente.
- **Eliminación de clientes:** permite eliminar registros mediante una confirmación previa.
- **Validación de formularios:** verifica que todos los campos sean completados antes de registrar o actualizar un cliente.
- **Mensajes de alerta:** muestra mensajes temporales cuando existen campos obligatorios sin completar.
- **Persistencia de datos:** almacena los registros en el archivo `db.json` mediante JSON Server.
- **Navegación entre vistas:** cuenta con páginas independientes para listar, registrar y editar clientes.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura de las páginas y formularios.
- **CSS3:** estilos personalizados.
- **Tailwind CSS:** diseño visual y adaptación a diferentes dispositivos.
- **JavaScript (ES6+):** lógica de la aplicación y manipulación del DOM.
- **Fetch API:** comunicación con la API REST.
- **JSON Server:** simulación de un servidor REST utilizando un archivo JSON.
- **Git y GitHub:** control de versiones y publicación del proyecto.

## 🧠 Conceptos de JavaScript aplicados

- Manipulación del DOM.
- Gestión de eventos con `addEventListener`.
- Programación asíncrona con `async/await`.
- Consumo de APIs mediante Fetch API.
- Métodos HTTP: `GET`, `POST`, `PUT` y `DELETE`.
- Procesamiento de respuestas JSON.
- Módulos de JavaScript mediante `import` y `export`.
- Funciones flecha.
- Desestructuración de objetos.
- Template literals.
- Métodos de objetos y arreglos:
  - `Object.values()`
  - `every()`
  - `forEach()`
- Manipulación de atributos y clases CSS.
- Obtención de parámetros URL mediante `URLSearchParams`.
- Validación de formularios.
- Delegación de eventos.
- Creación dinámica de elementos HTML.
- Manejo de errores con `try...catch`.
- Temporizadores mediante `setTimeout()`.

## 🌐 API REST con JSON Server

El proyecto utiliza **JSON Server** para simular una API REST a partir del archivo `db.json`.

### Endpoint principal

```text
http://localhost:4000/clientes
```

### Operaciones CRUD implementadas

| Método HTTP | Endpoint | Funcionalidad |
|---|---|---|
| GET | `/clientes` | Obtener todos los clientes. |
| GET | `/clientes/:id` | Obtener un cliente por su identificador. |
| POST | `/clientes` | Registrar un nuevo cliente. |
| PUT | `/clientes/:id` | Actualizar los datos de un cliente. |
| DELETE | `/clientes/:id` | Eliminar un cliente. |

### Estructura de los registros

Cada cliente contiene los siguientes campos:

| Campo | Descripción |
|---|---|
| `id` | Identificador único del cliente. |
| `nombre` | Nombre del cliente. |
| `email` | Correo electrónico. |
| `telefono` | Número de teléfono. |
| `empresa` | Empresa a la que pertenece. |

## ⚙️ Instalación y ejecución

### Requisitos

- Node.js y npm instalados.
- Navegador web actualizado.
- Visual Studio Code (recomendado).
- Extensión Live Server (recomendada).

### 1. Clonar el repositorio

```bash
git clone https://github.com/cchanamedev/crm-crud-json-server.git
```

### 2. Acceder a la carpeta del proyecto

```bash
cd crm-crud-json-server
```

### 3. Iniciar JSON Server

Ejecuta el siguiente comando en la terminal:

```bash
npx json-server db.json --port 4000
```

Este comando inicia el servidor REST utilizando el archivo `db.json`.

La API estará disponible en:

```text
http://localhost:4000/clientes
```

Si es la primera ejecución, `npx` puede solicitar autorización para descargar JSON Server.

### 4. Ejecutar la aplicación

Abre el proyecto en Visual Studio Code y ejecuta `index.html` utilizando Live Server.

Mantén abierta la terminal donde se está ejecutando JSON Server mientras utilizas el CRM.

## 📂 Estructura del proyecto

```text
crm-crud-json-server/
├── css/
│   └── tailwind.min.css
├── img/
│   └── preview.png
├── js/
│   ├── API.js
│   ├── app.js
│   ├── editarcliente.js
│   ├── funciones.js
│   └── nuevocliente.js
├── db.json
├── index.html
├── nuevo-cliente.html
├── editar-cliente.html
├── .gitignore
└── README.md
```

## 📌 Aprendizajes

Este proyecto me permitió comprender cómo implementar las operaciones CRUD mediante solicitudes HTTP y cómo consumir una API REST utilizando Fetch API y `async/await`.

También reforcé el uso de módulos de JavaScript para separar las responsabilidades del código, la validación de formularios, la manipulación dinámica del DOM y el manejo de parámetros en las URLs.

Finalmente, aprendí a utilizar JSON Server para simular un backend y gestionar información almacenada en un archivo JSON.

## 👨‍💻 Autor

Proyecto desarrollado como parte de mi proceso de aprendizaje y formación en JavaScript y desarrollo web.

**Cristhian Chanamé**  
Estudiante de Ingeniería de Software.