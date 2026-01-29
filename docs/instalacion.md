# Instalacion

## Requisitos

- Python 3.10+
- pip

## Pasos

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd HISTORIAL_V2
```

### 2. Crear entorno virtual

```bash
python -m venv venv
```

### 3. Activar entorno virtual

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

### 4. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 5. Configurar variables de entorno

Copiar el archivo de ejemplo:
```bash
cp .env.example .env
```

Editar `.env` con tus valores:
```
SECRET_KEY=tu-clave-secreta-aqui
DEBUG=True
```

### 6. Aplicar migraciones

```bash
python manage.py migrate
```

### 7. Crear superusuario

```bash
python manage.py createsuperuser
```

### 8. Ejecutar servidor

```bash
python manage.py runserver
```

El servidor estara disponible en `http://127.0.0.1:8000/`
