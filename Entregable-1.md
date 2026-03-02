# AutoShop Pro — Wiki del Proyecto

## Página 1: Estructura de Carpetas

### Justificación Arquitectónica

```
AutoShop-Pro/
├── autoshop/                   # Proyecto Django (configuración global)
│   ├── settings.py             # Configuración: apps, BD, DRF
│   ├── urls.py                 # URL raíz: delega a cada app
│   └── wsgi.py / asgi.py
│
├── workorders/                 # App principal: órdenes de trabajo
│   ├── models.py               # Capa de DOMINIO: entidades con validaciones
│   ├── views.py                # Capa de PRESENTACIÓN: vistas HTML (SSR)
│   ├── api_views.py            # Capa de PRESENTACIÓN: vistas DRF (API REST)
│   ├── serializers.py          # Validación de SINTAXIS (DRF Serializers)
│   ├── urls.py                 # Rutas HTML + API en un solo archivo
│   ├── admin.py                # Panel de administración Django
│   │
│   ├── services/               # Capa de APLICACIÓN (Service Layer)
│   │   └── services.py         # Orquestación de lógica de negocio
│   │
│   ├── domain/                 # Capa de DOMINIO: patrones de diseño
│   │   └── work_order_builder.py  # Builder (Fluent Interface)
│   │
│   ├── infra/                  # Capa de INFRAESTRUCTURA: dependencias externas
│   │   ├── predictor_factory.py    # Factory #1: predicciones (Mock/Real)
│   │   └── notificacion_factory.py # Factory #2: notificaciones (Consola/Email)
│   │
│   ├── templates/workorders/   # Templates HTML (SSR)
│   └── migrations/             # Migraciones de base de datos
│
├── manage.py
└── requirements.txt
```

### ¿Por qué esta estructura?

| Principio | Cómo se aplica |
|-----------|---------------|
| **Separación de capas** | `views.py` / `api_views.py` (Presentación) → `services/` (Aplicación) → `models.py` + `domain/` (Dominio) → `infra/` (Infraestructura) |
| **Single Responsibility (SRP)** | Cada archivo tiene una sola responsabilidad. `views.py` solo renderiza HTML, `api_views.py` solo expone JSON, `services.py` solo orquesta lógica. |
| **Open/Closed (OCP)** | Las Factories permiten agregar nuevas implementaciones (ej: `NotificadorSMS`) sin modificar el código existente. |
| **Dependency Inversion (DIP)** | Los servicios dependen de interfaces abstractas (`PredictorInterface`, `NotificadorInterface`), no de implementaciones concretas. |
| **Interface Segregation (ISP)** | Cada interfaz (`PredictorInterface`, `NotificadorInterface`) define solo los métodos que sus consumidores necesitan. |

### ¿Por qué `api_views.py` separado de `views.py`?

- `views.py` maneja el flujo SSR (formulario HTML → redirect).
- `api_views.py` maneja el flujo REST (JSON → Response con status code).
- **Ambos llaman al mismo `WorkOrderService`**, garantizando que la lógica de negocio no se duplica.

---

## Página 2: Diagrama de Secuencia — Crear Orden de Trabajo (API)

### Flujo completo del POST /workorders/api/ordenes/

<img width="8192" height="2500" alt="Untitled diagram-2026-03-02-021244" src="https://github.com/user-attachments/assets/aaa0d044-6bd2-4290-9bc7-911a8e60f944" />


### Explicación del flujo

1. **El Cliente envía un POST** con los datos de la orden en formato JSON.
2. **La APIView valida la sintaxis** con el `InputSerializer` (tipos, campos requeridos). Si falla → **400**.
3. **El Service Layer se encarga de TODO**: buscar entidades, validar existencia (si no existe → **404**), asignar mecánico (si no hay → **409**), construir con Builder, persistir y notificar.
4. **El Builder valida las reglas de dominio**: descripción mínima 10 caracteres, kilometraje > 0, entidades requeridas.
5. **Las Factories** seleccionan la implementación adecuada según el entorno (`ENV_TYPE`).
6. **La APIView retorna la respuesta** serializada con el `OutputSerializer` → **201**.

---

## Página 3: Estrategia de API Gateway

### ¿Cómo está preparado AutoShop Pro para un API Gateway?

#### Arquitectura actual

```
                    ┌─────────────────┐
  Formulario HTML → │   views.py      │──┐
                    └─────────────────┘  │
                                         ▼
                    ┌─────────────────┐  ┌──────────────────┐
  REST API JSON  → │  api_views.py   │──│  WorkOrderService │── domain/ + infra/
                    └─────────────────┘  └──────────────────┘
                                         ▲
                    ┌─────────────────┐  │
  (Futuro Gateway) → │  gateway/       │──┘
                    └─────────────────┘
```

#### Principios que habilitan el Gateway

1. **Separación View HTML / View API**: Al tener `views.py` y `api_views.py` como archivos independientes, un API Gateway puede enrutar peticiones a la capa REST sin afectar la interfaz web.

2. **Service Layer desacoplado**: `WorkOrderService` no sabe ni le importa si lo llama una vista HTML, una APIView, un gateway o un test. Acepta un diccionario de datos y retorna objetos de dominio.

3. **Inyección de Dependencias**: Las dependencias externas (predictor, notificador) se inyectan vía constructor. Un gateway podría inyectar implementaciones diferentes (ej: un `NotificadorWebhook` para notificar a servicios externos).

4. **Códigos HTTP semánticos**: La APIView mapea excepciones del dominio a códigos HTTP estándar (400, 404, 409), lo que es compatible con cualquier gateway que necesite interpretar las respuestas.

5. **Stateless**: Cada petición a la API es independiente (sin estado de sesión), lo cual es un requisito para escalar detrás de un gateway.

#### Escenarios futuros

| Escenario | Cómo se resuelve |
|-----------|-----------------|
| **Rate Limiting** | El gateway aplica throttling antes de pasar la petición a `api_views.py` |
| **Autenticación JWT** | El gateway valida el token y agrega headers; la APIView lo recibe ya validado |
| **Routing por versión** | `/api/v1/ordenes/` → `api_views.py` actual; `/api/v2/ordenes/` → nueva versión |
| **Agregación de microservicios** | El gateway combina respuestas de `workorders`, `inventory` y `billing` en un solo JSON |

#### Configuración recomendada para producción

```python
# En urls.py del proyecto (autoshop/urls.py)
urlpatterns = [
    path('admin/', admin.site.urls),
    path('workorders/', include('workorders.urls')),
    # Futuro: path('api/v1/', include('api_gateway.urls')),
]
```

La separación actual de capas permite que en el futuro, un gateway (como Kong, AWS API Gateway, o un middleware Django personalizado) se interponga entre el cliente y las APIViews sin modificar ni una línea del Service Layer o del dominio.
