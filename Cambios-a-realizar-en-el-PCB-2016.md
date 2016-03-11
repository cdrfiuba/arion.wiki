#Cambios Grandes:
1. Integrar el puente H en la placa del robot.
2. Integrar el microcontrolador en la placa del robot.
3. Incorporar un sensor para medir la presencia de una curva (simétrico o asimétrico?)
4. Pistas grandes para la alimentación del puente H.
5. Agregar agujeros para tener 2 ball-casters. (Contemplar que los ball-casters metálicos pensan 9g c/u)
6. Agregar 2 conectores de batería para 2 o 3 celdas. Sino se usa se "jumpea".
7. Regular la tensión de la batería que va al puente H (usar [LM1084](http://www.ti.com/lit/ds/symlink/lm1084.pdf)*: ajustable, 5A, 1.3V caída). La tensión regulable (6V o 9V) depende de la cantidad de celdas y se elige con un jumper.
8. Eliminar los calados en el costado de la placa, de forma que las ruedas no choquen con nada (revisar ancho total del robot).

#Cambios Pequeños:
1. Dejar accesible el switch de encendido.
2. Pensar cómo sujetar la batería para que quede en un lugar fijo siempre (posible velcro). Nico tiene velcro adhesivo.
3. Conseguir un botón confiable 
4. Rediseñar el soporte para motores, de forma que ejerza presión hacia abajo al motor (hacerlos más cortos y resistentes).
5. Ver que los conectores de los motores no tapen los botones.
6. Agregar el logo del club en algún lugar de la placa.

* [pedir muestra](http://www.ti.com/product/lm1084/samplebuy)