## Diagrama Ladder - Lógica implementada 

La explicación y diagrama de a continuación es sobre la lógica propuesta desde un principio con su respectivo funcionamiento, se tomó está lógica para inspiración de la simulación.

En esta línea se inicia el proceso por lo tanto es el Start, el que prende todo y siempre vamos a tener el stop de primeras sabiendo que se debe estar preparado en caso de parar de emergencia, todos los procesos se paran.

![image](https://github.com/user-attachments/assets/2b20aeff-6b3e-418a-b99d-fc2d95dc756e)

En esta línea se verifica el estado de los sensores para saber sí se debe o no regar agua, tenemos IR1 porque esto representa que el sistema está funcionamiento, en el caso de que el motor reciba señales para llenar no puede hacer nada sin IR1. Se tiene SR, porque hasta que este no cumpla la mínima altura no va a poder sacar agua. Teniendo en cuenta esto, solo se deja regar agua cuando todos los sensores están en el estado _true_. 

Es importante recalcar que SR siempre debe estar _true_ porque siempre debe estar por encima de lo que está en el rio, mientras que con los sensores de los canales para que entre agua no deben estar en estado _falso_ para que les entre agua, porque cuando todos están en _true_ se deja de entrar agua.

![image](https://github.com/user-attachments/assets/e881ea82-aecc-4ced-ae71-dffda526db56)

Se utiliza un led (START_LAMP) para saber sí el sistema está en funcionamiento.

![image](https://github.com/user-attachments/assets/5e23c04f-86ae-481a-b0b0-8a1adcaa4e48)

Finalmente, cuando STOP está en _true_ se reinician todos los estados por medio del RESET y esto pasa en caso de que se oprima el botón de emergencia.

![image](https://github.com/user-attachments/assets/fa214106-8593-4a4d-b9c6-2d07ad7bce24)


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

Paso 3: Se usa el primer timer para controlar la activación del sensor 1. Cada uno de los timers tiene como condiciones la activación del step anterior, el relay interno IR2 y el sensor del río. Para esta simulación, cada timer durará 5 segundos. Al finalizar los tres timer habrán pasado 15 segundos, que representan los 15 minutos que los operarios estiman se demora el proceso de irrigación.

![image](https://github.com/user-attachments/assets/8b067ee0-490f-4198-b963-7cf3c3ea81df)

Pasos 4 y 5: Uso del segundo y tercer timer. La lógica implementada sigue la misma estructura que la del primer timer.

![image](https://github.com/user-attachments/assets/64fbc55e-6523-42c2-a65f-426143c13185)

Paso 6: Implementación del CTU que lleva la cuenta de los sensores que se han activado. Se sube un valor al contador cada vez que se active S1, S2 o S3 (los cuales se activan con los timers). El contador activa su salida una vez llega hasta 3. Se reinicia el contador cuando se presiona el botón que inicia el proceso o cuando los tres sensores estén activados, lo que simula el fin de la irrigación. Se agrega un timer de 1 segundo que actúe como delay, de forma que el contador logre contar los tres sensores activados antes de ser reseteado por esta condición. Una vez se activa la salida del contador, se apaga el motor y se cierran las compuertas.

![image](https://github.com/user-attachments/assets/6c1ef2a0-609e-4d71-938a-6b32d9227684)

Paso 7: Detención del motor cuando el sensor del río esté desactivado. Es decir, cuando el río esté por debajo del nivel mínimo se cierran las compuertas.

![image](https://github.com/user-attachments/assets/3811a889-e518-47eb-8b59-1cdcdec28829)

Paso 8 y 9: Implementaciones para la HMI

![image](https://github.com/user-attachments/assets/a1a55313-ee19-4a42-9cc7-923fb6898a9f)

Paso 10: Implementación del botón de emergencia, el cual resetea todas las variables del proceso. Cabe resaltar que este botón también se encuentra en la mayoría de los demás pasos para detener todos los procesos.

![image](https://github.com/user-attachments/assets/8b5f19a5-f770-4396-a459-c63a070a7363)
 

## HMI

La interfaz desarrollada para esta simulación consiste de tres botones, dos LEDS y un diagrama que va representando el proceso una vez comienza. Los botones son:
* El botón START, el cual inicia el proceso.
* El botón STOP, el cual actúa como botón de emergencia para detener todos los procesos.
* El botón SR, el cual actúa como sensor del río. Cuando se presiona este botón, se simula que el río está sobre el nivel mínimo requerido.

Los LEDs son:
* El LED START LAMP, el cual representa el inicio del proceso.
* El LED MOTOR, el cual muestra si el motor de las puertas está encendido y las puertas están abiertas, o que el motor se encuentra apagado y las puertas están cerradas.

El diagrama muestra las compuertas a ambos lados del cultivo. Entre las compuertas se encuentran los cultivos con los tres surcos simulados, por los que entrará el agua.

![image](https://github.com/user-attachments/assets/df55fe7e-7077-4321-bd8c-4149f1063477)

Al presionar el botón de START y el boton SR, iniciamos el proceso y simulamos que el río se encuentra en un nivel adecuado para que se abran las compuertas. Podemos visualizar que el tamaño del río aumenta (simulando su nivel adecuado) y que las compuertas se abren para dejar pasar el agua.

![image](https://github.com/user-attachments/assets/34e57549-88b1-4391-87a4-9deb63e49828)

Mientras va pasando el tiempo, los surcos se irán llenando de agua como se visualiza en las siguientes imágenes:

![image](https://github.com/user-attachments/assets/dec9f3b0-79c5-4b50-baa2-f15ffc831cbb)

![image](https://github.com/user-attachments/assets/2aa46c04-533d-457a-86f1-9b662495377d)

![image](https://github.com/user-attachments/assets/089b01f6-eae7-45aa-a92d-3727a5f62284)

Podemos observar que una vez que se realiza el riego a los tres surcos, las compuertas se cierran y el LED del motor de la puerta se apaga, ya que cuando todos los surcos han sido regados las compuertas son cerradas.

Si en cualquier momento del proceso el nivel del río está por debajo del nivel adecuado, el proceso quedará pausado hasta que el nivel del río se estabilice y se pueda continuar con la irrigación.

![image](https://github.com/user-attachments/assets/e2f990bc-da5e-459a-ac03-9ac1d4e0e7cc)

En cualquier momento se puede presionar el botón de STOP para detener y reiniciar todos los procesos.

