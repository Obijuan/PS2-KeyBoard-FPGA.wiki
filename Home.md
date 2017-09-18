# Controlador de teclado PS/2 para FPGAs

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-01.jpg)

**Controlador** de **teclado PS/2** para FPGAs libres. Usa tu teclado viejo para controlar tus circuitos

En esta **animación** se puede ver el controlador en una **Icezum Alhambra**, al que se le ha conectado un teclado PS/2. Con las teclas 1,2,3 y 4 se cambia de estado los leds

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-02.gif)

## Contenido

* [Material necesario](https://github.com/Obijuan/PS2-KeyBoard-FPGA/wiki#material-necesario)
* [Conexión del teclado a la FPGA](https://github.com/Obijuan/PS2-KeyBoard-FPGA/wiki#conexi%C3%B3n-del-teclado-a-la-fpga)
  * [Conexionado con placa propia](https://github.com/Obijuan/PS2-KeyBoard-FPGA/wiki#conexionado-con-placa-propia)

## Material necesario

* 2 resistencias de 330ohm
* 1 Conector hembra PS/2 para circuito impreso
* 1 Teclado PS/2
* 1 Tarjeta [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) o placa con FPGA libre compatible

## Conexión del teclado a la FPGA

Los teclados [PS/2](https://es.wikipedia.org/wiki/PS/2) tienen un conector [Mini-DIN](https://es.wikipedia.org/wiki/Conector_Mini-DIN) macho de 6 pines

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-03.jpg)

De todos ellos, sólo se usan **4**:

* **VCC**: Alimentación del teclado (5v)
* **GND**
* **Data**: Salida serie de datos
* **CLK**: Señal de reloj para los datos

La **disposición** de los pines en el **conector macho** es:

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-04.png)

El **esquema de conexionado** para una tarjeta icezum alhambra es el siguiente. Se han utilizado los pines **D0** y **D1** para las señales de **CLK** y **DATA** respectivamente, pero se podrían emplear cualquier otros (desde D0 hasta D13)

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-05.png)

Para el **conexionado** hay dos opciones:

* Utilizar **cables hembra-hembra**, **macho-hembra** y una **placa entrenadora**.
* Hacer una **placa propia**, soldando los conectores y las resistencias

### Conexionado con placa propia

Para conectar fácilmente el teclado a la Icezum Alhambra, podemos utilizar una **placa nuestra** con los componentes soldados

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-06.jpg)

La **lista de materiales** son:

* 2 resistencias de 330 ohm
* 1 conector macho de 4 pines
* 1 conector hembra de PS/2 para circuito impreso

La placa tiene las 4 señales accesibles desde los pines 4 macho

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-07.jpg)

Inicialmente tenía colocadas resistencias de 1K, sin embargo, dieron problemas con los conversores de nivel de la Icezum Alhambra, por lo que corté las patas por arriba y soldé las nuevas de 330 ohm. La placa es un poco chapucera, pero hace su función :-)

Esta es la **vista inferior**

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-08.jpg)

Y la conectamos a la **Icezum Alhambra** por medio de **cables hembra-hembra**. Luego enchufamos el teclado y ... ¡Ya estamos listos!

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-09.jpg)

## Probando el teclado

Para probar el teclado PS/2 sigue los **estos pasos**:

1. **Conecta la Icezum Alhambra** al teclado, como se ha indicado en el apartado anterior

2. **Baja este circuito de ejemplo**: [01-keyboard-leds.ice](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/ps2-keyb-collection/examples/01-keyboard-leds.ice)

3. **Ábrelo en Icestudio**

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-10.png)

4. **Cárgalo en la Icezum Alhambra**

5. **Pulsa cualquier tecla**. Su código aparecerá en los leds

![](https://github.com/Obijuan/PS2-KeyBoard-FPGA/raw/master/wiki/ps2-keyboard-11.gif)

## Detalles del controlador PS/2

TODO

