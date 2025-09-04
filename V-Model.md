# Modelo en V

![1701094603075](https://github.com/user-attachments/assets/ae1714cb-1d9f-4c78-8d74-5a5014cf8b8b)

El Modelo en V es una evolución del modelo en cascada que enfatiza la **verificación y validación** en cada etapa del ciclo de vida. Visualmente, se representa como una "V", donde el lado izquierdo corresponde a las fases de desarrollo (especificación y diseño) y el lado derecho a las fases de prueba y validación. Cada fase de desarrollo tiene una fase de prueba correspondiente.

## Fases del Modelo en V

### Lado Izquierdo (Desarrollo)
* **Requisitos del Sistema:** Se definen las necesidades generales del sistema. *Corresponde a las Pruebas de Aceptación*.
* **Requisitos del Software:** Se detallan los requisitos específicos del software. *Corresponde a las Pruebas del Sistema*.
* **Diseño de Arquitectura:** Se establece la estructura del sistema y sus componentes principales. *Corresponde a las Pruebas de Integración*.
* **Diseño Detallado:** Se especifican los módulos, clases y algoritmos. *Corresponde a las Pruebas Unitarias*.
* **Implementación y Codificación:** Se traduce el diseño en código fuente.

### Lado Derecho (Pruebas y Validación)
* **Pruebas Unitarias:** Se prueban componentes individuales del código para verificar que cada módulo funcione correctamente.
* **Pruebas de Integración:** Se prueban módulos combinados para verificar su interacción y detectar errores de comunicación.
* **Pruebas del Sistema:** Se valida que el software completo cumpla con los requisitos especificados.
* **Pruebas de Aceptación:** Se verifica que el sistema cumpla con las expectativas del usuario final en un entorno real.