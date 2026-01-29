# Sistema de Auditoria

El sistema registra automaticamente todas las operaciones CRUD en la tabla `auditlog_logentry`.

## Campos registrados

| Campo | Descripcion |
|-------|-------------|
| `actor_id` | ID del usuario que realizo la accion |
| `actor_email` | Email del usuario |
| `action` | Tipo de accion (0=CREATE, 1=UPDATE, 2=DELETE) |
| `timestamp` | Fecha y hora de la accion |
| `remote_addr` | IP del cliente |
| `changes` | Cambios realizados en formato JSON |
| `serialized_data` | Objeto completo serializado |

## Ejemplo de registro

```json
{
    "id": 1,
    "actor_id": 1,
    "actor_email": "admin@admin.com",
    "action": 1,
    "timestamp": "2026-01-29T16:55:12Z",
    "remote_addr": "127.0.0.1",
    "changes": {
        "price": ["1500.00", "1200.00"],
        "stock": ["10", "15"]
    },
    "serialized_data": {
        "id": 1,
        "name": "Laptop HP",
        "category": 1,
        "price": "1200.00",
        "stock": 15
    }
}
```

## Ver logs

Panel de administracion:
```
http://127.0.0.1:8000/admin/auditlog/logentry/
```

---

## Middlewares

Para que la auditoria funcione correctamente con JWT, se implementaron dos middlewares en `settings.py`:

```python
MIDDLEWARE = [
    # ... otros middlewares ...
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'store.middleware.JWTAuthenticationMiddleware',  # 1. Autentica JWT
    'auditlog.middleware.AuditlogMiddleware',        # 2. Captura contexto
    # ... otros middlewares ...
]
```

### 1. JWTAuthenticationMiddleware

**Ubicacion:** `store/middleware.py`

**Proposito:** Autenticar el token JWT antes de que auditlog capture el contexto.

**Problema que resuelve:**
- Django REST Framework autentica JWT en la capa de **vistas**
- AuditlogMiddleware captura el usuario en la capa de **middleware**
- Sin este middleware, auditlog veria `request.user` como anonimo

**Como funciona:**

```python
class JWTAuthenticationMiddleware:
    def __call__(self, request):
        try:
            auth = JWTAuthentication()
            auth_result = auth.authenticate(request)
            if auth_result:
                request.user, _ = auth_result  # Asigna el usuario
        except Exception:
            pass
        return self.get_response(request)
```

1. Lee el header `Authorization: Bearer <token>`
2. Decodifica y valida el JWT
3. Busca el usuario en la base de datos
4. Asigna `request.user = usuario`

### 2. AuditlogMiddleware

**Ubicacion:** `auditlog.middleware` (libreria django-auditlog)

**Proposito:** Capturar el contexto de la solicitud para los registros de auditoria.

**Que captura:**
- `actor`: Usuario autenticado (desde `request.user`)
- `remote_addr`: IP del cliente
- `actor_email`: Email del usuario
- `cid`: Correlation ID (si se envia en headers)

---

## Por que importa el orden

Los middlewares se ejecutan en **orden secuencial**:

```
Request entrante
      |
      v
[AuthenticationMiddleware]     # Django: sesiones
      |
      v
[JWTAuthenticationMiddleware]  # Nuestro: autentica JWT
      |                         request.user = Usuario(id=1)
      v
[AuditlogMiddleware]           # Auditlog: captura contexto
      |                         actor = Usuario(id=1)
      |                         remote_addr = "127.0.0.1"
      v
[Vista/ViewSet]                # Procesa la solicitud
      |
      v
[Guarda en BD]                 # auditlog registra con contexto
```

**Si el orden fuera incorrecto:**

```
[AuditlogMiddleware]           # Captura contexto
      |                         actor = None (aun no autenticado!)
      v
[JWTAuthenticationMiddleware]  # Autentica JWT
      |                         request.user = Usuario(id=1)
      v
[Vista]                        # El registro NO tendra actor
```

---

## Configuracion en models.py

Los modelos se registran para auditoria en `inventory/models.py`:

```python
from auditlog.registry import auditlog

auditlog.register(Product, serialize_data=True)
auditlog.register(Category, serialize_data=True)
```

**Opciones disponibles:**

| Opcion | Descripcion |
|--------|-------------|
| `serialize_data=True` | Guarda copia completa del objeto |
| `exclude_fields=['campo']` | Ignora campos especificos |
| `mask_fields=['password']` | Enmascara datos sensibles |
