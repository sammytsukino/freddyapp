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

3. Aplicar migraciones y crear superusuario:

```bash
python manage.py migrate
python manage.py createsuperuser
```

4. Configurar grupos y permisos en el admin de Django:
   - Acceder a `http://127.0.0.1:8000/admin/` con el superusuario
   - Ir a "Authentication and Authorization" → "Groups"
   - Crear los siguientes grupos con sus permisos:
     * **Client**: con permiso para ver Animatronic (`view_animatronic`). Los usuarios que se registren tendrán este grupo por defecto.
     * **Staff**: con todos los permisos para Animatronic (`add_animatronic`, `change_animatronic`, `delete_animatronic`, `view_animatronic`).

5. Ejecutar servidor de desarrollo:

```bash
python manage.py runserver
```

Acceder
- Abrir `http://127.0.0.1:8000/` en el navegador. Encontrarás páginas para registrar/entrar y gestionar animatrónicos.

