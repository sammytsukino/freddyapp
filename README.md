# FreddyApp

Pequeña aplicación Django para gestionar animatrónicos y fiestas (proyecto de ejemplo).

Breve descripción
- Proyecto con autenticación (registro/login) y CRUD para animatrónicos. Usa plantillas Django y una base de datos SQLite por defecto.

Estructura principal
- `freddyproject/`: configuración del proyecto Django (settings, urls, wsgi/asgi).
- `freddyapp/`: aplicación principal con modelos, vistas, formularios y plantillas.
- `db.sqlite3`: base de datos SQLite (archivo local para desarrollo).

Requisitos
- Python 3.8+ (recomendado). 
- Dependencias en `requirements.txt`.

Instalación y ejecución (rápido)
1. Crear y activar un entorno virtual (desde la raíz del proyecto):

```bash
python -m venv .venv
source .venv/Scripts/activate
```

2. Instalar dependencias:

```bash
pip install -r requirements.txt
```

3. Aplicar migraciones y (opcional) crear superusuario:

```bash
python manage.py migrate
python manage.py createsuperuser
```

4. Ejecutar servidor de desarrollo:

```bash
python manage.py runserver
```

Acceder
- Abrir `http://127.0.0.1:8000/` en el navegador. Encontrarás páginas para registrar/entrar y gestionar animatrónicos.

