# Taller 2

## 2.1 Matriz de Decisión y Selección

No todo debe ser un microservicio. A continuación se evalúan las funcionalidades del sistema usando una matriz de decisión considerando **Frecuencia de Cambio**, **Consumo de Recursos** y **Acoplamiento**.

### Preguntas de Evaluación

**¿El módulo requiere actualizaciones constantes (Frecuencia de Cambio)?**

La mayoría de módulos como `Propietario`, `Vehículo` y `Mecánico` son estables y raramente cambian. `OrdenTrabajo` sí cambia con frecuencia porque el flujo de trabajo del taller evoluciona (nuevos estados, reglas de negocio). `ComponentePredictivo` tiene frecuencia media: los modelos estadísticos y umbrales de fallo pueden ajustarse conforme se recolectan más datos, pero no de forma diaria.

**¿Es un proceso pesado que podría bloquear el monolito (Consumo de Recursos)?**

`ComponentePredictivo` es el módulo más pesado: calcula probabilidades de fallo usando desviación estándar y promedios de kilometraje sobre múltiples componentes por vehículo. Si esto se ejecuta en el hilo principal de Django, bloquea otras peticiones. Los demás módulos son operaciones CRUD ligeras que no representan un cuello de botella.

**¿Qué tan entrelazado está con el resto de la base de datos (Acoplamiento)?**

`OrdenTrabajo` es el más acoplado: depende de `Vehículo`, `Propietario`, `Mecánico`, `ParteMecanica` y `FacturaServicio`. En contraste, `ComponentePredictivo` solo necesita `vehiculoId` y `kmActuales` como entrada — no escribe en tablas compartidas ni depende de joins complejos, lo que lo hace ideal para extraer como microservicio.

---

### Matriz de Decisión

| Módulo | Consumo de Recursos | Frecuencia de Cambio | Acoplamiento | Decisión |
|---|---|---|---|---|
| **Propietario** | Baja | Baja | Alto | Mantener en Django |
| **Vehículo** | Baja | Baja | Alto | Mantener en Django |
| **OrdenTrabajo** | Media | Alta | Muy Alto | Mantener en Django |
| **Mecánico** | Baja | Baja | Medio | Mantener en Django |
| **ParteMecanica** | Baja | Media | Medio | Mantener en Django |
| **ComponentePredictivo** | **Muy Alta** | Media | **Bajo** | **Estrangular (microservicio)** |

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
