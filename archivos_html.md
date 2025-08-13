Perfecto Eliseo, seguimos con la **parte visual**:
Vamos a crear **todas las plantillas HTML** con Bootstrap, colores suaves y comentarios, para que sea totalmente funcional y fácil de entender para estudiantes.

---

## 1️⃣ Crear carpeta `templates`

Dentro de `app_empleado` crea la carpeta:

```
app_empleado/templates/
```

---

## 2️⃣ Archivos base y componentes

### **📄 base.html**

Archivo principal que carga Bootstrap y organiza el layout.

```html
{% load static %}
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Sistema Empleados{% endblock %}</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

    <!-- Encabezado -->
    {% include 'header.html' %}

    <!-- Barra de navegación -->
    {% include 'navbar.html' %}

    <!-- Contenido dinámico -->
    <div class="container mt-4">
        {% block content %}{% endblock %}
    </div>

    <!-- Pie de página -->
    {% include 'footer.html' %}

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

### **📄 header.html**

```html
<header class="bg-primary text-white text-center py-3">
    <h1>Sistema de Administración de Empleados</h1>
</header>
```

---

### **📄 navbar.html**

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
        <a class="navbar-brand" href="{% url 'inicio' %}">Inicio</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="menu">
            <ul class="navbar-nav me-auto">
                <li class="nav-item">
                    <a class="nav-link" href="{% url 'agregar_empleado' %}">Agregar Empleado</a>
                </li>
            </ul>
            <a class="btn btn-outline-light" href="/admin/">Admin</a>
        </div>
    </div>
</nav>
```

---

### **📄 footer.html**

```html
<footer class="bg-secondary text-white text-center py-3 mt-4">
    <p>&copy; {{ now|date:"Y" }} - Creado por Ing. Eliseo Nava, CBTis 128</p>
</footer>
```

---

## 3️⃣ Página principal (listar empleados)

### **📄 inicio.html**

```html
{% extends 'base.html' %}
{% block title %}Inicio - Empleados{% endblock %}

{% block content %}
<h2 class="text-center mb-4">Lista de Empleados Activos</h2>

<table class="table table-hover table-bordered bg-white">
    <thead class="table-primary">
        <tr>
            <th>Nombre</th>
            <th>ID</th>
            <th>Teléfono</th>
            <th>Dirección</th>
            <th>Departamento</th>
            <th>Acciones</th>
        </tr>
    </thead>
    <tbody>
        {% for empleado in empleados %}
        <tr>
            <td>{{ empleado.nombre }}</td>
            <td>{{ empleado.id_empleado }}</td>
            <td>{{ empleado.telefono }}</td>
            <td>{{ empleado.direccion }}</td>
            <td>{{ empleado.departamento }}</td>
            <td>
                <a href="{% url 'actualizar_empleado' empleado.id_empleado %}" class="btn btn-warning btn-sm">Editar</a>
                <a href="{% url 'borrar_empleado' empleado.id_empleado %}" class="btn btn-danger btn-sm"
                   onclick="return confirm('¿Seguro que deseas eliminar este empleado?')">Borrar</a>
            </td>
        </tr>
        {% empty %}
        <tr>
            <td colspan="6" class="text-center text-muted">No hay empleados registrados</td>
        </tr>
        {% endfor %}
    </tbody>
</table>
{% endblock %}
```

---

## 4️⃣ Formularios

### **📄 agregar\_empleado.html**

```html
{% extends 'base.html' %}
{% block title %}Agregar Empleado{% endblock %}

{% block content %}
<h2 class="text-center mb-4">Agregar Nuevo Empleado</h2>

<form method="POST" class="bg-white p-4 rounded shadow">
    {% csrf_token %}
    <div class="mb-3">
        <label class="form-label">Nombre:</label>
        <input type="text" name="nombre" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">ID Empleado:</label>
        <input type="text" name="id_empleado" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">Teléfono:</label>
        <input type="text" name="telefono" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">Dirección:</label>
        <input type="text" name="direccion" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">Departamento:</label>
        <input type="text" name="departamento" class="form-control">
    </div>
    <div class="form-check mb-3">
        <input class="form-check-input" type="checkbox" name="trabaja" checked>
        <label class="form-check-label">Trabaja actualmente</label>
    </div>
    <button type="submit" class="btn btn-success">Guardar</button>
    <a href="{% url 'inicio' %}" class="btn btn-secondary">Cancelar</a>
</form>
{% endblock %}
```

---

### **📄 actualizar\_empleado.html**

```html
{% extends 'base.html' %}
{% block title %}Actualizar Empleado{% endblock %}

{% block content %}
<h2 class="text-center mb-4">Actualizar Empleado</h2>

<form method="POST" class="bg-white p-4 rounded shadow">
    {% csrf_token %}
    <div class="mb-3">
        <label class="form-label">Nombre:</label>
        <input type="text" name="nombre" value="{{ empleado.nombre }}" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">Teléfono:</label>
        <input type="text" name="telefono" value="{{ empleado.telefono }}" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">Dirección:</label>
        <input type="text" name="direccion" value="{{ empleado.direccion }}" class="form-control">
    </div>
    <div class="mb-3">
        <label class="form-label">Departamento:</label>
        <input type="text" name="departamento" value="{{ empleado.departamento }}" class="form-control">
    </div>
    <div class="form-check mb-3">
        <input class="form-check-input" type="checkbox" name="trabaja" {% if empleado.trabaja %}checked{% endif %}>
        <label class="form-check-label">Trabaja actualmente</label>
    </div>
    <button type="submit" formaction="{% url 'realizar_actualizacion_empleado' empleado.id_empleado %}" class="btn btn-primary">Actualizar</button>
    <a href="{% url 'inicio' %}" class="btn btn-secondary">Cancelar</a>
</form>
{% endblock %}
```

---

## 5️⃣ Ejecutar el servidor

Después de guardar todos los archivos:

```bash
python manage.py runserver
```

Visita:
`http://127.0.0.1:8000/inicio/`

---

Si quieres, en el siguiente paso te puedo **agregar capturas y un diagrama visual del CRUD** para que los estudiantes vean la arquitectura completa.
¿Quieres que prepare también ese material visual para complementar la explicación?
