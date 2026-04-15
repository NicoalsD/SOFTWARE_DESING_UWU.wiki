# Historias de Usuario

## HU1 - Validar colores disponibles antes de fabricar

**Como** administrador de fabrica de carros,  
**quiero** que sistema valide colores disponibles antes de fabricar carro,  
**para** evitar produccion con color invalido sin aviso.

### Criterios de aceptacion
- Si color solicitado no existe en planta, sistema debe retornar error claro (exception o mensaje de validacion).
- Mensaje debe listar colores validos para esa planta.
- Sistema no debe crear carro cuando color es invalido.

---

## HU2 - Mostrar informacion legible de carro

**Como** usuario del sistema,  
**quiero** salida de `toString()` clara en `Carro`,  
**para** depurar estado del objeto sin ambiguedad.

### Criterios de aceptacion
- Salida incluye color.
- Salida incluye datos de `Chasis` (peso y material).
- Salida incluye datos de cada `Llanta` (tamano y tipo).

---

## HU3 - Gestionar plantas desde clase Fabrica

**Como** administrador de fabrica,  
**quiero** centralizar plantas en clase `Fabrica`,  
**para** tener control unificado de capacidad de produccion.

### Criterios de aceptacion
- `Main` crea instancia `Fabrica` con lista de plantas.
- `Fabrica` permite agregar y remover plantas.
- `Fabrica` expone resumen de produccion por planta.
