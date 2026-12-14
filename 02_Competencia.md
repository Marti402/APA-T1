# 02 · Competencia

*Paso 2 del método: ¿el trabajo está dentro de la técnica de mi titulación? Si una parte no lo está, busco al técnico que la firme.*

## 2.1 Titulación, profesión y colegio

| | |
|---|---|
| **Título académico** | Grau en Enginyeria de Sistemes Audiovisuals (ESEIAAT, UPC) |
| **Orden que lo regula** | **Orden CIN/352/2009**, tecnología específica **Sonido e Imagen** |
| **Profesión regulada** | **Ingeniero/a Técnico/a de Telecomunicación** («ingeniero audiovisual» no es una profesión regulada) |
| **Cómo firmo** | Ingeniero/a Técnico/a de Telecomunicación (o Graduado/a en Ingeniería), con número de colegiado |
| **Colegio** | COETTC (Cataluña) o COITT (estatal). Antes de colegiarme, comprobar con cuál de las dos entidades que usan las siglas COETTC puedo visar y qué seguro incluye |
| **Atribuciones** | **Ley 12/1986**: plenitud de facultades **dentro de la especialidad**: proyectos de fabricación, instalación o montaje de bienes muebles, dirección de su ejecución, mediciones, cálculos, informes y planos |
| **Límite** | Principio de especialidad: el trabajo debe quedar comprendido, **por su naturaleza y características, en la técnica propia de la titulación** |

## 2.2 ¿Hace falta un técnico competente para el marcado CE?

**No por ley.** La legislación de producto (Directivas CEM y RoHS, GPSR) no exige que el expediente técnico ni la Declaración UE de Conformidad lleven la firma de un técnico colegiado: el responsable es el **fabricante**.

**Pero sí en la práctica**, por tres motivos:
1. El cliente encarga un **proyecto de fabricación** de un bien mueble, que es una atribución de la Ley 12/1986: quien lo firma responde de él.
2. Ante un producto defectuoso (Directiva 2024/2853) o una inspección de vigilancia del mercado, el fabricante se apoya en los informes firmados del técnico.
3. El seguro de responsabilidad civil solo cubre trabajos **dentro de las atribuciones** del técnico.

Por eso cada parte del trabajo se asigna a quien puede firmarla, aunque el resultado final sea una Declaración que firma el cliente.

## 2.3 Análisis parte por parte

Leyenda: ✅ dentro de mi técnica · ⚠️ zona frontera (decisión y justificación) · ❌ fuera de mi técnica

| Parte del trabajo | ¿La firmo? | Quién la firma o la hace | Justificación |
|---|---|---|---|
| Especificación del producto y arquitectura del sistema de audio | ✅ | Yo | Núcleo de la especialidad Sonido e Imagen: sistemas y equipos de audio |
| Electrónica analógica de audio: previos, ecualizador, buses, salidas, cascos | ✅ | Yo | Electrónica aplicada a equipos de sonido |
| Generación del phantom de 48 V y conversión DC-DC interna (de 15 V a ±12 V, 3,3 V, 1,2 V) | ✅ | Yo | Electrónica de muy baja tensión dentro de un equipo de audio; no es una instalación eléctrica |
| Conversión AD/DA, DSP de efectos, firmware, interfaz USB Audio | ✅ | Yo | Procesado digital de señal y sistemas electrónicos de audio |
| Diseño de PCB, plan de masas y compatibilidad electromagnética | ✅ | Yo | CEM de equipos electrónicos de telecomunicación y audio |
| Medidas de prestaciones de audio (ruido, THD+N, respuesta, latencia) | ✅ | Yo, con equipos calibrados | Mediciones y ensayos electroacústicos |
| Expediente técnico y borrador de la Declaración UE de Conformidad | ✅ Redacto | **Firma la Declaración el fabricante** | El técnico firma el proyecto y los informes; la Declaración es un acto del fabricante |
| Análisis de riesgos de seguridad (GPSR, EN 62368-1) del equipo | ✅ | Yo | El equipo es de muy baja tensión; los riesgos son los de un equipo de audio/TIC (norma propia del sector) |
| Ciberseguridad del firmware (CRA) | ⚠️ | Yo, con revisión por un especialista en seguridad | Forma parte de la técnica de telecomunicación, pero no es el núcleo de Sonido e Imagen; la especialidad de Telemática es la más próxima |
| Ensayos oficiales de CEM y de seguridad | ⚠️ Los planifico e interpreto | **Laboratorio acreditado** (ENAC o equivalente) | No es una cuestión de atribuciones sino de acreditación: da credibilidad ante la vigilancia del mercado |
| **Fuente de alimentación conectada a la red (230 V AC)** | ❌ Se decide no diseñarla | **Proveedor** con su propio marcado CE | La seguridad eléctrica de equipos de red (Directiva de Baja Tensión) es zona frontera con la rama industrial; comprar una fuente certificada evita el riesgo de firmar fuera de atribuciones y deja la mesa en muy baja tensión |
| **Diseño mecánico de la carcasa**: resistencia, fijaciones, caídas | ❌ | **Ingeniero/a técnico/a industrial (mecánica)** o diseñador/a industrial bajo su supervisión | Cálculo mecánico y de materiales: técnica de la rama industrial. Yo fijo los requisitos de interfaz (cotas, apantallamiento, masa) |
| **Comportamiento térmico de la carcasa** | ⚠️ | Yo calculo la disipación de la electrónica; la solución mecánica la valida el técnico mecánico | Frontera entre electrónica y mecánica |
| Elección de plásticos (resistencia al fuego, UL94) | ⚠️ | Yo fijo el requisito (EN 62368-1); el técnico mecánico o el proveedor lo justifica | El requisito es de seguridad del equipo; la elección del material es mecánica |
| **Instalación eléctrica de la línea de fabricación o del banco de pruebas** (REBT) | ❌ | **Ingeniería de la rama industrial** | El tema 4 cita que a un ingeniero de telecomunicación se le ha rechazado firmar baja tensión (CNMC UM/084/23) |
| **Licencia de actividad de la nave de fabricación** | ❌ | Técnico competente en proyectos de actividad (rama industrial o arquitectura) | No forma parte del producto |
| Prevención de riesgos laborales en la fabricación | ❌ | Técnico de prevención (RD 39/1997) | Profesión distinta |
| Registro RAEE, envases, sistema de gestión de residuos | ❌ | Cliente (fabricante/productor) | Obligación administrativa del productor |
| Contrato, propiedad intelectual, licencias de software de terceros | ❌ | Asesoría jurídica del cliente | No es técnico |

## 2.4 Solución: proyecto con partes firmadas por cada técnico

Como en los casos frontera del tema, cada técnico firma su parte y yo **coordino el proyecto**:

| Documento | Firma |
|---|---|
| Proyecto de diseño electrónico, firmware y ensayos de audio (núcleo del proyecto) | Yo, como Ingeniero/a Técnico/a de Telecomunicación |
| Anexo mecánico y de materiales de la carcasa | Técnico de la rama industrial |
| Informes de ensayo de CEM y seguridad | Laboratorio acreditado |
| Declaración de conformidad de la fuente externa | Fabricante de la fuente |
| Declaración UE de Conformidad del MX-12 | Fabricante (el cliente) |

La coordinación se hace **por escrito** con una **hoja de interfaces** (anexo A6), firmada por cada parte en el hito H1:
- **Mecánica ↔ electrónica:** cotas de PCB, posición de potenciómetros y conectores, puntos de masa del chasis, aberturas de ventilación, material y clasificación al fuego.
- **Fuente externa ↔ mesa:** tensión, corriente, conector, polaridad y consumo máximo con el phantom activo en los 4 canales.
- **Laboratorio ↔ proyecto:** plan de ensayos, configuración de prueba, criterios de funcionamiento y de aceptación.

## 2.5 Comprobaciones antes de aceptar el encargo

- [ ] Cada parte del trabajo tiene asignado un técnico que puede firmarla (tabla §2.3).
- [ ] Estoy colegiado/a y mi seguro de RC cubre el **diseño de producto** y su importe (muchas pólizas solo cubren proyectos de instalaciones: pedirlo por escrito al colegio).
- [ ] El cliente acepta por escrito que la Declaración UE de Conformidad la firma él.
- [ ] No existe conflicto de interés con el cliente ni con los proveedores.
- [ ] Se ha decidido si el cliente quiere visado colegial (voluntario según el RD 1000/2010).
