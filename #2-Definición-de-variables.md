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
IR1 | OUTPUT 4 | output | bool | Guardar estado 1 -   LOCAL
IR2 | OUTPUT 5 | output | bool | Guardar estado 2 -   LOCAL


## Variables simulación en OpenPLC

Nombre OpenPLC Simulación | Nombre Variable | Atributo | Tipo | Ubicación | Descripción
-- | -- | -- | -- | -- | --
S1 | INPUT 1 | input | bool | %IX0.3 | Sensor nivel de agua   canal 1
S2 | INPUT 2 | input | bool | %IX0.4 | Sensor nivel de agua   canal 2
S3 | INPUT 3 | input | bool | %QX0.2 | Sensor nivel de agua   canal 3
SR | INPUT 4 | input | bool | %IX0.2 | Sensor nivel de agua   rio
START | INPUT 5 | input | bool | %IX0.1 | Botón de inicio
STOP | INPUT 6 | input | bool | %IX0.0 | Botón de   emergencia
SERVO | OUTPUT 1 | output | bool | %QX0.0 | Servomotor compuerta   de agua
START_LAMP | OUTPUT 2 | output | bool | %QX0.1 | Indicador de luz de   encendido
IR1 | OUTPUT 4 | output | bool | NA | Guardar estado 1 -   LOCAL
IR2 | OUTPUT 5 | output | bool | NA | Guardar estado 2 -   LOCAL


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
IR1 | OUTPUT 4 | output | bool | Guardar estado 1 -   LOCAL
IR2 | OUTPUT 5 | output | bool | Guardar estado 2 -   LOCAL
STEP1 | VAR 1 | local var | BOOL | Requerimiento 1 para   iniciar timers que controlan los sensores
TIMER_S1 | VAR 2 | local var | TON | Timer 1
TIME_PASSED | VAR 3 | local var | TIME | Tiempo 1 que ha   pasado desde el inicio del timer
STEP2 | VAR 4 | local var | BOOL | Requerimiento 2 para   iniciar timers que controlan los sensores
TIMER_S2 | VAR 5 | local var | TON | Timer 2
TIME_PASSED2 | VAR 6 | local var | TIME | Tiempo 2 que ha   pasado desde el inicio del timer
STEP3 | VAR 7 | local var | BOOL | Requerimiento 3 para   iniciar timers que controlan los sensores
STEP4 | VAR 8 | local var | BOOL | Requerimiento 4 para   iniciar timers que controlan los sensores
TIMER_S3 | VAR 9 | local var | TON | Timer 3
TIME_PASSED3 | VAR 10 | local var | TIME | Tiempo 3 que ha   pasado desde el inicio del timer
CTU | VAR 11 | local var | CTU | Contador
TIMER_COUNTER | VAR 12 | local var | TON | Delay 1 para el reset   del counter
WAIT_TIME | VAR 13 | local var | TIME | Delay 2 para el reset   del counter
SENSORS_COUNTED | VAR 14 | local var | WORD | Mostrar los   sensores/timers activados que se van contando
IR_HMI1 | HMI VAR 1 | local var | BOOL | Relay interno 1 para   HMI
IR_HMI2 | HMI VAR 2 | local var | BOOL | Relay interno 2 para   HMI
IR_HMI3 | HMI VAR 3 | local var | BOOL | Relay interno 3 para   HMI
IR_HMI4 | HMI VAR 4 | local var | BOOL | Relay interno 4 para   HMI
IR_HMI5 | HMI VAR 5 | local var | BOOL | Relay interno 5 para   HMI



