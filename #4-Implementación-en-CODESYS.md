## Diagrama Ladder - Proceso Controlado por Tiempo

Para la implementación del proceso en CODESYS, se requiere controlar el proceso por tiempo, usando timers y counters para cumplir con las especificaciones dadas.

Las variables utilizadas en el diagrama Ladder son las siguientes:

```
VAR_GLOBAL
	S1: BOOL;
	S2: BOOL;
	S3: BOOL;
	SR: BOOL;
	START: BOOL;
	STOP: BOOL;
	MOTOR: BOOL;
	START_LAMP: BOOL;
	IR1: BOOL;
	IR2: BOOL;
	STEP1: BOOL;
	TIMER_S1: TON;
	TIME_PASSED: TIME;
	STEP2: BOOL;
	TIMER_S2: TON;
	TIME_PASSED2: TIME;
	STEP3: BOOL;
	STEP4: BOOL;
	TIMER_S3: TON;
	TIME_PASSED3: TIME;
	CTU: CTU;
	TIMER_COUNTER: TON;
	WAIT_TIME: TIME;
	SENSORS_COUNTED: WORD;
	IR_HMI1: BOOL;
	IR_HMI2: BOOL;
	IR_HMI3: BOOL;
	IR_HMI4: BOOL;
	IR_HMI5: BOOL;
END_VAR
```

Las variables S1, S2 y S3 representan los tres sensores de los tres surcos que simularemos. Cuando alguno de estos sensores está encendido, representa que el surco correspondiente tiene el nivel de agua suficiente para considerar la irrigación completa.

La variable SR representa el sensor que mide el nivel del río. Cuando este sensor está encendido, significa que el río está sobre el nivel mínimo y está permitida la apertura de las compuertas.

Las variables START y STOP representan los botones para iniciar el proceso y detenerlo en caso de emergencia.

La variable MOTOR representa las compuertas que dejan pasar el agua a los surcos. Cuando la variable está activada significa que las compuertas se encuentran abiertas.

La variable START_LAMP es usada para el LED que muestra el inicio del proceso en la HMI.

Las variables IR1 y IR2 son relays internos del proceso.

Las variables STEP1, STEP2, STEP3 y STEP4 son usadas como parte de los requerimientos para iniciar los timers que controlan los sensores.

Las variables TIMER_S1, TIMER_S2, TIMER_S3, TIME_PASSED, TIME_PASSED2 y TIME_PASSED3 son utilizadas para los tres timers del proceso, así como para mostrar el tiempo que ha pasado desde el inicio del timer.

Las variables CTU y SENSORS_COUNTED son utilizadas para el contador y para mostrar los sensores/timers activados que se van contando.

Las variables TIMER_COUNTER y WAIT_TIME son usadas para un timer implementado como delay para el reset del counter.

Las variables IR_HMI1, IR_HMI2, IR_HMI3, IR_HMI4, y IR_HMI5 son usadas como relays internos para la HMI.

<br>

A continuación se explicará cada parte del diagrama Ladder implementado para este proceso.

Paso 1: Inicio del proceso con la variable START.

![image](https://github.com/user-attachments/assets/32196a7e-277d-416d-a377-0a40972d194d)

Paso 2: Se activa el motor si se cumplen las siguientes condiciones: 

* IR1 debe ser TRUE, asegurando que se ha iniciado el proceso.
* SR debe ser TRUE, el nivel del río debe estar sobre el valor mínimo.
* S1, S2 o S3 deben ser FALSE, asegurando que falte al menos un surco por llegar al valor para considerar la irrigación completa.

![image](https://github.com/user-attachments/assets/7124f41f-21fe-4006-b1df-8e82fff60d37)




## HMI