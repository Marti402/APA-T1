# 05 · Plan del proyecto (pasos 5 a 8)

*Cómo se van a hacer el diseño, los documentos, la tramitación y el cierre. Los plazos se desarrollan con el Gantt del Tema 1; el presupuesto y los riesgos, con el Tema 3.*

## 5.1 Paso 5 · Diseño y cálculo

Regla: **cada cálculo cita el requisito que comprueba (RQ-xx) y muestra datos, método, resultado y margen.**

| Bloque | Cálculos / simulaciones previstos | Requisitos |
|---|---|---|
| Previo de micro | Ruido (EIN) a partir de la tensión y la corriente de ruido del amplificador, impedancia de fuente 150 Ω; ganancia; margen de entrada | RQ-03, RQ-04 |
| Phantom 48 V | Convertidor elevador, regulación, rizado, corriente con 4 canales a 10 mA, protección contra cortocircuito | RQ-10 |
| Cadena de canal y buses | Diagrama de niveles (*gain structure*): nivel nominal, margen hasta recorte, suelo de ruido en cada punto | RQ-05 a RQ-09 |
| Ecualizador | Simulación SPICE de respuesta y fase de cada banda | RQ-06 |
| Salidas | Excursión de salida con ±12 V, carga 600 Ω, protección | RQ-07 |
| Conversión y DSP | Selección de códec AD/DA, cálculo de rango dinámico, presupuesto de MIPS y memoria del DSP | RQ-11, RQ-16 |
| USB | Topología USB Audio 2.0, tamaño de buffer y latencia | RQ-12 a RQ-14 |
| Alimentación | Balance de potencias (audio + digital + phantom + LEDs) frente a 15 V × 1,5 A; disipación y temperatura | RQ-20, RQ-21, RQ-26 |
| PCB y CEM | Plan de masas analógica/digital, filtrado de entradas/salidas, apantallamiento pin 1 (AES48), pre-ensayo de emisiones | RQ-15, RQ-22 a RQ-24 |
| Firmware | Arranque seguro y actualización firmada | RQ-28 |

**Ejemplo del formato que debe tener cada cálculo (Anexo de cálculos):**

> **C-03 · Ruido del previo (comprueba RQ-03)**
> Datos: amplificador con eₙ = [ ] nV/√Hz, iₙ = [ ] pA/√Hz; Rₛ = 150 Ω; B = 22 Hz–22 kHz; T = 290 K.
> Método: suma cuadrática del ruido térmico de Rₛ y los ruidos de tensión y de corriente referidos a la entrada.
> Resultado: EIN = [ ] dBu. Requisito: ≤ −127 dBu. **Margen: [ ] dB.**

## 5.2 Paso 6 · Documentos (estructura UNE 157001)

| Nº | Documento | Contenido previsto para el MX-12 |
|---|---|---|
| 0 | Índice general | Lista de todos los documentos, coincidiendo con lo entregado |
| 1 | Memoria | Objeto, alcance, antecedentes, normas aplicadas (doc. 03), requisitos (doc. 04), solución adoptada y justificación frente a cada requisito, resultados de ensayos |
| 2 | Anexos | A1 Cálculos (C-xx) · A2 Simulaciones · A3 Informes de ensayo propios y de laboratorio · A4 Hojas de datos de componentes críticos · A5 Declaraciones RoHS/REACH de proveedores · A6 Hoja de interfaces con mecánica y fuente · A7 Manual de usuario · A8 Matriz de trazabilidad requisito → cálculo → ensayo |
| 3 | Planos | Diagrama de bloques, esquemas eléctricos por bloque, diagrama de niveles, PCB (capas, serigrafía, ensamblaje), panel frontal y trasero, etiqueta de características, embalaje |
| 4 | Pliego de condiciones | Calidades de componentes (tolerancias, proveedores alternativos aprobados), condiciones de fabricación (IPC-A-610 clase 2), **pruebas de aceptación en línea** (al 100 %: funcional, ruido, phantom; por muestreo: THD+N, respuesta) y quién las hace |
| 5 | Estado de mediciones | BOM con cantidades por unidad; operaciones de montaje y prueba |
| 6 | Presupuesto | Coste de prototipos, preserie (50 u) y coste unitario en serie; honorarios de ingeniería; ensayos de laboratorio |
| — | Expediente técnico CE | Se compone a partir de los documentos anteriores + Declaración UE de Conformidad |

> No hay obra, así que **no** se redactan estudio de seguridad y salud (RD 1627/1997) ni de gestión de residuos de construcción (RD 105/2008). Sí se incluye en la memoria la gestión al final de vida del producto (RAEE).

**Prevalencia:** pliego y planos > anexos > memoria.

## 5.3 Paso 7 · Tramitación (evaluación de la conformidad)

No se presenta ante ninguna administración para su aprobación. La tramitación es la **evaluación de la conformidad para el marcado CE**, desarrollada paso a paso (CE-1 a CE-13) en el documento [06 · Marcado CE](06_Marcado_CE.md). En resumen:

1. **Análisis de riesgos** y matriz de requisitos esenciales → normas → ensayos.
2. **Ensayos en laboratorio acreditado** (CEM y seguridad) con la configuración exacta que se vende: misma fuente, mismo cable USB, firmware congelado.
3. **Expediente técnico** completo.
4. **Declaración UE de Conformidad** única — la redacta el técnico y la **firma el fabricante** (cliente). Cita las Directivas 2014/30/UE y 2011/65/UE y las normas armonizadas aplicadas con su versión.
5. **Marcado CE** en el producto, el embalaje y las instrucciones, antes de la primera venta.
6. **Registro del productor** en el Registro Integrado Industrial, sección de AEE (RD 110/2015), y adhesión a un sistema de gestión RAEE y de envases — lo hace el cliente.
7. **Firma del proyecto** por partes (doc. 02 §2.4) y **visado colegial** voluntario si el cliente lo pide (RD 1000/2010).
8. Si el CRA ya es exigible en la fecha de comercialización: evaluación de ciberseguridad, que también forma parte del marcado CE.

## 5.4 Paso 8 · Fabricación y cierre

| Fase | Actividad | Documento de salida |
|---|---|---|
| Prototipo 1 (EVT) | Montaje manual, verificación funcional, medidas de prestaciones | Informe de ensayos de prestaciones rev. A |
| Prototipo 2 (DVT) | Correcciones, pre-ensayo CEM, envío a laboratorio | Informes de laboratorio |
| Preserie (PVT, 50 u) | Fabricación por subcontratista con el pliego; pruebas de aceptación en línea | Acta de pruebas de la preserie |
| Cierre | Comparar cada RQ con su resultado (matriz de trazabilidad) | **Declaración UE de Conformidad firmada**, expediente técnico archivado, manual, documentación entregada al cliente |

## 5.5 Planificación inicial (base para el Gantt del Tema 1)

| Fase | Duración estimada | Depende de |
|---|---|---|
| F1 · Encargo, competencia, normativa, requisitos (docs 01–04) | 2 semanas | — |
| F2 · Arquitectura y diagrama de niveles | 2 semanas | F1 (H1) |
| F3 · Esquemas y simulación | 4 semanas | F2 |
| F4 · PCB y coordinación mecánica | 3 semanas | F3 + carcasa |
| F5 · Firmware DSP y USB | 6 semanas (en paralelo con F3–F6) | F2 |
| F6 · Prototipo 1, medidas | 3 semanas | F4 |
| F7 · Prototipo 2, pre-ensayo CEM | 4 semanas | F6 |
| F8 · Laboratorio acreditado | 3–4 semanas (plazo de reserva del laboratorio) | F7 |
| F9 · Documentación UNE 157001 + expediente técnico | 3 semanas (empieza en F6) | F6–F8 |
| F10 · Preserie y cierre | 4 semanas | F8, F9 |

**Camino crítico probable:** F2 → F3 → F4 → F6 → F7 → F8 → F10 (≈ 6 meses). La feria (H3) debe caer después de F6.

## 5.6 Riesgos iniciales (desarrollar con el Tema 3)

| ID | Riesgo | Prob. | Impacto | Respuesta |
|---|---|---|---|---|
| R-01 | Falla la CEM en laboratorio (emisiones del USB/DSP) | Media | Alto (repetir ensayo, rediseñar PCB) | Pre-ensayo propio con margen de 6 dB (RQ-22); plan de masas revisado |
| R-02 | Ruido digital audible en la salida | Media | Alto | Separación de planos, filtrado, RQ-15 medido en el prototipo 1 |
| R-03 | Coste de BOM por encima del objetivo | Alta | Medio | Revisión de coste en cada revisión de diseño; componentes alternativos en el pliego |
| R-04 | Falta de stock de códec o DSP | Media | Alto | Doble proveedor; reservar stock para la preserie |
| R-05 | El cliente pide Bluetooth tarde | Media | Alto (Directiva RED, nuevos ensayos) | Decidir antes de H1 (doc. 04, §4.5) |
| R-06 | Cambio de normas armonizadas durante el proyecto | Baja | Medio | Verificar la lista del DOUE antes de F8 |
| R-07 | Retraso de la carcasa (técnico ajeno) | Media | Medio | Hoja de interfaces firmada en H1; maqueta impresa en 3D |
| R-08 | Firmar una parte fuera de mis atribuciones (mecánica, red eléctrica) | Baja | Alto (responsabilidad sin cobertura del seguro) | Reparto de firmas del doc. 02 §2.4 aceptado en H0 |
| R-09 | La edición de EN 62368-1 o EN 55032/55035 cambia antes de la Declaración | Media | Medio | Verificar la lista del DOUE antes de los ensayos (F8) y antes de firmar la Declaración |

## 5.7 Lista de comprobación antes de firmar (Tema 4, adaptada)

- [ ] El trabajo está dentro de la técnica de mi titulación y lo ajeno (carcasa, fuente, laboratorio) tiene responsable asignado.
- [ ] El expediente técnico está completo y la Declaración UE de Conformidad cita solo normas que dan presunción de conformidad en la fecha de firma.
- [ ] Estoy colegiado/a y mi seguro cubre el diseño de producto y su importe.
- [ ] La memoria lista las normas aplicadas, con su versión vigente verificada.
- [ ] Cada requisito RQ-xx tiene su cálculo o su ensayo, y cada cálculo muestra datos, método y margen.
- [ ] Memoria, planos, pliego, mediciones y presupuesto dicen lo mismo (misma BOM, misma revisión de PCB).
- [ ] El pliego define las pruebas de aceptación en línea y quién las hace.
- [ ] He hecho o supervisado yo el trabajo que firmo.
- [ ] El cliente sabe que la Declaración UE de Conformidad la firma él, y si quiere visado.
- [ ] Los equipos de medida tienen la calibración en vigor.
- [ ] Guardo copia firmada de todo lo entregado.
