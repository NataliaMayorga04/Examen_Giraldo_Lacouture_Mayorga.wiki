1. Planteamiento del proceso

En el diseño de lógica ladder, se implementó un sistema de control que utiliza botones de inicio y de emergencia(START y STOP) para activar o desactivar la señal IR1. El funcionamiento se basa en que al presionar el botón START, la señal IR1 se activa y permanece encendida gracias a la realimentación proporcionada por el mismo contacto de START. Esto permite que el sistema se mantenga en funcionamiento hasta que el botón STOP sea presionado, lo cual para de emergencia el circuito y desactiva IR1. 

Después se creó un circuito que controla la activación de un servomotor. El servomotor se activa únicamente si se cumplen varias condiciones: la señal STOP debe estar desactivada, la señal IR1 debe estar activada, y los sensores S1, S2 y S3 deben estar cerrados. Esto asegura que el servomotor solo funcione bajo circunstancias específicas. Además, se añadió una línea adicional para identificar si el proceso está en funcionamiento. Por último, se incluyó un circuito de reinicio, que asegura que al presionar el botón STOP, todas las señales (IR1, IR2, SERVO y START) se reseteen, apagando completamente el sistema.

2. Diseño del proceso 

![image](https://github.com/user-attachments/assets/467c8995-ded6-432d-ab33-87cda8a5bfe4)

3. Implementación Ladder en CODESYS

4. Creación de la simulación en CODESYS

5. Implementación Ladder en OpenPLC, con el fin de transferir la lógica al arduino UNO

6. Diseño y construcción de la maqueta 

7. Conexión entre hardware y software 





