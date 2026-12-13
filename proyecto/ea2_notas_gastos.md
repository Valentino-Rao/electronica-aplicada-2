# Gastos: ecualizador (EA2–TD2) y amplificador del TP4

Pagó todo Valentino, salvo el Uber de las puntas del osciloscopio, que pagó Agustín Braida. Comprobantes en `comprobantes/` (tienen CUIL, CVU y domicilio: no van al repo). Montos en pesos.

## Resumen

| | Ecualizador | TP4 | Total |
|---|---:|---:|---:|
| Componentes | 50.135 | 20.270 | 70.404 |
| Fresado CNC | 40.000 | 20.000 | 60.000 |
| Uber de las puntas del osciloscopio (pagó Braida) | 10.750 | — | 10.750 |
| **Total** | **100.885** | **40.270** | **141.154** |

Valentino transfirió $130.396 y Braida pagó el Uber ($10.750). Alfa redondeó para abajo las dos compras ($4,11 y $4,25).

Reparto por placa: los conectores y cables de Alfa del 11/11, que sirven para las dos placas, y la tira macho de Electrocomponentes van mitad y mitad. Las 45 resistencias del 13/11 se reparten según la lista: 2 de 18 son del TP4. El preset de 5K que sobra va al TP4.

## División

Cada placa se divide entre los integrantes de su grupo. Pedro, Tomás y Valentino están en los dos grupos.

- **TP4 (prácticos de EA2):** Pedro Ernst, Tomás Polizze y Valentino Rao. Alejo López Demichelis está solo en la parte teórica, así que no entra. $40.270 / 3 = **$13.423** cada uno.
- **Ecualizador (proyecto EA2–TD2):** Pedro Ernst, Tomás Polizze, Valentino Rao y Agustín Braida. Agustín paga su cuarto completo, aunque cursa solo TD2. $100.885 / 4 = **$25.221** cada uno. El Uber se reparte entre los cuatro y a Agustín se le descuenta de lo que debe.

| Integrante | TP4 | Ecualizador | Total | Ya pagó | Le debe a Valentino |
|---|---:|---:|---:|---:|---:|
| Pedro Ernst | 13.423 | 25.221 | 38.644 | — | 38.644 |
| Tomás Polizze | 13.423 | 25.221 | 38.644 | — | 38.644 |
| Valentino Rao | 13.423 | 25.221 | 38.644 | 130.396 | — |
| Agustín Braida | — | 25.221 | 25.221 | 10.750 (Uber) | 14.471 |
| **Total** | **40.270** | **100.885** | **141.154** | | **91.759** |

Lo que falta comprar (ver "Por comprar") se suma al ecualizador cuando se compre. Los $8 de redondeo de Alfa no se reparten.

Documento para compartir con el grupo, con los comprobantes y los datos personales tapados: `gastos_ecualizador_tp4.pdf` (fuentes en `documento/`).

## Pagos

| Fecha | A quién | Qué | Comprobante | Monto |
|---|---|---|---|---:|
| 11/11/2026 12:55 | Electrocomponentes | Pedido web #19780, 23 ítems | Mercado Pago, op. 189041814818 | 12.566 |
| 11/11/2026 14:51 | Alfa Componentes Electrónicos | Factura B 0010-00021427, 19 ítems | Transferencia, op. 189063911878 | 35.230 |
| 13/11/2026 11:52 | Alfa Componentes Electrónicos | Presupuesto 0010-00003026, 8 ítems (no hay ticket) | Transferencia, op. 189417322042 | 13.600 |
| 13/11/2026 12:02 | Adrián Mediavilla | 5 diodos Schottky a $1.800 (**1N5711 o 1N6263, a confirmar**) | Transferencia, op. 188346892499 | 9.000 |
| | Fresado CNC | Placa del TP4 | sin comprobante | 20.000 |
| | Fresado CNC | Placa del ecualizador | sin comprobante | 40.000 |
| | | | **Total pagado por Valentino** | **130.396** |
| | Uber (pagó Agustín Braida) | Traer las puntas del osciloscopio | sin comprobante | 10.750 |

## Alfa, 11/11: factura B 0010-00021427

Contra el presupuesto 0010-00003022 de ese día, Alfa no entregó dos cosas:
- **Los 2 jacks:** se compraron el 13/11.
- **El poliéster de 1 nF:** era un error, porque C3 lleva 1 µF, y lo cambiaron por el de 1 µF.

Agregaron un BC547 y un preset de 5K.

| Código | Descripción | Cant. | Unitario | Importe | Va en |
|---|---|---:|---:|---:|---|
| 16693 | TL084 operacional cuádruple | 4 | 1.546,05 | 6.184,20 | Ecualizador U1–U4 |
| 6890 | BC337 | 3 | 143,55 | 430,65 | TP4 |
| 6789 | TIP122 | 1 | 980,10 | 980,10 | TP4 Q206 |
| 12975 | Mica TO-220 | 2 | 367,95 | 735,90 | TP4, TIP122 y TIP127 |
| 2888 | Niple TO-220 | 2 | 207,90 | 415,80 | TP4, TIP122 y TIP127 |
| 6610 | Poliéster 2,7 nF 100 V | 1 | 198,00 | 198,00 | Ecualizador C11 |
| 14004 | Pote 16S 100K lineal miñón | 3 | 1.529,55 | 4.588,65 | Ecualizador RV1–RV3 |
| 18067 | Perilla PER10/G gris | 3 | 1.090,65 | 3.271,95 | Ecualizador |
| 527 | Bornera apilable 2 bornes (B2P) | 1 | 499,95 | 499,95 | TP4 J110 (parlante) |
| 4060 | Tira hembra 1×40 | 1 | 828,30 | 828,30 | Ecualizador J5 y J6 (Blue Pill) |
| 17181 | Display OLED 0,96" I2C | 1 | 10.911,45 | 10.911,45 | Ecualizador |
| 2323 | WF2S macho | 4 | 113,85 | 455,40 | J1, J2 y J107, J109 |
| 8973 | WF3S macho | 2 | 151,80 | 303,60 | J4 y J108 |
| 9815 | HU2 hembra | 4 | 186,45 | 745,80 | Cables de alimentación |
| 9802 | HU3 hembra | 2 | 186,45 | 372,90 | Cable ecualizador → TP4 |
| 8909 | HUTL (terminales) | 20 | 118,80 | 2.376,00 | Cables (hacen falta 14) |
| 13181 | Preset 3296W 5K | 1 | 1.037,85 | 1.037,85 | Repuesto: el TP4 usa el de 1K |
| 6897 | BC547 | 1 | 171,60 | 171,60 | Ecualizador Q1 |
| 3833 | Poliéster 1 µF 100 V | 1 | 726,00 | 726,00 | Ecualizador C3 |
| | | **57** | | **35.234,10** | |

Los ítems suman $35.234,10 y la factura dice $35.234,11.

## Electrocomponentes, 11/11: pedido web #19780

Retirado en sucursal. Pagado por Mercado Pago.

| Descripción | Cant. | Importe | Va en |
|---|---:|---:|---|
| TL082CP | 1 | 895 | TP4 U201 |
| Zócalo DIP-14 | 4 | 564 | Ecualizador U1–U4 |
| Zócalo DIP-8 | 1 | 79 | TP4 U201 |
| BC547C | 1 | 65 | Repuesto |
| BC327-40 | 3 | 213 | TP4 Q203, Q204, Q209 |
| TIP127 | 1 | 1.554 | TP4 Q207 |
| 1N4007 | 4 | 140 | Ecualizador D1, D2 y TP4 D201, D202 |
| 1N4148 | 6 | 162 | Ecualizador D3, D5, D7, D9, D10, D12 (sin repuesto) |
| Poliéster 4,7 nF 100 V | 6 | 756 | Ecualizador C4–C9 |
| Poliéster 6,8 nF 400 V | 1 | 194 | Ecualizador C10 |
| Poliéster 10 nF 100 V | 3 | 378 | Ecualizador C19, C21, C23 |
| Poliéster 100 nF 250 V | 3 | 591 | TP4 C201, C202, C204 |
| Poliéster 220 nF 100 V | 1 | 310 | Ecualizador C24 |
| Poliéster 470 nF 250 V | 3 | 1.185 | Ecualizador C18, C20, C22 |
| Poliéster 470 nF 400 V | 1 | 918 | TP4 C207 |
| Electrolítico 47 µF 25 V | 2 | 128 | Ecualizador C1, C2 |
| Electrolítico 470 µF 25 V | 2 | 368 | TP4 C205, C206 |
| Cerámico 100 nF | 9 | 837 | Ecualizador C12–C17, C25–C27 |
| Cerámico 100 pF | 1 | 99 | TP4 C203 |
| Preset 3296W 1K | 1 | 2.517 | TP4 RV201 |
| Tira hembra 1×4 | 1 | 152 | Ecualizador J7 (OLED) |
| Tira macho 1×40 | 1 | 407 | Ecualizador J8 y TP4 JP201, JP202 (usan 9 pines) |
| Mini jumper | 2 | 54 | TP4 JP201, JP202 |
| | | **12.566** | |

## Alfa, 13/11: presupuesto 0010-00003026 (no hay ticket)

| Código | Descripción | Cant. | Unitario | Importe | Va en |
|---|---|---:|---:|---:|---|
| 6890 | BC337 | 3 | 143,55 | 430,65 | TP4 (completa los 4; sobran 2) |
| 6897 | BC547 | 3 | 171,60 | 514,80 | Repuestos |
| 3460 | Resistencias 1/4 W carbón 5 % | 45 | 123,75 | 5.568,75 | Las 18 de la lista y repuestos (abajo) |
| 17858 | 0,47 Ω 2 W | 2 | 816,75 | 1.633,50 | TP4 R209, R210 |
| 17764 | 10 Ω 1 W | 1 | 470,25 | 470,25 | TP4 R213 |
| 7483 | 8,2 Ω 10 W cementada | 1 | 2.498,10 | 2.498,10 | TP4, carga de prueba |
| 8386 | Jack 3,5 mm JK-3525 | 2 | 829,95 | 1.659,90 | Ecualizador J3 y TP4 J201 (con cablecitos) |
| 4060 | Tira hembra 1×40 | 1 | 828,30 | 828,30 | Repuesto: la 1×4 de Electrocomponentes ya cubría el OLED |
| | | **58** | | **13.604,25** | |

Lista de resistencias pedida: 3k, 6k2, 33k ×3, 47k, 68k ×3, 82k, 100k ×2, 120k ×4 y 1M ×2. Son 18, y las demás hasta 45 son repuestos. Todas son de carbón al 5 %. Las dos únicas E24 de la lista no las tenían: en lugar de la **6k2** dieron una **6k8**, y en lugar de la **3k**, una **3k3**.

## Diodos Schottky, 13/11 (Adrián Mediavilla)

5 diodos: 3 van en D4, D6 y D8 del ecualizador y 2 quedan de repuesto. El tipo está a confirmar leyendo el vidrio ("5711" o "6263"). Para el circuito da igual; solo cambia el valor en el esquemático.

## Resistencias de los cajones

10k ×17, 22k ×8, 100 Ω ×3, 1k ×2, 390 Ω ×2, 2k2 ×2, 2k7 (para R208), 12k, 1k5, 27k y 6k8.

Ya los tenía: Blue Pill, pulsador, LED rojo, disipador y grasa térmica.

## Resistencias que tienen que ser del 1 %

Son 14. Fijan los dos números que el anteproyecto pide medir: al menos ±10 dB por banda, y que el LED de recorte dispare con 5,6 V pico a la salida del TP4.

| Placa | Resistencias | Valor | Cant. | De dónde | Por qué |
|---|---|---|---:|---|---|
| Ecualizador | R13–R18 (realce/corte) y R22 (sumador) | 22k | 7 | Cajones | Rango de ±10 dB |
| Ecualizador | R19, R20, R21 (sumador) | 10k | 3 | Cajones | Rango de ±10 dB y planitud |
| Ecualizador | R34 (umbral del recorte) | 82k | 1 | **Comprar** (la de Alfa es del 5 %) | 5,6 V pico |
| Ecualizador | R35 (umbral del recorte) | 6k2 | 1 | **Comprar** | 5,6 V pico |
| TP4 | R205, R206 (ganancia 4,97) | 27k y 6k8 | 2 | Cajones | 5,6 V pico (el detector mira la entrada del TP4) |

**Monte Carlo del ecualizador**, con 100 placas simuladas en cada caso y capacitores del 5 % (el anteproyecto pide al menos −10 dB de corte por banda):

| Caso | Peor corte de medios a 1 kHz | Placas que no llegan a −10 dB | Ondulación con los potes al medio |
|---|---:|---:|---:|
| Todas al 1 % | −10,45 dB | 0 | 0,55 dB |
| Solo esas 10 al 1 % | −10,29 dB | 0 | 0,96 dB |
| Todas al 5 % | −9,96 dB | 2 | 1,48 dB |

**Umbral del recorte a la salida del TP4**, en el peor caso de R34, R35, R205 y R206:

| Las 4 resistencias | Umbral | Potencia en 8 Ω |
|---|---|---|
| Al 5 % | 4,7 a 6,6 V pico | 1,4 a 2,8 W |
| Al 1 % | 5,4 a 5,8 V pico | 1,8 a 2,1 W |

**Las demás pueden ser del 5 %.**
- Los filtros se corren como mucho un 7 % en frecuencia, y los capacitores ya son del 5 %.
- En el TP4, la corriente de reposo se ajusta con el preset, y las fuentes de corriente y el limitador no necesitan precisión.
- El offset de salida lo pone el TL082, no las resistencias.

**Cómo distinguirlas:**
- **1 %:** metal film, casi siempre de cuerpo celeste, con 5 bandas y la última marrón. La de 22k es rojo, rojo, negro, rojo, marrón.
- **5 %:** carbón, cuerpo beige, 4 bandas y la última dorada.
- **Si no alcanzan las del 1 %:** medí con el tester y usá las que den dentro del 1 %: de 21,78k a 22,22k, y de 9,9k a 10,1k.

**Pote de medios (RV2):** el pote pesa más que las resistencias. Los potes son del ±20 %, y si el de medios mide 80k el corte queda en −9,9 dB aunque todas sean exactas. Medí los 3 entre las patas 1 y 3 y poné el de mayor valor en RV2. Con 85k o más, cumple.

## Por comprar

| Qué | Cant. | Va en |
|---|---:|---|
| 82k 1/4 W **1 %** metal film | 1 | Ecualizador R34 |
| 6k2 1/4 W **1 %** metal film | 1 | Ecualizador R35 |
| Si en los cajones no llegás: 22k, 10k, 27k y 6k8 **1 %** | hasta 7, 3, 1 y 1 | Ver la tabla del 1 % |

En Alfa te dieron carbón al 5 %: pedí metal film del 1 %. Los tornillos M3 para el TIP122 y el TIP127 los conseguís en casa.

## Pendiente

| Placa | Qué | Estado |
|---|---|---|
| Ecualizador | R35: dieron 6k8 | Va una 6k2 del 1 % (por comprar). La 6k8 de Alfa queda de repuesto |
| TP4 | R208: dieron 3k3 | Va la 2k7 de los cajones (abajo) |
| Ecualizador | Tipo de Schottky | Leer el vidrio |
| TP4 | 2 tornillos M3 con tuerca para el TIP122 y el TIP127 | Los consigue en casa |
| Las dos | Fresado CNC y Uber de Braida | Sin comprobante |

**R35 provisoria:** si querés probar antes de comprar la 6k2, una de 68k soldada en paralelo encima de la 6k8 da 6k18. Con dos del 5 %, el umbral puede quedar corrido hasta un 10 %. La pata 1 de R35 se suelda también de arriba (ver el mapa de soldadura): soldala antes de agregarle la otra.

### R208, ajuste de la corriente de reposo (TP4)

R208 va en serie con el preset RV201 de 1K, entre la base y el emisor del multiplicador de Vbe (Q205). La corriente de reposo se ajusta con unos 3k4 en total: 3k más 400 Ω de preset.

| R208 | Rango con el preset | Preset para 3k4 |
|---|---|---:|
| 3k (diseño) | 3k a 4k | ≈ 400 Ω |
| 2k7 (rojo, violeta, rojo), de los cajones | 2k7 a 3k7 | ≈ 700 Ω |
| 3k3 (naranja, naranja, rojo), la que dio Alfa | 3k3 a 4k3 | ≈ 100 Ω |

Con la 3k3 el preset queda casi en la punta y, si los transistores piden un poco más de tensión, no llega a la corriente. Por eso conviene la 2k7, que puede ser del 5 %. Arrancá con el preset al máximo (1 kΩ, corriente mínima) y bajalo midiendo los 11,3 mV.

## Repuestos que quedan

- BC337 ×2, BC547 ×4 (uno es el BC547C) y Schottky ×2.
- Preset 3296W de 5K.
- Una tira hembra 1×40 entera y 31 pines de la tira macho.
- La 6k8, la 3k3 y la 82k de Alfa (las reemplazan la 2k7 y las del 1 %), más 27 resistencias de 1/4 W.
- De 1N4148, 1N4007 y capacitores no sobra nada.
