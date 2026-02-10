# Implementación del Patrón Creacional

## Módulo: Creación de Órdenes de Trabajo

### Problema

La creación de órdenes de trabajo implicaba validar vehículo y propietario, asignar mecánico con algoritmo de scoring, calcular predicciones de fallos, y actualizar estado del mecánico, todo mezclado en la vista.

### Solución Arquitectónica

**Service Layer:** Se creó `WorkOrderService` para orquestar el flujo completo de creación de órdenes.

**Factory:** `PredictorFactory` decide si usar predicciones MOCK (desarrollo) o REAL (producción), dependiendo de `ENV_TYPE`.

**Builder:** `WorkOrderBuilder` permite construir la orden paso a paso con Fluent Interface, validando cada campo antes de guardar.

### Snippet Clave

```python
# services/work_order_service.py
def crear_work_order(self, datos):
    # Obtener predicciones usando Factory
    predicciones = self.predictor.obtener_predicciones(vehiculo)
    
    # Asignar mecánico con algoritmo de scoring
    mecanico = self._asignar_mejor_mecanico(especialidad)
    
    # Construir orden con Builder (Fluent Interface)
    work_order = (WorkOrderBuilder()
                  .para_vehiculo(datos['vehiculo_id'])
                  .del_propietario(datos['propietario_id'])
                  .con_problema(datos['descripcion_problema'])
                  .con_kilometraje(datos['odometer_km'])
                  .asignar_mecanico(mecanico)
                  .build())
    
    work_order.save()
    return work_order, predicciones
