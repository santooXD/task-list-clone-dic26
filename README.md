# Task List

Aplicación web sencilla para listar tareas. Está construida con Django y usa SQLite como base de datos.

## Requisitos

- Python
- PowerShell (los comandos siguientes están escritos para Windows)

Las dependencias y sus versiones están en `requirements.txt`.

## Instalación y ejecución

Desde la carpeta del proyecto, ejecuta:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Abre <http://127.0.0.1:8000/> para ver la lista de tareas.

## Uso

Las tareas tienen un título y se muestran en la página principal. Para agregarlas, crea un usuario administrador:

```powershell
python manage.py createsuperuser
```

Luego inicia sesión en <http://127.0.0.1:8000/admin/> y agrega tareas desde la sección **Tasks**.

## Estructura

- `django_base/`: configuración y rutas principales del proyecto.
- `tasks/`: modelo `Task`, vista de lista, rutas y configuración del administrador.
- `templates/tasks-list.html`: plantilla de la página principal.
- `manage.py`: comandos de administración de Django.
