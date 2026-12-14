# 01 · Encargo

*Paso 1 del método: quién es el cliente, qué quiere, para cuándo. Escríbelo y haz que lo acepte.*

## 1.1 Partes

| | |
|---|---|
| **Cliente** | [Nombre de la empresa], fabricante de equipos de audio, con sede en [Terrassa]. Persona de contacto: [nombre, cargo] |
| **Técnico redactor** | [Nombre y apellidos], Graduado/a en Ingeniería de Sistemas Audiovisuales, Ingeniero/a Técnico/a de Telecomunicación (especialidad Sonido e Imagen), colegiado/a nº [ ] en el [COETTC / COITT] |
| **Seguro de responsabilidad civil** | Póliza nº [ ], cobertura [ ] € — comprobar que cubre diseño de producto |

## 1.2 Objeto

Diseñar una **mesa de mezclas compacta de 12 canales con interfaz de audio USB y procesador de efectos integrado** (nombre de trabajo **MX-12**), dirigida a pequeños directos, ensayo, *streaming* y estudio doméstico, apta para fabricarse en serie y comercializarse en la Unión Europea con marcado CE.

## 1.3 Lo que pide el cliente (en sus palabras)

1. «Una mesa pequeña, que quepa en una mochila, con 4 previos de micro buenos y 4 entradas estéreo.»
2. «Que se conecte al ordenador por USB y grabe todo sin instalar drivers.»
3. «Reverb y delay integrados, nada complicado.»
4. «Que no meta ruido y que suene limpia.»
5. «PVP por debajo de 300 € y que se pueda vender en toda Europa.»
6. «Prototipo para la feria de [mes/año] y preserie de 50 unidades después.»

Estos deseos se convierten en requisitos medibles en el documento [04](04_Datos_de_partida_y_requisitos.md).

## 1.4 Alcance

**Incluido**
- Especificación técnica y requisitos trazables.
- Diseño electrónico: esquemas, cálculo, simulación, selección de componentes, PCB.
- Arquitectura y firmware del DSP de efectos y de la interfaz USB Audio Class 2.0.
- Integración con la carcasa (en coordinación con el diseñador mecánico).
- Plan de ensayos y ensayos de prestaciones de audio.
- Evaluación de la conformidad para el marcado CE (ver [06](06_Marcado_CE.md)): análisis de riesgos, plan de ensayos, expediente técnico y borrador de la Declaración UE de Conformidad, que **firma el fabricante**.
- Manual de usuario (contenido técnico y de seguridad).
- Pliego de condiciones de fabricación y pruebas de aceptación en línea.
- Mediciones y presupuesto (coste de prototipo, preserie y BOM objetivo).
- Dirección técnica de la fabricación de los prototipos y la preserie.

**Excluido** (lo asume el cliente o un tercero, ver [02](02_Competencia.md))
- Diseño mecánico de la carcasa: lo firma un técnico de la rama industrial (fuera de mis atribuciones).
- Ensayos oficiales de CEM y seguridad en laboratorio acreditado (contratados por el cliente).
- Fuente de alimentación de red: se compra un modelo con marcado CE propio; no se diseña.
- Instalación eléctrica y licencia de actividad de la fábrica o del banco de pruebas (rama industrial).
- Firma de la Declaración UE de Conformidad, registro de productor RAEE y de envases, gestión comercial y logística (cliente).

## 1.5 Entregables e hitos

| Hito | Entregable | Fecha prevista |
|---|---|---|
| H0 | Encargo aceptado y firmado | [ ] |
| H1 | Especificación de requisitos aprobada (doc. 04 rev. 1) | [ ] |
| H2 | Esquemas y PCB del prototipo (revisión de diseño) | [ ] |
| H3 | Prototipo funcional para feria + informe de prestaciones | [ ] |
| H4 | Prototipo pre-ensayo enviado a laboratorio (CEM y seguridad) | [ ] |
| H5 | Proyecto completo UNE 157001 + expediente técnico | [ ] |
| H6 | Preserie de 50 unidades con pruebas de aceptación | [ ] |

## 1.6 Condiciones

- **Honorarios:** [ ] € (ver presupuesto de servicios, Tema 3). Forma de pago: [ ].
- **Modificaciones:** cualquier cambio de requisitos después de H1 se tramita por escrito con revisión del documento 04 y su efecto en plazo y coste.
- **Visado colegial:** no obligatorio para este trabajo (RD 1000/2010). El cliente indica si lo desea voluntariamente: ☐ Sí ☐ No.
- **Propiedad intelectual y confidencialidad:** [ ].
- **Documentación de partida que aporta el cliente:** briefing de producto, referencias de la competencia, gama de precios, identidad de marca, proveedores homologados.

## 1.7 Aceptación

| Por el cliente | Por el técnico |
|---|---|
| Nombre: | Nombre: |
| Fecha: | Fecha: |
| Firma: | Firma: |
