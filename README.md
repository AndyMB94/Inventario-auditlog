# Inventory API

API REST para gestion de inventario con auditoria centralizada.

## Tecnologias

- Django 5.2
- Django REST Framework
- JWT (SimpleJWT)
- django-auditlog

## Inicio rapido

```bash
# Clonar e instalar
git clone <url>
cd HISTORIAL_V2
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt

# Configurar
cp .env.example .env
python manage.py migrate
python manage.py createsuperuser

# Ejecutar
python manage.py runserver
```

## Endpoints principales

| Metodo | URL | Descripcion |
|--------|-----|-------------|
| POST | `/api/token/` | Obtener JWT |
| GET/POST | `/api/categories/` | Listar/Crear categorias |
| GET/POST | `/api/products/` | Listar/Crear productos |

## Documentacion

- [Instalacion](docs/instalacion.md)
- [API Endpoints](docs/api.md)
- [Sistema de Auditoria](docs/auditoria.md)

## Estructura

```
HISTORIAL_V2/
├── store/              # Proyecto Django
├── inventory/          # App de inventario
├── docs/               # Documentacion
├── .env.example        # Variables de entorno ejemplo
└── requirements.txt
```

## Licencia

MIT
