# Historias de Usuario

##HU1 - Validar colores disponibles antes de fabricar

**Como** administrador de fábrica de carros,
**quiero** que el sistema valide los colores disponibles antes de fabricar un carro,
**para** evitar producir carros con colores no disponibles sin notificación.

### Criterios de Aceptación
- Al solicitar un color no disponible, el sistema debe lanzar una excepción o mostrar un warning claro
- El mensaje de error debe incluir los colores disponibles para esa planta
- El programa no debe crear el carro si el color no es válido
- El sistema debe poder configurarse para aceptar o rechazar colores no válidos

---

## HU2 - Mostrar información legible del carro

**Como** usuario del sistema,
**quiero** que el toString() de Carro muestre los valores de las propiedades,
**para** poder depurar y entender el estado del objeto.

### Criterios de Aceptación
- El toString() debe mostrar el color como string
- El toString() debe mostrar los valores del chassis (peso, material)
- El toString() debe mostrar el tamaño y tipo de cada llanta

---

## HU3 - Utilizar la clase Fabrica

**Como** administrador de fábrica,
**quiero** gestionar múltiples plantas desde una clase Fabrica,
**para** tener una visión centralizada de la producción.

### Criterios de Aceptación
- Main debe crear una Fabrica con lista de Plantas
- Fabrica debe tener método para agregar/quitrar plantas
- Fabrica debe poder統計 cars fabricads por planta