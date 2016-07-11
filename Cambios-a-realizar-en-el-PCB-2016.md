# Cambios Grandes:
1. Integrar el puente H en la placa del robot.
2. Integrar el microcontrolador en la placa del robot.
3. Incorporar un sensor para medir la presencia de una curva (simétrico o asimétrico?)
4. Pistas grandes para la alimentación del puente H.
5. Agregar agujeros para tener 2 ball-casters. (Contemplar que los ball-casters metálicos pensan 9g c/u)
6. Agregar 2 conectores de batería para 2 o 3 celdas. Si no se usa se "jumpea".
7. Regular la tensión de la batería que va al puente H (usar [LM1084](http://www.ti.com/lit/ds/symlink/lm1084.pdf) [^](http://www.ti.com/product/lm1084/samplebuy): ajustable, 5A, 1.3V caída). La tensión regulable (6V o 9V) depende de la cantidad de celdas y se elige con un jumper.
8. Eliminar los calados en el costado de la placa, de forma que las ruedas no choquen con nada (revisar ancho total del robot).
9. Agregar encoders de motores.
10. Agregar agujeros para tornillos de agarre de placa de sensores laterales, o evaluar posibilidad de reusar agujeros de ball-casters.
11. Agregar cristal en placa.

# Cambios Pequeños:
1. Dejar accesible el switch de encendido.
2. Pensar cómo sujetar la batería para que quede en un lugar fijo siempre (posible velcro). Nico tiene velcro adhesivo.
3. Conseguir un botón confiable.
4. Rediseñar el soporte para motores, de forma que ejerza presión hacia abajo al motor (hacerlos más cortos y resistentes).
5. Ver que los conectores de los motores no tapen los botones.
6. Agregar el logo del club en algún lugar de la placa.
7. Ubicar botones en lugares donde se pueda hacer presión.
8. En puente H, xISEN puede ir directo a GND.

# Otros ajustes
1. Definir baterías, 2S + 1S, o 3S. Si se usa 2S + 1S, es cuestionable que unas celdas consuman más que otras, por lo que hay que encontrar una solución.
2. Definir posición y cantidad de sensores laterales (1 o 2).
3. Definir método de conexionado entre placa de sensores laterales y placa principal.
4. Diseñar e imprimir placa de sensores laterales en PLA, con cuencos para componentes y cables, de manera que quede prolijo.
5. Definir si la placa de sensores laterales también servirá para poner el velcro de sujeción de baterías.
6. Decidir qué hacer con Arión Libre. Tratar de incorporarle los encoders Pololu completos.
7. Evaluar usar un botón más pequeño para el reset.
8. Evaluar usar un único pin con un transistor a modo de ENABLE de los sensores, para minimizar su consumo. Si la corriente no alcanza porque no se consigue un transistor que maneje corrientes copadas, drivear 2 transistores con 1 solo pin.
