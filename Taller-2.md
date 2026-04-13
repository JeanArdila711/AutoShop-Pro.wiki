# Taller 2

## 2.1 Matriz de Decisión y Selección

No todo debe ser un microservicio. A continuación se evalúan las funcionalidades del sistema usando una matriz de decisión considerando **Frecuencia de Cambio**, **Consumo de Recursos** y **Acoplamiento**.

| Módulo | Carga CPU/Memoria | Frecuencia de Cambio | Acoplamiento con BD | Decisión |
|---|---|---|---|---|
| **Propietario** | Baja | Baja | Alto (Vehículo, Factura, Orden) | Mantener en Django |
| **Vehículo** | Baja | Baja | Alto (Orden, Predictivo) | Mantener en Django |
| **OrdenTrabajo** | Media | Alta | Muy Alto (todas las entidades) | Mantener en Django |
| **Mecánico** | Baja | Baja | Medio (Orden) | Mantener en Django |
| **ParteMecanica** | Baja | Media | Medio (Orden, stock) | Mantener en Django |
| **ComponentePredictivo** | **Muy Alta** | Media | Bajo (solo Vehículo via ID) | **Estrangular (microservicio)** |

---

## Módulo Estrangulado: ComponentePredictivo

### Justificación

El módulo `ComponentePredictivo` ejecuta cálculos estadísticos pesados (`calcularProbabilidadFallo`, desviación estándar, modelos de fallo por km). Tiene bajo acoplamiento ya que solo necesita `vehiculoId` y `kmActuales`, sin acceder directamente a otras tablas. Además, puede evolucionar independientemente — se pueden cambiar los modelos predictivos sin tocar el monolito.

### Solución Arquitectónica (Snippet Nginx)

```nginx
# nginx.conf
server {
    listen 80;

    # Monolito Legacy
    location / {
        proxy_pass http://django_web:8000;
    }

    # Microservicio Nuevo
    location /api/v2/predictivo/ {
        proxy_pass http://predictivo_service:5000;
    }
}
```
