 RA 2.3 # Monitoreo de nivel de un tanque químico con lógica Ladder

Diego Olmedo ID: 244622
Universidad: Universidad de La Sabana.

---

## Contenido

1. [Planteamiento del problema](#1-planteamiento-del-problema)
2. [Descripción del sistema](#2-descripción-del-sistema)
3. [Lógica: tabla de verdad y ecuaciones](#3-lógica-tabla-de-verdad-y-ecuaciones)
4. [Programa Ladder en CODESYS](#4-programa-ladder-en-codesys)
5. [HMI en CODESYS](#5-hmi-en-codesys)
6. [Simulación en CODESYS](#6-simulación-en-codesys)
7. [Montaje del circuito](#7-montaje-del-circuito)
8. [Implementación en OpenPLC](#8-implementación-en-openplc)
9. [Pruebas en hardware](#9-pruebas-en-hardware)
10. [Conclusiones](#10-conclusiones)
11. [Referencias](#11-referencias)

---

## 1. Planteamiento del problema

En una planta química, revisar el nivel de un tanque a mano consume tiempo de los operarios y depende de su atención. Un desbordamiento desperdicia producto y energía de bombeo, y un tanque vacío puede detener el proceso. Si además un sensor falla sin que nadie lo note, el sistema toma decisiones con información falsa.

**Objetivo:** diseñar una lógica combinacional en Ladder que, a partir de tres sensores de nivel, active siempre un único indicador que describa el estado real del tanque, incluido el caso de un sensor defectuoso. La solución se desarrolló y simuló en CODESYS y luego se implementó en hardware real con OpenPLC sobre un Arduino UNO.

---

## 2. Descripción del sistema

El tanque tiene tres sensores binarios montados a distintas alturas. Cada sensor vale 1 cuando el líquido lo cubre.

**Entradas (sensores)**

| Variable | Sensor | Ubicación en el tanque |
| --- | --- | --- |
| MINIMUMFILL | Llenado mínimo | Inferior |
| MIDDLE | Nivel correcto | Media |
| TOPOVERFLOW | Desbordamiento | Superior |

**Salidas (indicadores)**

| Variable | Estado que indica |
| --- | --- |
| CORRECT | Nivel correcto |
| LOW | Nivel demasiado bajo |
| HIGH | Nivel demasiado alto (desbordamiento) |
| EMPTY | Tanque vacío |
| ERROR | Falla de sensor |

**Restricción física:** el líquido no puede cubrir un sensor alto sin cubrir también los que están debajo. Cualquier lectura que viole esta regla solo puede venir de un sensor dañado y debe activar ERROR. Los tres sensores en 0 no son un error: corresponden al tanque vacío.

---

## 3. Lógica: tabla de verdad y ecuaciones

### Tabla de verdad

| MINIMUMFILL | MIDDLE | TOPOVERFLOW | Estado | CORRECT | LOW | HIGH | EMPTY | ERROR |
| :-: | :-: | :-: | --- | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | Tanque vacío | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | Nivel bajo | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | Nivel correcto | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | Desbordamiento | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | Imposible | 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | Imposible | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | Imposible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | Imposible | 0 | 0 | 0 | 0 | 1 |

De las 8 combinaciones posibles, 4 son físicamente válidas y 4 indican una falla de sensor.

### Ecuaciones booleanas

(La barra `/` indica negación.)

- **EMPTY** = /MINIMUMFILL · /MIDDLE · /TOPOVERFLOW
- **LOW** = MINIMUMFILL · /MIDDLE · /TOPOVERFLOW
- **CORRECT** = MINIMUMFILL · MIDDLE · /TOPOVERFLOW
- **HIGH** = MINIMUMFILL · MIDDLE · TOPOVERFLOW
- **ERROR** = (TOPOVERFLOW · /MIDDLE) + (MIDDLE · /MINIMUMFILL) + (TOPOVERFLOW · /MINIMUMFILL)

Cada término de ERROR describe un sensor activo por encima de uno inactivo, que es justo lo que la restricción física prohíbe.

### Forma simplificada de ERROR

La ecuación de ERROR se puede factorizar como:

**ERROR = (TOPOVERFLOW + MIDDLE) · (/MIDDLE + /MINIMUMFILL)**

Al desarrollar el producto se obtienen los tres términos originales más `MIDDLE · /MIDDLE`, que siempre vale 0. Por lo tanto, ambas formas son equivalentes en las 8 combinaciones. La forma simplificada solo necesita paralelos de un contacto, lo que facilita dibujarla en OpenPLC (sección 8).

---

## 4. Programa Ladder en CODESYS

El programa se desarrolló en CODESYS V3.5 sobre el dispositivo *CODESYS Control Win V3 x64*, con las variables declaradas en el POU `PLC_PRG`.

**Declaración de variables**

```
PROGRAM PLC_PRG
VAR
    MINIMUMFILL : BOOL;  (* Sensor de llenado minimo - inferior *)
    MIDDLE      : BOOL;  (* Sensor de nivel correcto - medio *)
    TOPOVERFLOW : BOOL;  (* Sensor de desbordamiento - superior *)
    CORRECT     : BOOL;  (* Nivel correcto *)
    LOW         : BOOL;  (* Nivel demasiado bajo *)
    HIGH        : BOOL;  (* Nivel demasiado alto *)
    EMPTY       : BOOL;  (* Tanque vacio *)
    ERROR       : BOOL;  (* Falla de sensor *)
END_VAR
```

**Redes**

El programa tiene una red por cada salida. Los sensores solo aparecen como contactos y los indicadores solo como bobinas.

| Red | Contactos | Bobina |
| :-: | --- | --- |
| 1 | /MINIMUMFILL · /MIDDLE · /TOPOVERFLOW | EMPTY |
| 2 | MINIMUMFILL · /MIDDLE · /TOPOVERFLOW | LOW |
| 3 | MINIMUMFILL · MIDDLE · /TOPOVERFLOW | CORRECT |
| 4 | MINIMUMFILL · MIDDLE · TOPOVERFLOW | HIGH |
| 5 | Tres ramas en paralelo (ver abajo) | ERROR |

La red 5 se construyó con tres ramas en paralelo de dos contactos en serie cada una, usando la opción *Establecer punto de inicio de rama* para que cada paralelo abarque los dos contactos:

```
|--| TOPOVERFLOW |----|/| MIDDLE |--------+----( ERROR )
|                                         |
|--| MIDDLE |---------|/| MINIMUMFILL |---+
|                                         |
|--| TOPOVERFLOW |----|/| MINIMUMFILL |---+
```

<!-- Inserta aquí la captura de las 5 redes en CODESYS -->
![Programa Ladder en CODESYS](URL_DE_LA_IMAGEN)

---

## 5. HMI en CODESYS

La HMI se construyó con CODESYS Visualization y muestra en una sola pantalla los sensores, el tanque y los indicadores.

**Elementos**

- **3 interruptores basculantes** para simular los sensores. Se eligió un interruptor que se mantiene en su posición (y no un pulsador) para poder dejar varios sensores activos a la vez. Están ordenados de arriba hacia abajo como en el tanque: TOPOVERFLOW, MIDDLE y MINIMUMFILL.
- **Un tanque animado**, formado por un rectángulo blanco de fondo y varios rectángulos de color superpuestos. Cada rectángulo usa la propiedad *Variables de estado → Invisible* con la expresión `NOT PLC_PRG.<salida>`, de modo que solo se muestra cuando su estado está activo.
- **5 lámparas** con su etiqueta de texto, una por cada salida.

**Tanque**

| Rectángulo | Color | Altura aproximada | Invisible |
| --- | --- | --- | --- |
| Nivel bajo | Amarillo | 1/3 del tanque | `NOT PLC_PRG.LOW` |
| Nivel correcto | Verde | 3/4 del tanque | `NOT PLC_PRG.CORRECT` |
| Error | Naranja | 3/4 del tanque | `NOT PLC_PRG.ERROR` |
| Desbordamiento (cuerpo) | Naranja | 3/4 del tanque | `NOT PLC_PRG.HIGH` |
| Desbordamiento (franja superior) | Rojo | Franja superior | `NOT PLC_PRG.HIGH` |

Con el tanque vacío todos los rectángulos quedan ocultos y se ve el fondo blanco.

**Lámparas**

| Etiqueta | Variable | Color |
| --- | --- | --- |
| DESBORDA | `PLC_PRG.HIGH` | Rojo |
| CORRECTO | `PLC_PRG.CORRECT` | Verde |
| BAJO | `PLC_PRG.LOW` | Amarillo |
| VACIO | `PLC_PRG.EMPTY` | Azul |
| ANOMALIA | `PLC_PRG.ERROR` | Gris |

<img width="1119" height="513" alt="imagen" src="https://github.com/user-attachments/assets/37966ac4-8183-4e2b-8284-546e78ccd59c" />

---

## 6. Simulación en CODESYS

La simulación se ejecutó en el modo **Simulación** de CODESYS, sin hardware conectado. Se probaron las 8 combinaciones de sensores desde la HMI y en cada una se verificó que se encendiera un único indicador.

| Prueba | MINIMUMFILL | MIDDLE | TOPOVERFLOW | Resultado esperado | Resultado obtenido |
| :-: | :-: | :-: | :-: | --- | :-: |
| 1 | 0 | 0 | 0 | EMPTY | ☐ |
| 2 | 1 | 0 | 0 | LOW | ☐ |
| 3 | 1 | 1 | 0 | CORRECT | ☐ |
| 4 | 1 | 1 | 1 | HIGH | ☐ |
| 5 | 0 | 1 | 0 | ERROR | ☐ |
| 6 | 0 | 0 | 1 | ERROR | ☐ |
| 7 | 0 | 1 | 1 | ERROR | ☐ |
| 8 | 1 | 0 | 1 | ERROR | ☐ |

<img width="883" height="513" alt="imagen" src="https://github.com/user-attachments/assets/89cbe7f9-ee4b-45cb-82ae-8ca7c58640f8" />

<img width="866" height="460" alt="imagen" src="https://github.com/user-attachments/assets/29742afd-4bc0-4352-9ec5-ed8997647baa" />

<img width="843" height="479" alt="imagen" src="https://github.com/user-attachments/assets/fc9d8741-ff9d-4099-a7df-e50554a28312" />

<img width="897" height="432" alt="imagen" src="https://github.com/user-attachments/assets/c7d94f74-2fd9-4a5e-8db7-61bb7b1ce019" />



---

## 7. Montaje del circuito

El circuito se armó en una protoboard de 400 puntos conectada a un Arduino UNO. Los pulsadores simulan los sensores y los LEDs simulan los indicadores.

**Componentes**

| Componente | Cantidad | Función |
| --- | :-: | --- |
| Arduino UNO | 1 | Ejecuta el programa de OpenPLC |
| Protoboard de 400 puntos | 1 | Montaje del circuito |
| Pulsadores | 3 | Simulan los sensores |
| LEDs | 5 | Indicadores de estado |
| Resistencias de 220 Ω | 5 | Limitan la corriente de los LEDs |
| Resistencias de 10 kΩ | 3 | Pull-down de las entradas |
| Cables jumper | ~20 | Conexiones |
| Cable USB A-B | 1 | Programación y alimentación |

**Asignación de pines**

| Variable | Tipo | Pin Arduino | Dirección OpenPLC |
| --- | --- | :-: | :-: |
| MINIMUMFILL | Entrada (pulsador) | 2 | %IX0.0 |
| MIDDLE | Entrada (pulsador) | 3 | %IX0.1 |
| TOPOVERFLOW | Entrada (pulsador) | 4 | %IX0.2 |
| CORRECT | Salida (LED verde) | 8 | %QX0.0 |
| LOW | Salida (LED amarillo) | 9 | %QX0.1 |
| HIGH | Salida (LED rojo) | 10 | %QX0.2 |
| EMPTY | Salida (LED) | 11 | %QX0.3 |
| ERROR | Salida (LED rojo) | 12 | %QX0.4 |

**Conexiones en la protoboard**

- **Alimentación:** 5V y GND del Arduino a los rieles de alimentación de la protoboard. Las resistencias de los LEDs van al riel de GND (azul).
- **Pulsadores:** cada uno cruza el canal central. Se conectan por esquinas diagonales, para que el circuito funcione sin importar la orientación interna del pulsador. Un lado recibe 5V y el otro va al pin del Arduino, con una resistencia de 10 kΩ a GND que mantiene la entrada en 0 mientras no se presiona.
- **LEDs:** el pin del Arduino va al ánodo (pata larga). El cátodo va a GND a través de una resistencia de 220 Ω, lo que limita la corriente a unos 14 mA.

<img width="829" height="467" alt="imagen" src="https://github.com/user-attachments/assets/b1af5d28-d6f1-4c75-be2c-ceef7d8b3e3e" />


---

## 8. Implementación en OpenPLC

El programa Ladder se replicó en **OpenPLC Editor**, se compiló para **Arduino UNO** y se cargó por el puerto USB.

**Variables con dirección física**

<img width="1422" height="373" alt="imagen" src="https://github.com/user-attachments/assets/202df57b-f230-41b6-a4d6-37ee68a423c4" />



```

En OpenPLC las salidas `LOW` y `HIGH` se renombraron a `lvlLOW` y `lvlHIGH`, porque `LOW` y `HIGH` son palabras reservadas del entorno de Arduino y pueden generar conflictos al compilar.

**Redes:** las redes 1 a 4 son iguales a las de CODESYS. La red 5 se implementó con la forma simplificada de la sección 3, que solo requiere dos paralelos de un contacto conectados en serie:

```
      TOPOVERFLOW        MIDDLE
|-----+--| |--+-------+--|/|--+--------( ERROR )
      |       |       |       |
      +--| |--+       +--|/|--+
         MIDDLE        MINIMUMFILL
```

**Configuración de pines:** por defecto, OpenPLC asigna al Arduino UNO solo 4 salidas digitales (pines 7, 8, 12 y 13), así que la dirección `%QX0.4` no existiría. En la tabla *Pin Mapping* de la configuración de la placa se definieron manualmente las 8 asignaciones:

| Pin | Tipo | Dirección | Alias |
| :-: | --- | :-: | --- |
| 2 | Digital Input | %IX0.0 | MINIMUMFILL |
| 3 | Digital Input | %IX0.1 | MIDDLE |
| 4 | Digital Input | %IX0.2 | TOPOVERFLOW |
| 8 | Digital Output | %QX0.0 | CORRECT |
| 9 | Digital Output | %QX0.1 | LOW |
| 10 | Digital Output | %QX0.2 | HIGH |
| 11 | Digital Output | %QX0.3 | EMPTY |
| 12 | Digital Output | %QX0.4 | ERROR |

**Carga:**

1. Se seleccionó **Arduino Uno** como placa y el puerto **COM7**.
2. El programa compiló sin errores y la primera carga terminó con el mensaje *Arduino upload complete*.
3. Al revisar las redes se encontró un error en la red 3 (TOPOVERFLOW sin negar en la red de CORRECT), que se corrigió.
4. Al intentar cargar la versión corregida desde el depurador, la carga falló con el error `cannot open port COM7: Access is denied`. El puerto seguía ocupado por la sesión de monitoreo abierta en el editor. Para cargar correctamente hay que desconectar la sesión (*Disconnect*), reconectar el USB y volver a subir el programa.

<img width="1463" height="488" alt="imagen" src="https://github.com/user-attachments/assets/261e6bd5-6cbd-4344-a751-64c342de98a4" />


<img width="1462" height="542" alt="imagen" src="https://github.com/user-attachments/assets/e6f43dc1-1282-402d-8d51-cf04fdae63ec" />

<img width="1460" height="591" alt="imagen" src="https://github.com/user-attachments/assets/e87a33ab-d257-4f59-a819-632afc4cbb1c" />

---

## 9. Pruebas en hardware

**Resultado:** el montaje parece estar correctamente cableado, pero el sistema no funcionó en hardware. Ningún LED se encendió, ni siquiera EMPTY, que debería activarse sin presionar ningún pulsador.

**Verificaciones realizadas**

| Verificación | Resultado |
| --- | --- |
| Protoboard probada previamente con un LED y 5V | ✅ Funciona |
| Riel de GND de las resistencias de los LEDs conectado al GND del Arduino | ✅ Conectado |
| Cableado de pulsadores, LEDs y resistencias revisado contra la asignación de pines | ✅ Aparentemente correcto |
| Arduino alimentado por USB (LED ON encendido) | ✅ |
| Compilación del programa en OpenPLC | ✅ Sin errores |
| Comunicación del editor con el Arduino (Modbus RTU por COM7) | ✅ Conectado |
| LEDs encendiendo según la lógica | ❌ Ningún LED enciende |

**Posibles causas pendientes de descartar**

- La versión corregida del programa no quedó cargada en el Arduino, porque la última carga falló por el puerto COM ocupado.
- Algún cable de salida no llega al pin esperado (8 a 12) o algún LED quedó con la polaridad invertida.
- La asignación de pines de OpenPLC no se aplicó como se esperaba en el firmware.

Como siguiente paso se propone cargar un programa de prueba directamente desde el Arduino IDE que encienda los pines 8 a 12 en secuencia. Esto permite separar un problema de cableado de uno de configuración en OpenPLC.

| Prueba | Pulsadores presionados | LED esperado | Resultado |
| --- | --- | --- | :-: |
| Tanque vacío | Ninguno | EMPTY | ❌ |
| Nivel bajo | MINIMUMFILL | LOW | ❌ |
| Nivel correcto | MINIMUMFILL + MIDDLE | CORRECT | ❌ |
| Desbordamiento | Los tres | HIGH | ❌ |
| Falla de sensor | Solo MIDDLE | ERROR | ❌ |


---

## 10. Conclusiones

- La lógica Ladder permite traducir directamente las ecuaciones booleanas a contactos y bobinas, lo que facilita verificar el diseño contra la tabla de verdad.
- La simulación en CODESYS, junto con la HMI, permitió validar las 8 combinaciones antes de tocar el hardware. Esto redujo los errores en el montaje.
- La simplificación algebraica de la señal de ERROR dio un circuito equivalente y más fácil de dibujar, y muestra que una misma función lógica admite varias implementaciones.
- La implementación en OpenPLC con Arduino UNO compiló correctamente y requirió ajustar la asignación de pines para obtener las 5 salidas digitales. Sin embargo, en hardware los LEDs no respondieron a pesar de que el cableado parece correcto, por lo que la validación física quedó pendiente. La lógica sí quedó validada en la simulación de CODESYS.
- La experiencia mostró la importancia de verificar cada etapa por separado (cableado, carga del firmware y configuración de pines) para aislar fallas en la integración entre software y hardware.
- La señal de ERROR agrega diagnóstico al sistema: detecta lecturas imposibles en lugar de mostrar un estado falso del tanque.

---

## 11. Referencias

1. CODESYS GmbH, *CODESYS Development System*. Disponible en: https://www.codesys.com
2. OpenPLC Project, *OpenPLC Editor y Runtime*. Disponible en: https://autonomylogic.com
3. Arduino, *Arduino UNO Rev3*. Disponible en: https://docs.arduino.cc/hardware/uno-rev3
