# 06 · Marcado CE: procedimiento de evaluación de la conformidad

*Desarrolla el paso 7 del método (tramitación) para un producto. En un producto, la «tramitación» no es presentar el proyecto a una administración: es demostrar y declarar que el producto cumple toda la legislación de la UE que le aplica antes de venderlo.*

## 6.1 Qué significa el marcado CE en este proyecto

- El marcado CE indica que el **fabricante** declara, bajo su responsabilidad, que el MX-12 cumple **todos** los actos de la UE que prevén el marcado CE y le son aplicables (Reglamento 765/2008, art. 30).
- Para el MX-12 son: **Directiva CEM 2014/30/UE** y **Directiva RoHS 2011/65/UE**. Si se añade radio: **Directiva RED** en lugar de la CEM. Desde el 11/12/2027: también el **Reglamento de ciberresiliencia**.
- Los requisitos de seguridad que ninguna de estas directivas cubre (riesgo eléctrico, térmico, mecánico) se justifican por el **Reglamento general de seguridad de los productos**, que **no da marcado CE** pero es obligatorio.
- No interviene ningún organismo notificado: el procedimiento es el **módulo A, control interno de la producción**. Por eso la calidad del expediente técnico es lo que da fiabilidad al marcado.

## 6.2 Reparto de responsabilidades

| Quién | Qué hace | Base |
|---|---|---|
| **Fabricante** (el cliente) | Firma la Declaración UE de Conformidad, coloca el CE, guarda el expediente 10 años, registra el producto como productor RAEE, atiende a las autoridades | Decisión 768/2008, Reg. 2019/1020 |
| **Técnico redactor** (yo) | Diseña, define el plan de ensayos, redacta el expediente técnico y el borrador de la Declaración, y certifica que el diseño cumple los requisitos dentro de sus atribuciones | Ley 12/1986 |
| **Laboratorio acreditado** (ENAC o equivalente) | Ensayos de CEM y de seguridad; emite informes de ensayo | Reg. 765/2008 |
| **Proveedor de la fuente externa** | Su propio marcado CE (Baja Tensión, CEM, RoHS, ecodiseño) | Directiva 2014/35/UE, Reg. 2019/1782 |
| **Proveedores de componentes** | Declaraciones RoHS, REACH (SVHC) y POP | Directiva 2011/65/UE, Reg. 1907/2006 |
| **Importador** (si se fabrica fuera de la UE) | Comprueba que el fabricante ha hecho todo; pone su nombre y dirección en el producto | Decisión 768/2008, art. R4 |

> **El técnico no firma la Declaración UE de Conformidad.** La firma una persona con poder del fabricante. El técnico firma el proyecto y los informes técnicos que la soportan.

## 6.3 Pasos

| Paso | Actividad | Resultado | Hito |
|---|---|---|---|
| CE-1 | Identificar todos los actos de la UE aplicables (doc. 03 §3.2–3.3) | Lista cerrada de directivas y reglamentos | H1 |
| CE-2 | Identificar los requisitos esenciales de cada uno y las normas armonizadas que dan presunción | Matriz requisito esencial → norma → ensayo (anexo A8) | H1 |
| CE-3 | **Análisis de riesgos** del producto (GPSR art. 9; EN 62368-1 como método): eléctrico, térmico, fuego, mecánico, acústico (cascos), químico | Informe de análisis de riesgos | H2 |
| CE-4 | Diseñar aplicando las medidas de reducción de riesgos y de CEM | Esquemas y PCB revisados | H2 |
| CE-5 | **Pre-ensayos propios** de CEM (emisiones) y de temperaturas | Informe de pre-ensayo con margen | H3–H4 |
| CE-6 | **Ensayos en laboratorio acreditado** con la configuración que se vende (misma fuente, mismo cable USB, firmware congelado) | Informes de ensayo EN 55032, EN 55035 y EN 62368-1 | H4 |
| CE-7 | Recoger las declaraciones de proveedores (RoHS, REACH, POP) y de la fuente externa (DoC y certificado) | Carpeta de conformidad de materiales según EN IEC 63000 | H4 |
| CE-8 | Redactar el **expediente técnico** (§6.4) | Expediente técnico rev. 1 | H5 |
| CE-9 | Redactar la **Declaración UE de Conformidad** única (§6.5) | Borrador para la firma del fabricante | H5 |
| CE-10 | Definir el **marcado** del producto, del embalaje y del manual (§6.6) | Planos de etiqueta y serigrafía | H5 |
| CE-11 | Asegurar la **conformidad de la producción**: pruebas en línea y control de cambios (pliego de condiciones) | Procedimiento de control de producción | H6 |
| CE-12 | Firma de la Declaración por el fabricante y **colocación del CE** antes de la primera venta | Producto apto para el mercado | H6 |
| CE-13 | **Vigilancia posterior**: reclamaciones, cambios de diseño, cambios de normas, gestión de vulnerabilidades | Registro de cambios del expediente | Continuo |

## 6.4 Contenido del expediente técnico

Basado en el anexo II, punto 3, de la Directiva 2014/30/UE, el art. 7 de la Directiva 2011/65/UE con EN IEC 63000, y el GPSR.

1. Descripción general del producto, modelo, versiones y accesorios (fuente externa y cable USB incluidos).
2. Diseño conceptual: diagrama de bloques, esquemas, PCB, lista de componentes (BOM) con fabricantes.
3. Descripciones necesarias para entender los planos y el funcionamiento.
4. **Evaluación de la compatibilidad electromagnética** (exigida por la Directiva CEM): fenómenos considerados, puertos, entorno, justificación de la clase B y de los criterios de funcionamiento.
5. **Análisis de riesgos de seguridad** (GPSR).
6. Lista de normas armonizadas aplicadas, total o parcialmente, con su versión; y para los requisitos sin norma, la solución adoptada.
7. Cálculos de diseño (anexo de cálculos).
8. Informes de ensayo (laboratorio acreditado y pre-ensayos propios).
9. Documentación RoHS/REACH/POP de los materiales (EN IEC 63000).
10. Declaración de conformidad y certificados de la fuente externa.
11. Manual de usuario e información de seguridad en las lenguas de venta.
12. Copia de la Declaración UE de Conformidad firmada.
13. Procedimiento de control de la producción y registro de cambios.

**Conservación:** 10 años desde la introducción en el mercado de la última unidad. A disposición de las autoridades si lo piden.

## 6.5 Declaración UE de Conformidad (contenido mínimo, anexo IV de la Directiva 2014/30/UE)

Una **única declaración** para todos los actos que se aplican.

1. Modelo, tipo, lote o número de serie: **MX-12**, [nº de serie desde … hasta …].
2. Nombre y dirección del fabricante (y del representante autorizado, si lo hay).
3. «La presente declaración de conformidad se expide bajo la exclusiva responsabilidad del fabricante.»
4. Objeto de la declaración: identificación del producto (con foto si ayuda a la trazabilidad).
5. El objeto de la declaración es conforme con la legislación de armonización de la Unión: Directiva 2014/30/UE; Directiva 2011/65/UE y Directiva Delegada (UE) 2015/863.
6. Normas armonizadas aplicadas, con su fecha: EN 55032:2015 + A11:2020 + A1:2020; EN 55035:2017 + A11:2020; EN IEC 63000:2018. *(Verificar versiones en el DOUE antes de firmar.)*
7. Organismo notificado: no aplica (módulo A).
8. Información adicional: fuente de alimentación externa [marca, modelo] suministrada con el equipo.
9. Firmado por y en nombre de: [lugar, fecha, nombre, cargo, firma].

## 6.6 Marcado del producto

| Elemento | Dónde | Regla |
|---|---|---|
| Marcado **CE** | Panel inferior o trasero; embalaje; manual | Proporciones del anexo II del Reg. 765/2008, altura ≥ 5 mm, visible, legible e indeleble |
| Símbolo **RAEE** (contenedor tachado) | Producto | Norma EN 50419 |
| Fabricante: nombre, marca y dirección postal y electrónica | Producto (si no cabe, embalaje y manual) | Decisión 768/2008; GPSR art. 9 |
| Importador (si aplica) | Producto o embalaje | Decisión 768/2008 |
| Modelo y número de serie | Producto | Trazabilidad |
| Datos de alimentación: 15 V ⎓, corriente, polaridad del conector | Producto, junto a la toma | EN 62368-1 |
| Advertencia de volumen en la salida de cascos | Manual (y junto a la toma si el análisis de riesgos lo pide) | Análisis de riesgos |
| Marcado de reciclaje del embalaje | Embalaje | PPWR y RD 1055/2022 |

## 6.7 Cuándo hay que repetir la evaluación

Hay que revisar el expediente, y si hace falta repetir ensayos y emitir una nueva Declaración, cuando:
- se cambie un componente que afecte a la CEM o a la seguridad (reloj del DSP, códec, PCB, fuente, carcasa metálica/plástica);
- se añada una función de radio;
- se publique una nueva versión de una norma armonizada y termine el periodo de transición de la anterior;
- se actualice el firmware de forma que cambie el comportamiento frente a CEM o ciberseguridad.
