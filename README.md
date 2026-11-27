
# 📅 ChronoFlow

## Descripción del proyecto

ChronoFlow es una aplicación de escritorio desarrollada en Python que tiene como objetivo facilitar la organización del tiempo, las actividades personales y las tareas académicas.

La aplicación permite administrar eventos mediante un calendario interactivo, organizar horarios, establecer prioridades y recibir notificaciones. También incorpora integraciones con Google Classroom y Gemini para facilitar la productividad del usuario.

## 🚀 Características principales

- Calendario con vista mensual, semanal y anual.
- Creación, edición y eliminación de eventos.
- Organización de actividades por categorías.
- Administración de horarios.
- Eventos con diferentes colores y prioridades.
- Notificaciones de actividades.
- Visualización de estadísticas.
- Personalización mediante tema claro y oscuro.
- Integración con Google Classroom.
- Asistencia de inteligencia artificial mediante Gemini.
- Almacenamiento local de información en archivos JSON.

## 🛠️ Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje principal |
| Tkinter | Interfaz gráfica |
| JSON | Almacenamiento de información |
| Google Classroom API | Sincronización de tareas académicas |
| Gemini API | Asistencia de inteligencia artificial |
| Requests | Solicitudes HTTP |
| Plyer | Notificaciones de escritorio |
| GitHub | Control de versiones |


## 📁 Estructura del Repositorio

```text
ChronoFlow/
├── app.py                  # Aplicación principal del Back-end (Flask)
├── models.py               # Modelos de base de datos (Usuario, Evento, Horario)
├── requirements.txt        # Dependencias necesarias para producción
├── .env.example            # Plantilla de variables de entorno
├── templates/              # Vistas HTML (Front-end)
│   ├── login.html
│   ├── register.html
│   └── index.html
├── static/                 # Recursos estáticos
│   ├── css/style.css
│   └── js/app.js
├── docs/                   # Documentación del proyecto
│   ├── Reporte_ChronoFlow.pdf
│   └── Presentacion_ChronoFlow.pdf
└── README.md               # Documentación y guía de despliegue

```

## 📋 Requisitos

- Python 3 instalado.
- Administrador de paquetes pip.
- Visual Studio Code (opcional).
- Conexión a Internet para utilizar las APIs.

## 📥 Instalación

1. Descargar o clonar el repositorio.
2. Guardar el archivo Proyecto base con el nombre ChronoFlow.py.
3. Abrir una terminal en la carpeta del proyecto.
4. Instalar las dependencias necesarias:

```bash
python -m pip install requests google-auth google-auth-oauthlib google-api-python-client plyer
```

## ▶️ Ejecución

Para iniciar la aplicación, ejecutar:

```bash
python ChronoFlow.py
```

Se abrirá automáticamente la interfaz gráfica de ChronoFlow.

## 📖 Manual de uso

1. Seleccionar una fecha en el calendario.
2. Presionar el botón Agregar.
3. Introducir el título, fecha, hora y descripción del evento.
4. Seleccionar una categoría, color y prioridad.
5. Guardar el evento.
6. Consultar las actividades desde las diferentes vistas del menú.

## 🤖 Integraciones externas

### Google Classroom

Permite sincronizar actividades académicas mediante la API de Google Classroom. Para utilizar esta función es necesario configurar las credenciales correspondientes y autorizar el acceso a la cuenta de Google.

### Gemini

Permite obtener recomendaciones y estimaciones de tiempo para realizar actividades mediante inteligencia artificial. Esta función requiere una API Key de Gemini.

Las credenciales y claves de acceso no deben publicarse en el repositorio.

## 🎯 Objetivo

Desarrollar una herramienta que permita mejorar la organización personal y académica, aplicando conocimientos de programación, interfaces gráficas, almacenamiento de información e integración de servicios externos.

## 👥 Desarrolladores

Proyecto desarrollado por estudiantes de Ingeniería en Computación.

Luis Delgado
Emiliano Rodriguez
Samuel Sotelo

## 📚 Materia

Programación para Internet.

## 📆 Año

2026.
# ProyectoInternet
