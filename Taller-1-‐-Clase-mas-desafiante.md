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
class CrearWorkOrderView(View):
    """Vista que maneja GET y POST para crear órdenes"""
    
    def get(self, request):
        """Muestra el formulario"""
        vehiculos = Vehicle.objects.all()
        propietarios = Owner.objects.all()
        ordenes = WorkOrder.objects.all().order_by('-fecha_ingreso')[:5]
        
        context = {
            'vehiculos': vehiculos,
            'propietarios': propietarios,
            'ordenes': ordenes
        }
        
        return render(request, 'workorders/crear_orden.html', context)