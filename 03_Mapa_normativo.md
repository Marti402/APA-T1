# 03 · Mapa normativo

*Paso 3 del método: lista las normas aplicables por niveles (europea, estatal, autonómica, municipal, UNE y pliego del cliente) y anota la versión vigente.*

> **Cómo leer este mapa.** Se han revisado **todas** las familias de legislación de producto que podrían afectar a una mesa de mezclas, también las que **no aplican**, indicando por qué. Así queda documentado que no se ha saltado ninguna. Las versiones son las conocidas a 30/11/2026; antes de firmar la Declaración UE de Conformidad hay que **verificar cada una** en EUR-Lex, BOE, DOGC y en la última lista de normas armonizadas del DOUE, y marcar la casilla «Verificado».

## 3.1 Idea clave: un producto con marcado CE, no una instalación

Una mesa de mezclas es un **producto que se comercializa**. No hay licencia ni aprobación administrativa previa: el **fabricante** demuestra la conformidad por **control interno de la producción (módulo A)**, redacta el **expediente técnico**, firma la **Declaración UE de Conformidad** y coloca el **marcado CE**. Después actúa la **vigilancia del mercado**. El procedimiento completo está en el documento [06 · Marcado CE](06_Marcado_CE.md).

**Decisión de diseño con efecto normativo.** La mesa se alimenta con una **fuente externa certificada de 15 V DC**. Toda la tensión dentro de la mesa (incluido el phantom de 48 V) queda por debajo de 75 V DC, por lo que la mesa **no entra en la Directiva de Baja Tensión**. Su seguridad se cubre con el **Reglamento general de seguridad de los productos (GPSR)**, usando EN 62368-1 como estado de la técnica. La fuente aporta su propio marcado CE (Baja Tensión, CEM, RoHS, ecodiseño). Condición: la fuente se vende **con la marca de su fabricante**; si el cliente la vende con su marca, pasa a ser fabricante de la fuente y asume sus obligaciones.

## 3.2 Marco general del marcado CE (Nuevo Marco Legislativo)

| ID | Norma | Qué exige al MX-12 | ¿Aplica? | Verificado |
|---|---|---|---|---|
| N-MC-01 | **Reglamento (CE) 765/2008** (acreditación; principios generales del marcado CE, arts. 30) | Reglas del marcado CE; los laboratorios de ensayo, acreditados (ENAC en España) | ✅ Sí | ☐ |
| N-MC-02 | **Decisión 768/2008/CE** (marco común de comercialización) | Obligaciones de fabricante, importador y distribuidor; módulos de evaluación (módulo A) | ✅ Sí (a través de cada directiva) | ☐ |
| N-MC-03 | **Reglamento (UE) 2019/1020** (vigilancia del mercado) | Operador económico responsable establecido en la UE (art. 4); cooperación con las autoridades | ✅ Sí | ☐ |
| N-MC-04 | **Guía azul** sobre la aplicación de la normativa de productos de la UE (Comunicación de la Comisión, edición 2022) | Interpretación: «introducción en el mercado», expediente técnico, kits y accesorios | ✅ Guía de referencia (no vinculante) | ☐ |

## 3.3 Directivas y reglamentos de producto (nivel europeo)

| ID | Norma | Qué exige al MX-12 | ¿Aplica? | Verificado |
|---|---|---|---|---|
| N-EU-01 | **Directiva 2014/30/UE** (compatibilidad electromagnética) | Requisitos esenciales de emisión e inmunidad (anexo I); módulo A (anexo II); DoC (anexo IV); CE | ✅ **Sí — da marcado CE** | ☐ |
| N-EU-02 | **Directiva 2011/65/UE** (RoHS) + **Directiva Delegada (UE) 2015/863** | Límites de 10 sustancias en materiales homogéneos; expediente técnico; DoC; CE | ✅ **Sí — da marcado CE** | ☐ |
| N-EU-03 | **Directiva 2014/35/UE** (Baja Tensión) | Equipos de 50–1000 V AC o 75–1500 V DC | ❌ No para la mesa (15 V DC). ✅ Sí para la fuente externa (la cumple su fabricante) | ☐ |
| N-EU-04 | **Directiva 2014/53/UE** (equipos radioeléctricos, RED) + **Reglamento Delegado (UE) 2022/30** | Solo si el equipo emite o recibe radio (Bluetooth, Wi-Fi) | ❌ No en la versión base. Si se añade Bluetooth, sustituye a la Directiva CEM y a la de Baja Tensión y exige además ciberseguridad (ver R-05) | ☐ |
| N-EU-05 | **Reglamento (UE) 2023/988** (seguridad general de los productos, GPSR) | Análisis interno de riesgos (art. 9), trazabilidad, datos del fabricante, instrucciones e información de seguridad en la lengua del país, persona responsable en la UE, notificación de accidentes | ✅ Sí — cubre los riesgos que no cubren las directivas (riesgo eléctrico, térmico, mecánico) | ☐ |
| N-EU-06 | **Directiva 2012/19/UE** (RAEE) | Símbolo del contenedor tachado; registro del productor en cada país; financiación de la gestión | ✅ Sí (obligación del cliente; el diseño pone el símbolo y facilita el desmontaje) | ☐ |
| N-EU-07 | **Reglamento (CE) 1907/2006** (REACH), art. 33 y anexo XVII | Informar de sustancias SVHC > 0,1 % en peso por artículo; restricciones del anexo XVII; notificación a la base SCIP de ECHA | ✅ Sí | ☐ |
| N-EU-08 | **Reglamento (UE) 2019/1021** (contaminantes orgánicos persistentes) | Prohibición de ciertos retardantes de llama en plásticos | ✅ Sí (declaración del proveedor de plásticos y cables) | ☐ |
| N-EU-09 | **Reglamento (UE) 2019/1782** (ecodiseño de fuentes de alimentación externas) | Eficiencia media y consumo sin carga de la fuente | ✅ Sí para la fuente (exigir al proveedor) | ☐ |
| N-EU-10 | **Reglamento (UE) 2023/826** (consumo en modo apagado y espera) | Límites de consumo en apagado/espera para equipos domésticos y de oficina, incluidos equipos de audio | ⚠️ Aplica si se vende a consumidores; diseñar para cumplirlo (RQ-27) | ☐ |
| N-EU-11 | **Reglamento (UE) 2024/1781** (ecodiseño de productos sostenibles, ESPR) | Marco; obligaciones solo cuando haya acto delegado para el producto | ⚠️ Sin acto delegado para equipos de audio a esta fecha. Vigilar | ☐ |
| N-EU-12 | **Reglamento (UE) 2024/2847** (ciberresiliencia, CRA) | Producto con elementos digitales y conexión de datos (USB, firmware actualizable): requisitos esenciales de ciberseguridad, gestión de vulnerabilidades, **también da marcado CE** | ⚠️ Notificación de vulnerabilidades desde 11/09/2026; **resto obligatorio desde 11/12/2027**. Diseñar ya para cumplirlo | ☐ |
| N-EU-13 | **Reglamento (UE) 2023/1542** (baterías) | Solo si se incluye pila o batería | ❌ No (sin pila de reloj ni batería). Si se añade, aplica | ☐ |
| N-EU-14 | **Reglamento (UE) 2025/40** (envases, PPWR) | Reciclabilidad, minimización y etiquetado del embalaje | ✅ Sí (cliente; el proyecto define el embalaje) | ☐ |
| N-EU-15 | **Directiva (UE) 2024/2853** (responsabilidad por productos defectuosos) | Responsabilidad objetiva del fabricante; incluye software y actualizaciones | ✅ Sí (transposición antes del 09/12/2026). Justifica guardar el expediente y el control de versiones | ☐ |
| N-EU-16 | **Directiva (UE) 2019/882** (accesibilidad de productos y servicios) | Lista cerrada de productos (ordenadores, terminales, lectores electrónicos…) | ❌ No: la mesa de mezclas no está en la lista | ☐ |
| N-EU-17 | **Reglamento (UE) 2023/1230** (máquinas) | Productos con partes móviles accionadas | ❌ No | ☐ |

## 3.4 Nivel estatal

| ID | Norma | Qué exige | ¿Aplica? | Verificado |
|---|---|---|---|---|
| N-ES-01 | **RD 186/2016** (compatibilidad electromagnética de equipos eléctricos y electrónicos) | Transposición de la Directiva 2014/30/UE | ✅ Sí | ☐ |
| N-ES-02 | **RD 219/2013** (restricciones de sustancias peligrosas en AEE) | Transposición RoHS | ✅ Sí | ☐ |
| N-ES-03 | **RD 110/2015** (RAEE) | Inscripción del productor en el Registro Integrado Industrial (sección AEE), sistema de responsabilidad ampliada, marcado | ✅ Sí (cliente) | ☐ |
| N-ES-04 | **RD 1055/2022** (envases y residuos de envases) | Responsabilidad ampliada del productor de envases | ✅ Sí (cliente) | ☐ |
| N-ES-05 | **Ley 21/1992, de Industria** | Seguridad de los productos industriales; régimen sancionador | ✅ Sí | ☐ |
| N-ES-06 | **RD 1801/2003** (seguridad general de los productos) | Vigente solo **de forma residual** en lo que no desplace el Reglamento 2023/988; hay un real decreto sustituto en tramitación | ⚠️ Comprobar en el BOE si ya se ha publicado el nuevo | ☐ |
| N-ES-07 | **RD Legislativo 1/2007** (consumidores y usuarios) | Garantía, información, responsabilidad por productos defectuosos (libro III) | ✅ Sí | ☐ |
| N-ES-08 | **RD 1468/1988** (etiquetado de productos industriales) | Información obligatoria **en castellano** | ✅ Sí | ☐ |
| N-ES-09 | **Ley 7/2022** (residuos y suelos contaminados) | Marco de la responsabilidad ampliada del productor | ✅ Sí (cliente) | ☐ |
| N-ES-10 | **Ley 12/1986**, **Orden CIN/352/2009**, **Ley 2/1974**, **RD 1000/2010** | Atribuciones, colegiación y visado del técnico | ✅ Sí (ver doc. 02) | ☐ |

## 3.5 Nivel autonómico (Cataluña)

| ID | Norma | Qué exige | ¿Aplica? | Verificado |
|---|---|---|---|---|
| N-CAT-01 | **Llei 22/2010, Codi de consum de Catalunya** | Instrucciones, garantía e información de seguridad **al menos en catalán** para productos vendidos en Cataluña | ✅ Sí | ☐ |
| N-CAT-02 | **Llei 7/2006** (professions titulades i col·legis professionals) | Ejercicio profesional del técnico en Cataluña | ✅ Sí | ☐ |
| N-CAT-03 | **Llei 9/2014** (seguretat industrial) | Seguridad de establecimientos e instalaciones; afecta a la fábrica, no al producto | ❌ No para el producto | ☐ |

## 3.6 Nivel municipal

No hay requisitos municipales sobre el diseño del producto. Las ordenanzas de ruido afectan al **uso** de la mesa en un local, y la licencia de la nave de fabricación es otro proyecto (ver doc. 02).

## 3.7 Normas técnicas

### Normas armonizadas que se aplican (presunción de conformidad)

| ID | Norma | Bajo qué directiva | Uso en el proyecto | Verificado |
|---|---|---|---|---|
| N-UNE-01 | **UNE-EN 55032:2015 + A11:2020 + A1:2020** (CISPR 32, emisiones de equipos multimedia), **clase B** | 2014/30/UE | Emisiones conducidas (por el puerto de la fuente) y radiadas; entorno residencial | ☐ |
| N-UNE-02 | **UNE-EN 55035:2017 + A11:2020** (CISPR 35, inmunidad de equipos multimedia) | 2014/30/UE | ESD, RF radiada y conducida, transitorios rápidos, sobretensiones; criterios de funcionamiento específicos para audio. **Sustituye a EN 55103-2:2009**, que dejó de dar presunción de conformidad | ☐ |
| N-UNE-03 | **UNE-EN IEC 63000:2018** | 2011/65/UE | Documentación técnica RoHS | ☐ |

### Normas de seguridad usadas como estado de la técnica (no dan presunción bajo el GPSR)

| ID | Norma | Uso | Verificado |
|---|---|---|---|
| N-UNE-04 | **UNE-EN 62368-1:2014 + A11:2017** (equipos de audio/vídeo y TIC — seguridad), edición citada en el DOUE bajo la Directiva de Baja Tensión | Clasificación de fuentes de energía (ES1/PS1), temperaturas de superficies, materiales, marcado e instrucciones. La edición **EN IEC 62368-1:2024 no está armonizada**; se puede ensayar con ella si el laboratorio lo recomienda, justificándolo | ☐ |

### Normas de prestaciones y método (las fija el proyecto)

| ID | Norma | Uso | Verificado |
|---|---|---|---|
| N-TEC-01 | **IEC 60268-1, -2 y -3** (equipos de sistemas de sonido; amplificadores) | Método de medida de respuesta, THD+N, ruido y niveles | ☐ |
| N-TEC-02 | **AES17** | Medida de equipos de audio digital (convertidores AD/DA) | ☐ |
| N-TEC-03 | **IEC 61938** | Alimentación phantom P48 (48 V ± 4 V, 6,8 kΩ) | ☐ |
| N-TEC-04 | **USB 2.0** y **USB Audio Device Class 2.0** (USB-IF); **USB Type-C** | Funcionamiento sin drivers; conector | ☐ |
| N-TEC-05 | **IEC 60268-12** | Conectores (XLR, jack) y su cableado | ☐ |
| N-TEC-06 | **AES48** | Masa y apantallamiento en interconexiones (pin 1) | ☐ |
| N-TEC-07 | **IPC-A-610** (clase 2) y **IPC-2221** | Aceptabilidad del montaje y diseño de PCB | ☐ |
| N-TEC-08 | **EN 18031-1** (ciberseguridad, RED) o normas del CRA cuando se publiquen | Referencia para el diseño seguro del firmware | ☐ |

### Normas de proyecto

| ID | Norma | Uso | Verificado |
|---|---|---|---|
| N-PRO-01 | **UNE 157001** (criterios generales para la elaboración de proyectos) | Estructura y orden de los documentos | ☐ |

## 3.8 Pliego del cliente

| ID | Requisito del cliente | Fuente |
|---|---|---|
| N-CLI-01 | Briefing de producto MX-12 | Documento del cliente [ref. ] |
| N-CLI-02 | Guía de identidad de marca (serigrafía, colores) | [ref. ] |
| N-CLI-03 | Lista de proveedores homologados | [ref. ] |

## 3.9 Lo que sacaría el proyecto de la norma (a vigilar)

- Poner el marcado CE sin Declaración UE de Conformidad firmada ni expediente técnico archivado (10 años).
- Ensayar CEM con una configuración distinta de la que se vende (otra fuente, otro cable USB).
- Citar en la Declaración una norma que ya no da presunción de conformidad (p. ej. EN 55103-2:2009).
- Cambiar componentes en la preserie (el DSP, el códec o la fuente) sin revisar el expediente técnico.
- Vender la fuente con la marca del cliente sin asumir la Directiva de Baja Tensión.
- Instrucciones de seguridad solo en inglés.
- Añadir Bluetooth «al final» sin pasar a la Directiva RED.
- Firmware actualizable sin plan de gestión de vulnerabilidades cuando el CRA ya sea obligatorio.
- Que el técnico firme como propia una parte fuera de sus atribuciones (ver doc. 02).
