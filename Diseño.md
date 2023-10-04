
## Identificación de Requerimientos

Basado en el proceso descrito para JugosSabana Centro S.A., se identificaron los siguientes requerimientos esenciales para la automatización del proceso de embotellamiento:

- **Detección de Botellas**: Implementar un sistema que detecte la llegada de una botella a la estación de llenado.
- **Control del Dispensador de Jugo**: Automatizar el dispensador de jugo para que se active al detectar una botella y se desactive cuando la botella esté llena.
- **Movimiento Automatizado**: Implementar una banda transportadora que mueva las botellas a través de las diferentes etapas del proceso, activándose y desactivándose según las necesidades del proceso.
- **Sellado Automático**: Incorporar una máquina selladora que se active cuando una botella llena llegue a la estación de sellado.
- **Validación del Sellado**: Implementar un sensor que confirme que la máquina selladora ha completado su acción de poner la tapa en la botella.
- **Interfaz de Control**: Desarrollar una interfaz HMI (Human Machine Interface) que permita a un operador iniciar y detener el proceso, y que muestre en tiempo real el estado de cada etapa del proceso.

## Selección de Sensores y Actuadores

- **Sensor de proximidad para dispensador**: Detecta la llegada de una botella para iniciar el proceso de sellado.
- **Sensor de proximidad para el sellador**: Detecta la llegada de una botella para iniciar el proceso sellado.
- **Sensor de nivel**: Mide el nivel de líquido en la botella y detiene el dispensador cuando la botella está llena.
- **Actuador para el dispensador de jugo**: Controla el flujo de jugo hacia la botella.
- **Máquina selladora**: Aplica la tapa a la botella una vez que está llena.
- **Sensor de presión**: Detecta cuando la tapa ha sido puesta.
