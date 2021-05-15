## Introducción
En la vida diaria vemos inconscientemente el movimiento rotacional, desde girar una botella o un trompo hasta estar consientes de que nuestro mismo planeta gira, claro, con términos y conceptos de más, pero la idea la tenemos.
Tenemos que la rotación es el movimiento de cambio de orientación de un cuerpo a partir de un punto de referencia que permanece fijo.
La rotación de un cuerpo la vemos como un operador que afecta a ciertos puntos o vectores. El movimiento de rotación se representa mediante el vector de velocidad angular **&omega;**, situado sobre el eje de rotación.

El movimiento rotacional de una partícula con respecto a un eje, en donde se presentan algunas ecuaciones:

Posición angular:
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta=\frac{s}{r}[rad]" title="\Large \theta=\frac{s}{r}[rad]" />

Desplazamiento angular:
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\vartriangle\theta=\theta_2 - \theta_2" title="\Large \vartriangle\theta=\theta_2 - \theta_2" />

Velocidad angular promedio:
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\omega_{avg}=\frac{\vartriangle\theta}{\vartriangle t}" title="\Large \omega_avg=\frac{\vartriangle\theta}{\vartriangle t}" />

Velocidad angular instantánea:
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\omega(t)=\lim_{\vartriangle t\rightarrow\0} \frac{\vartriangle\theta}{\vartriangle t}=\frac{d\theta}{d t}" title="\Large \omega(t)=\lim_{\vartriangle t\rightarrow\0} \frac{\vartriangle\theta}{\vartriangle t}=\frac{d\theta}{d t}" />

Aceleración angular promedio:
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\alpha_{avg}=\frac{\vartriangle\omega}{\vartriangle t}" title="\Large \alpha_{avg}=\frac{\vartriangle\omega}{\vartriangle t}" />

Aceleración angular instantánea:
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\alpha(t)=\lim_{\vartriangle t\rightarrow\0} \frac{\vartriangle\omega}{\vartriangle t}=\frac{d\omega}{d t}" title="\Large \alpha(t)=\lim_{\vartriangle t\rightarrow\0} \frac{\vartriangle\omega}{\vartriangle t}=\frac{d\omega}{d t}" />

## Práctica
Ahora bien, sabiendo un poco acerca del movimiento rotacional y ecuaciones involucradas vamos a la tarea de elaborar un pequeña simulación de este procedimiento. Para este caso aplicaremos una ecuación matemática con la cuál se regirá una ruleta de casino. Consiste en un giro de acuerdo con el valor resultante de cada valor de t.

Empecemos por ver nuestra pantalla principal en la Figura 1. A la derecha se aprecian los números parte del juego y a la izquierda la ruleta, la parte funcional de este programa. En la parte superior izquierda se aprecian los valores de la velocidad angular así como el valor de t correspondiente.

![Imagen 1](https://github.com/Shuke28/imgs/blob/main/movRot1.PNG)

Figura 1

## Código
En la Figura 2, apreciamos una función llamada `get_input()`, en donde estará nuestro funcionamiento principal del movimiento rotacional ya que aquí se encuentra la ecuación principal, la cuál nos dará el valor de la `velocidad rotacional`. Cuando queramos cambiar el valor de t, presionaremos la tecla con la flecha hacia abajo, la cual incrementará de uno en uno hasta llegar al límite de 14, en donde reiniciará el valor de t a cero.
Este sería el funcionamiento de la ruleta de acuerdo con la ecuación integrada.

![Imagen 2](https://github.com/Shuke28/imgs/blob/main/movRot2.PNG)

Figura 2

## Video de ejecución
En el video se aprecia el funcionamiento de la ruleta, si el valor es negativo la ruleta gira en dirección contraria al reloj, en cambio, si el valor es positivo gira en torno a la dirección del reloj.

[Video](https://youtu.be/g1iaT9nt1JA)