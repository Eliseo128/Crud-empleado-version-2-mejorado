# Crud-empleado-version-2-mejorado
Aplicación crud de empleados en python django. material para estudiantes, nivel principiante,
Perfecto Eliseo, vamos a desarrollar tu **CRUD de empleados en Django** paso a paso, con **estructura completa de proyecto**, explicación breve de cada procedimiento y explicación de cada línea importante de código para que sea útil como material didáctico para estudiantes principiantes.

---

## 1️⃣ Estructura general de carpetas y archivos

Cuando terminemos, tu proyecto tendrá esta forma:

```
Crud_operaciones/
│
├── backend_crud/
│   ├── backend_crud/
│   │   ├── __init__.py
│   │   ├── asgi.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   ├── app_empleado/
│   │   ├── migrations/
│   │   ├── templates/
│   │   │   ├── base.html
│   │   │   ├── header.html
│   │   │   ├── navbar.html
│   │   │   ├── footer.html
│   │   │   ├── inicio.html
│   │   │   ├── app_empleado/
│   │   │   │   ├── agregar_empleado.html
│   │   │   │   ├── actualizar_empleado.html
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   ├── manage.py
│
└── venv/  (entorno virtual)
```

---

## 2️⃣ Procedimiento desde cero

### **Paso 1 – Abrir la terminal de Windows (CMD)**

1. Presiona **Windows + R**.
2. Escribe `cmd` y presiona **Enter**.
3. Aparecerá la ventana de la terminal.

---

### **Paso 2 – Crear carpeta de trabajo**

En la terminal escribe:

```bash
mkdir Crud_operaciones
cd Crud_operaciones
```

💡 *`mkdir`* crea carpetas.
💡 *`cd`* cambia de carpeta.

---

### **Paso 3 – Abrir Visual Studio Code desde la terminal**

```bash
code .
```

💡 El `.` significa *abrir la carpeta actual*.
Si no funciona, instala el comando `code` desde VS Code (`Ctrl+Shift+P` → "Shell Command: Install 'code' command").

---

### **Paso 4 – Verificar Python**

```bash
python --version
```

Debe mostrar algo como:
`Python 3.12.x`

---

### **Paso 5 – Crear entorno virtual**

```bash
python -m venv venv
```

💡 Esto crea un entorno llamado `venv` para instalar dependencias sin afectar el sistema.

---

### **Paso 6 – Activar entorno virtual**

```bash
venv\Scripts\activate
```

💡 Verás `(venv)` al inicio de la línea en la terminal.

---

### **Paso 7 – Seleccionar intérprete de Python en VS Code**

1. En VS Code presiona **Ctrl+Shift+P**.
2. Escribe `Python: Select Interpreter`.
3. Elige el que dice `.venv`.

---

### **Paso 8 – Instalar Django**

```bash
pip install django
```

---

### **Paso 9 – Crear proyecto Django sin duplicar carpeta**

```bash
django-admin startproject backend_crud .
```

💡 El `.` evita que cree una carpeta extra.

---

### **Paso 10 – Ejecutar servidor Django**

```bash
python manage.py runserver
```

💡 Abre en el navegador:
`http://127.0.0.1:8000`

---

### **Paso 11 – Crear aplicación `app_empleado`**

```bash
python manage.py startapp app_empleado
```

---

### **Paso 12 – Modelo `models.py` de `app_empleado`**

```python
from django.db import models

class Empleado(models.Model):
    nombre = models.CharField(max_length=200)  # Nombre completo
    id_empleado = models.CharField(max_length=200)  # Código único
    telefono = models.CharField(max_length=10)  # Número de teléfono
    direccion = models.CharField(max_length=150)  # Dirección del empleado
    trabaja = models.BooleanField(default=True)  # Estado activo/inactivo
    departamento = models.CharField(max_length=200)  # Área de trabajo
    
    def __str__(self):
        return self.nombre  # Representación legible en el admin
```

---

### **Paso 13 – Migraciones**

```bash
python manage.py makemigrations
python manage.py migrate
```

---

### **Paso 14 – Configurar `settings.py`**

Dentro de `INSTALLED_APPS` agrega:

```python
'app_empleado',
```

Y configura las plantillas:

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        ...
    },
]
```

---

### **Paso 15 – Configurar `urls.py` de `backend_crud`**

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('app_empleado.urls')),
]
```

---

### **Paso 16 – `urls.py` de `app_empleado`**

```python
from django.urls import path
from . import views

urlpatterns = [
    path("inicio/", views.inicio_empleado, name='inicio'),
    path("agregar-empleado/", views.agregar_empleado, name='agregar_empleado'),
    path("borrar-empleado/<int:id_empleado>/", views.borrar_empleado, name='borrar_empleado'),
    path("actualizar-empleado/<int:id_empleado>/", views.actualizar_empleado, name='actualizar_empleado'),
    path("realizar-actualizacion-empleado/<int:id_empleado>/", views.realizar_actualizacion_empleado, name='realizar_actualizacion_empleado'),
]
```

---

### **Paso 17 – `views.py` de `app_empleado`**

```python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Empleado

# Página de inicio que lista empleados activos
def inicio_empleado(request):
    empleados = Empleado.objects.filter(trabaja=True)
    return render(request, 'inicio.html', {'empleados': empleados})

# Crear un nuevo empleado
def agregar_empleado(request):
    if request.method == 'POST':
        nombre = request.POST['nombre']
        id_empleado = request.POST['id_empleado']
        telefono = request.POST['telefono']
        direccion = request.POST['direccion']
        departamento = request.POST['departamento']
        trabaja = 'trabaja' in request.POST
        Empleado.objects.create(
            nombre=nombre,
            id_empleado=id_empleado,
            telefono=telefono,
            direccion=direccion,
            departamento=departamento,
            trabaja=trabaja
        )
        return redirect('inicio')
    return render(request, 'app_empleado/agregar_empleado.html')

# Borrar empleado
def borrar_empleado(request, id_empleado):
    empleado = get_object_or_404(Empleado, id_empleado=id_empleado)
    empleado.delete()
    return redirect('inicio')

# Formulario para actualizar empleado
def actualizar_empleado(request, id_empleado):
    empleado = get_object_or_404(Empleado, id_empleado=id_empleado)
    return render(request, 'app_empleado/actualizar_empleado.html', {'empleado': empleado})

# Guardar cambios en empleado
def realizar_actualizacion_empleado(request, id_empleado):
    empleado = get_object_or_404(Empleado, id_empleado=id_empleado)
    if request.method == 'POST':
        empleado.nombre = request.POST['nombre']
        empleado.telefono = request.POST['telefono']
        empleado.direccion = request.POST['direccion']
        empleado.departamento = request.POST['departamento']
        empleado.trabaja = 'trabaja' in request.POST
        empleado.save()
        return redirect('inicio')
    return render(request, 'app_empleado/actualizar_empleado.html', {'empleado': empleado})
```

---


