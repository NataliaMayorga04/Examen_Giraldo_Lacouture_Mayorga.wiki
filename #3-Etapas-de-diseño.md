### 1. Planteamiento del proceso

En el diseño de lógica ladder, se implementó un sistema de control que utiliza botones de inicio y de emergencia(START y STOP) para activar o desactivar la señal IR1. El funcionamiento se basa en que al presionar el botón START, la señal IR1 se activa y permanece encendida gracias a la realimentación proporcionada por el mismo contacto de START. Esto permite que el sistema se mantenga en funcionamiento hasta que el botón STOP sea presionado, lo cual para de emergencia el circuito y desactiva IR1. 

Después se creó un circuito que controla la activación de un servomotor. El servomotor se activa únicamente si se cumplen varias condiciones: la señal STOP debe estar desactivada, la señal IR1 debe estar activada, y los sensores S1, S2 y S3 deben estar cerrados. Esto asegura que el servomotor solo funcione bajo circunstancias específicas. Además, se añadió una línea adicional para identificar si el proceso está en funcionamiento. Por último, se incluyó un circuito de reinicio, que asegura que al presionar el botón STOP, todas las señales (IR1, IR2, SERVO y START) se reseteen, apagando completamente el sistema.

### 2. Implementación Ladder en CODESYS

Teniendo en cuenta el planteamiento del proceso en CODESYS se implementó el diagrama Ladder, con los respectivos contactos y bobinas, tal como se muestra en la sección de la wiki _#5 Implementación en CODESYS_, en la sección 

3. Creación de la simulación en CODESYS



4. Implementación Ladder en OpenPLC

con el fin de transferir la lógica al arduino UNO


5. Diseño y construcción de la maqueta 

Para la realización de la maqueta se tuvo como guía las indicaciones dadas en clase y la guía del parcial. Cabe aclarar que es una maqueta a escala y se realizó con 3 surcos.

Se utilizaron dos refractarias de aluminio, una de estas se utilizó como la base de la maqueta, la segunda refractaria sirvió para darle altura a la maqueta y hacer las divisiones de los surcos. Para pegar el aluminio fue con silicona caliente, en cuanto a la decoración se utilizaron arboles y palos de paleta con el fin de evitar la filtración de agua. El rio se simula con un vaso de agua, de allí saldrá el agua para la refractaria.


6. Conexión entre hardware y software 

NATA LO TERMINA



