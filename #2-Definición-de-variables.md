JULI LO COMPLETA

## Variables lógica inicial en CODESYS y OpenPLC

Nombre   Codesys | Nombre Variable | Atributo | Tipo | Descripción
-- | -- | -- | -- | --
S1 | INPUT 1 | input | bool | Sensor nivel de agua   canal 1
S2 | INPUT 2 | input | bool | Sensor nivel de agua   canal 2
S3 | INPUT 3 | input | bool | Sensor nivel de agua   canal 3
SR | INPUT 4 | input | bool | Sensor nivel de agua   rio
START | INPUT 5 | input | bool | Botón de inicio
STOP | INPUT 6 | input | bool | Botón de   emergencia
SERVO | OUTPUT 1 | output | bool | Servomotor compuerta   de agua
START_LAMP | OUTPUT 2 | output | bool | Indicador de luz de   encendido
ERROR_LAMP | OUTPUT 3 | output | bool | Indicador de luz de   error
IR1 | OUTPUT 4 | output | bool | Guardar estado 1 -   LOCAL
IR2 | OUTPUT 5 | output | bool | Guardar estado 2 -   LOCAL



## Variables simulación en CODESYS

Nombre   Codesys Simulación | Nombre Variable | Atributo | Tipo | Descripción
-- | -- | -- | -- | --
S1 | INPUT 1 | input | bool | Sensor nivel de agua   canal 1
S2 | INPUT 2 | input | bool | Sensor nivel de agua   canal 2
S3 | INPUT 3 | input | bool | Sensor nivel de agua   canal 3
SR | INPUT 4 | input | bool | Sensor nivel de agua   rio
START | INPUT 5 | input | bool | Botón de inicio
STOP | INPUT 6 | input | bool | Botón de   emergencia
SERVO | OUTPUT 1 | output | bool | Servomotor compuerta   de agua
START_LAMP | OUTPUT 2 | output | bool | Indicador de luz de   encendido
ERROR_LAMP | OUTPUT 3 | output | bool | Indicador de luz de   error
IR1 | OUTPUT 4 | output | bool | Guardar estado 1 -   LOCAL
IR2 | OUTPUT 5 | output | bool | Guardar estado 2 -   LOCAL
STEP1 | ? | ? | BOOL | Requerimiento 1 para   iniciar timers que controlan los sensores
TIMER_S1 | ? | ? | TON | Timer 1
TIME_PASSED | ? | ? | TIME | Tiempo 1 que ha   pasado desde el inicio del timer
STEP2 | ? | ? | BOOL | Requerimiento 2 para   iniciar timers que controlan los sensores
TIMER_S2 | ? | ? | TON | Timer 2
TIME_PASSED2 | ? | ? | TIME | Tiempo 2 que ha   pasado desde el inicio del timer
STEP3 | ? | ? | BOOL | Requerimiento 3 para   iniciar timers que controlan los sensores
STEP4 | ? | ? | BOOL | Requerimiento 4 para   iniciar timers que controlan los sensores
TIMER_S3 | ? | ? | TON | Timer 3
TIME_PASSED3 | ? | ? | TIME | Tiempo 3 que ha   pasado desde el inicio del timer
CTU | ? | ? | CTU | Contador
TIMER_COUNTER | ? | ? | TON | Delay 1 para el reset   del counter
WAIT_TIME | ? | ? | TIME | Delay 2 para el reset   del counter
SENSORS_COUNTED | ? | ? | WORD | Mostrar los   sensores/timers activados que se van contando
IR_HMI1 | ? | ? | BOOL | Relay interno 1 para   HMI
IR_HMI2 | ? | ? | BOOL | Relay interno 2 para   HMI
IR_HMI3 | ? | ? | BOOL | Relay interno 3 para   HMI
IR_HMI4 | ? | ? | BOOL | Relay interno 4 para   HMI
IR_HMI5 | ? | ? | BOOL | Relay interno 5 para   HMI



