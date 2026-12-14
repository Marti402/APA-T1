# 04 · Datos de partida y especificación de requisitos

*Paso 4 del método: datos de partida, mediciones previas y condicionantes. Aquí cada deseo del cliente se convierte en un requisito medible, y cada requisito se rastrea hasta el cliente (C) o hasta una norma (N) del documento [03](03_Mapa_normativo.md).*

## 4.1 Datos de partida

| Dato | Valor / fuente |
|---|---|
| Briefing del cliente | Ver [01 · Encargo](01_Encargo.md), §1.3 |
| Usuario objetivo | Músicos, pequeñas salas, *streamers*, estudio doméstico |
| Mercado | Unión Europea (lanzamiento en España) |
| Precio de venta objetivo | < 300 € PVP → coste de fabricación (BOM + montaje) objetivo ≤ [90] € |
| Volumen | Preserie 50 u; serie estimada [2.000] u/año |
| Productos de referencia (análisis competitivo) | 3 mesas compactas de 10–12 canales con USB del mercado (a medir en laboratorio como referencia: ruido, THD+N, latencia USB) |
| Proveedores homologados | Lista del cliente (N-CLI-03) |
| Fabricación | Montaje SMD por subcontratista; potenciómetros y conectores THT |
| Instrumentación disponible | Analizador de audio [modelo], calibración en vigor hasta [fecha]; osciloscopio; fuente de laboratorio |

## 4.2 Condicionantes

- **Alimentación:** fuente externa certificada de **15 V DC, ≥ 1,5 A**, conector bloqueable. Conversión interna a ±12 V (audio), 3,3 V/1,2 V (digital) y 48 V (phantom).
- **Tamaño y peso:** el cliente quiere que «quepa en una mochila» → caja ≤ 300 × 250 × 80 mm, ≤ 2,0 kg.
- **Uso en directo:** golpes, polvo, cables tirados; conectores atornillados al chasis, no solo a la PCB.
- **Coexistencia analógico/digital:** el ruido del DSP y del USB no debe llegar a los previos (plan de masas).
- **Coste:** cada decisión de componentes se compara con el objetivo de BOM.

## 4.3 Especificación funcional (resumen)

| Bloque | Descripción |
|---|---|
| Entradas mono (CH1–4) | Combo XLR/jack TRS, previo de micrófono, phantom 48 V conmutable, filtro paso-alto 80 Hz, insert no |
| Entradas estéreo (CH5/6 a CH11/12) | 4 pares jack TRS balanceados, ganancia de línea |
| Ecualizador | 3 bandas por canal (graves shelving, medios semiparamétrico en mono, agudos shelving) |
| Envíos | 1 envío auxiliar (monitores) prefader + 1 envío a efectos postfader por canal |
| Efectos | DSP con 16 presets (reverb, delay, chorus) y retorno a mezcla |
| Interfaz USB | USB-C, USB Audio Class 2.0: 4 entradas al ordenador (CH1–2 directos + mezcla estéreo) y 2 salidas (retorno al canal 11/12 o al bus de monitores) |
| Salidas | Main L/R en XLR balanceado, monitor en jack TRS, cascos con control de nivel propio |
| Medición | Vúmetro LED de 12 segmentos estéreo + indicador de pico por canal |

## 4.4 Requisitos trazables

Origen: **C** = cliente (§1.3 del encargo) · **N** = norma (ID del doc. 03).
Verificación: **Cál** = cálculo · **Sim** = simulación · **Ens** = ensayo propio · **Lab** = laboratorio acreditado · **Ins** = inspección · **Doc** = revisión documental.

### Prestaciones de audio

| ID | Requisito | Valor objetivo | Origen | Verificación | Método |
|---|---|---|---|---|---|
| RQ-01 | Nº de entradas de micrófono con previo | 4 | C (1) | Ins | — |
| RQ-02 | Nº de entradas estéreo de línea | 4 | C (1) | Ins | — |
| RQ-03 | Ruido equivalente de entrada del previo (EIN), 150 Ω, 22 Hz–22 kHz, ganancia máx. | ≤ −127 dBu (no ponderado) | C (4) | Sim + Ens | IEC 60268-3 (N-TEC-01) |
| RQ-04 | Rango de ganancia del previo | ≥ 50 dB (de +10 a +60 dB) | C (1) | Cál + Ens | IEC 60268-3 |
| RQ-05 | THD+N entrada mic → main out, 1 kHz, +4 dBu, 22 kHz BW | ≤ 0,005 % | C (4) | Sim + Ens | IEC 60268-3 |
| RQ-06 | Respuesta en frecuencia mic → main out | 20 Hz–20 kHz, ±0,5 dB | C (4) | Sim + Ens | IEC 60268-3 |
| RQ-07 | Nivel máximo de salida main (XLR, carga 600 Ω) | ≥ +22 dBu | C (4) | Cál + Ens | IEC 60268-3 |
| RQ-08 | Ruido de la mezcla principal (faders a 0 dB, canales a −∞) | ≤ −85 dBu | C (4) | Ens | IEC 60268-3 |
| RQ-09 | Diafonía entre canales adyacentes a 1 kHz | ≤ −80 dB | C (4) | Ens | IEC 60268-3 |
| RQ-10 | Alimentación phantom | 48 V ± 4 V, 2 × 6,81 kΩ, ≥ 10 mA por canal con los 4 activos | N-TEC-03 | Cál + Ens | IEC 61938 |
| RQ-11 | Rango dinámico de la conversión AD, ponderado A | ≥ 108 dB | C (2, 4) | Ens | AES17 (N-TEC-02) |
| RQ-12 | Frecuencias de muestreo USB | 44,1 / 48 / 96 kHz, 24 bit | C (2) | Ens | — |
| RQ-13 | Latencia de ida y vuelta USB a 48 kHz, buffer 64 muestras | ≤ 6 ms | C (2) | Ens | Bucle de retorno medido |
| RQ-14 | Funcionamiento sin drivers | Windows 10/11, macOS ≥ [13], iOS, Linux | C (2), N-TEC-04 | Ens | USB Audio Class 2.0 |
| RQ-15 | Ruido audible del DSP/USB en la salida (tonos, «zumbido digital») | Ninguna componente espuria > −100 dBu | C (4) | Ens | FFT de la salida en silencio |
| RQ-16 | Presets de efectos | 16, conmutación sin clics audibles | C (3) | Ens | Escucha + osciloscopio |

### Seguridad, CEM y medio ambiente

| ID | Requisito | Valor objetivo | Origen | Verificación | Método |
|---|---|---|---|---|---|
| RQ-20 | Seguridad del producto | Análisis de riesgos según el GPSR; todas las fuentes de energía de la mesa en clase ES1/PS1 según EN 62368-1 | N-EU-05, N-UNE-04 | Cál + Lab | EN 62368-1 |
| RQ-21 | Temperatura de superficies accesibles | Dentro de los límites de EN 62368-1 para partes tocadas, a 35 °C ambiente | N-UNE-04 | Ens + Lab | EN 62368-1 |
| RQ-22 | Emisiones electromagnéticas | EN 55032 **clase B** con margen ≥ 6 dB en pre-ensayo | N-EU-01, N-UNE-01 | Ens (pre-ensayo) + Lab | EN 55032 |
| RQ-23 | Inmunidad electromagnética | EN 55035, criterios de funcionamiento para audio de la norma | N-EU-01, N-UNE-02 | Lab | EN 55035 |
| RQ-24 | ESD en conectores y controles | ±4 kV contacto / ±8 kV aire sin daño ni reinicio del DSP | N-UNE-02 | Ens + Lab | IEC 61000-4-2 |
| RQ-25 | Sustancias restringidas | Todos los componentes con declaración RoHS, SVHC de REACH y POP | N-EU-02, N-EU-07, N-EU-08 | Doc | EN IEC 63000 |
| RQ-26 | Fuente externa | Marcado CE del proveedor (Baja Tensión, CEM, RoHS), nivel de eficiencia del Reg. 2019/1782 y vendida con la marca de su fabricante | N-EU-03, N-EU-09 | Doc | DoC y certificado del proveedor |
| RQ-27 | Consumo en espera/apagado | Interruptor de encendido físico; consumo en apagado dentro del límite del Reg. 2023/826 | N-EU-10 | Ens | Medida con vatímetro |
| RQ-28 | Ciberseguridad del firmware | Actualización firmada, puertos de depuración cerrados en serie, plan de gestión de vulnerabilidades | N-EU-12 | Doc + Ens | CRA (obligatorio desde 11/12/2027) |
| RQ-29 | Nivel en la salida de cascos | Advertencia de riesgo auditivo en el manual; nivel máximo justificado en el análisis de riesgos | N-EU-05 | Doc + Ens | Análisis de riesgos |

### Producto, marcado y documentación

| ID | Requisito | Valor objetivo | Origen | Verificación | Método |
|---|---|---|---|---|---|
| RQ-30 | Dimensiones y peso | ≤ 300 × 250 × 80 mm, ≤ 2,0 kg | C (1) | Ins | Medida |
| RQ-31 | Robustez de conectores | Fijados al panel; 500 inserciones sin fallo | C (1) | Ens | Ensayo de ciclos |
| RQ-32 | Coste de fabricación | ≤ [90] € por unidad a [2.000] u/año | C (5) | Cál | BOM + oferta de montaje |
| RQ-33 | Marcado en el producto | CE (≥ 5 mm), símbolo RAEE, fabricante y dirección postal y electrónica, modelo, nº de serie, datos de alimentación (ver doc. 06 §6.6) | N-MC-01, N-EU-01, N-EU-05, N-EU-06 | Ins | — |
| RQ-34 | Instrucciones y seguridad | En castellano y catalán (y lenguas de cada país de venta) | N-EU-05, N-ES-08, N-CAT-01 | Doc | — |
| RQ-35 | Expediente técnico y Declaración UE de Conformidad | Completo según doc. 06 §6.4–6.5 y archivado 10 años desde la última unidad comercializada | N-EU-01, N-EU-02, N-MC-02 | Doc | — |
| RQ-36 | Embalaje | Conforme a PPWR y RD 1055/2022, con etiquetado de reciclaje | N-EU-14, N-ES-04 | Doc | — |
| RQ-38 | Conformidad de la producción | Pruebas en línea y control de cambios que aseguren que cada unidad es igual a la ensayada | N-EU-01 (módulo A) | Doc + Ens | Pliego de condiciones |
| RQ-37 | Plazos | Prototipo para la feria [fecha]; preserie [fecha] | C (6) | — | Gantt |

## 4.5 Pendiente de decidir con el cliente (antes de H1)

1. Quién será el fabricante legal que firma la Declaración UE de Conformidad, y si se fabrica dentro o fuera de la UE (si es fuera, hace falta importador).
2. ¿Bluetooth para reproducir música? Si se añade, aplica la Directiva RED (N-EU-04) con sus requisitos de ciberseguridad: más coste, más ensayos, más plazo.
3. Fechas reales de feria y preserie.
4. Objetivo de coste definitivo.
5. Mercados de venta (idiomas del manual y sistemas RAEE de cada país).
