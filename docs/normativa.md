# Normativa SUNAT verificada — `11-facturacion-sunat` T2

> **Estado:** **aprobado** por el usuario (2026-12-10). §14 aplicado a la spec el mismo día. Después de la aprobación se agregaron confirmaciones (marcadas "conf. 2026-12-10") con las fuentes que el usuario descargó a mano en [`fuentes/`](fuentes/README.md).
> **Fecha de consulta de todas las fuentes:** 2026-12-10.
> **Alcance:** cada regla marcada "PENDIENTE DE VERIFICAR" en `.specs/11-facturacion-sunat/requirements.md` (y `tasks.md` T2), los hechos "PENDIENTE DE CONFIRMAR" de ADR-010 y P-SUN-15/20 de `00-evaluacion/sunat.md`.
> **Sistema de emisión analizado:** SEE – Del contribuyente (RS 097-2012/SUNAT y modificatorias), canal `SUNAT_DIRECTO`. Para `OSE` (RS 117-2017/SUNAT) se indica solo lo que difiere y se verificó.

## 0. Método y leyenda

- **Fuentes oficiales leídas directamente:** textos de las resoluciones de superintendencia (RS) en `sunat.gob.pe/legislacion` (PDF), sus anexos, el TUO del Código Tributario (compilación SUNAT al 26-06-2026), páginas de `orientacion.sunat.gob.pe` y la separata de El Peruano de la RS 097-2012.
- **Fuente oficial bloqueada:** `cpe.sunat.gob.pe` (portal de CPE: guías XML, XSD, reglas de validación, manual del programador, manual de la GRE) responde **HTTP 403** a toda lectura automatizada (curl y WebFetch). Lo que solo está ahí se marca y se lista en §13 para que lo descargues a mano.
- **Ojo con las RS modificatorias:** SUNAT no publica un texto consolidado de la RS 097-2012. La redacción vigente de cada artículo se reconstruyó con la **última RS que lo sustituye**. Para descartar cambios posteriores se revisaron los índices de RS 2019–2026 (`sunat.gob.pe/legislacion/superin/<año>/indices/indcor.htm`, último registro: RS 000233-2026, publicado el 26-11-2026).

| Marca | Significado |
|---|---|
| ✅ VERIFICADO | Texto normativo oficial leído; vigencia comprobada |
| ⚠️ PARCIAL | Fuente oficial leída, pero con un supuesto o un hueco declarado |
| ❌ NO OFICIAL – confirmar manualmente | Dato de fuente secundaria, o de un extracto de buscador de un documento oficial no accesible |

## 1. Hallazgos que cambian la spec (resumen)

1. **El cómputo del plazo de la baja cambia el 01-01-2027.** La RS 000048-2026/SUNAT, postergada por la RS 000143-2026/SUNAT, cuenta el plazo de 7 días **desde la generación del documento** y ya no desde la CDR aceptada. `reglas_anulacion` necesita la base del cómputo y dos vigencias (§4).
2. **La baja solo procede para documentos NO otorgados** (art. 14 RS 097-2012). Una boleta con ticket entregado o una factura puesta a disposición del cliente se anula con **NC** (catálogo 09 código 01), no con RA ni con RC. Ventas debe informar si el comprobante fue otorgado (§4).
3. **El envío individual de boletas está permitido** (art. 12.3): hasta 5 días; después solo por RC (7 días). P-SUN-31 queda resuelta en lo normativo (§3).
4. **La RA agrupa por fecha de emisión de los documentos dados de baja** (no por fecha de la baja). Ajustar `resumenes(RA)` (§4).
5. **GRE:** la API es **REST con OAuth2** (Anexo 13), no SOAP. Se necesita la **CDR aceptada antes del inicio del traslado**: la GRE se envía al instante, no en el batch horario (§7).
6. **Obligados a OSE:** los principales contribuyentes con ingresos anuales ≥ 300 UIT deben usar SEE-OSE y/o SEE-SOL; **no pueden usar el envío directo** (§11). Esto respalda la opción C de ADR-010.
7. **Obligación nueva no contemplada:** poner los CPE a disposición del adquirente **por una página web, con autenticación, durante 1 año** (art. 25 RS 097-2012) (§9).
8. **El certificado debe contener el RUC del titular** (definición 2.12). H-FAC-01.3 deja de ser condicional (§10).
9. **Formato del QR y del hash verificados** (Anexo 6). El valor resumen puede ir fuera del QR (§5).
10. **(conf. 2026-12-10) El validador ya mide la baja desde la emisión.** El validador SUNAT/OSE vigente (reglas de validación v2026-11-25, **ERR-2957**, en uso desde 2021) rechaza una RA, o una línea del RC con estado 3, si entre la **emisión** y la recepción pasaron más de 7 días. Es más estricto que el texto de la RS 114-2019 (que cuenta desde la CDR). La carga de `reglas_anulacion` usa la base `GENERACION` desde ya (§4.6).
11. **(conf. 2026-12-10) Desde el 01-01-2027 el validador acepta una tasa IGV del 15 %, y el RC lleva el campo "Tasa del IGV"** (control de cambios del 25-11-2026). ✅ Es la tasa especial de las MYPE de restaurantes, hoteles y alojamientos turísticos para 2027 (IGV 12 % + IPM 3 %; Ley 32219; orientación SUNAT). Las tasas se tratan como datos con vigencia (§12, P-SUN-37).

---

## 2. Plazos de envío por tipo (H-FAC-03; P-SUN-20) — ✅ VERIFICADO

| Documento | Plazo máximo de envío a SUNAT | Vencido el plazo | Norma vigente (artículo) | Desde |
|---|---|---|---|---|
| Factura (01) y nota (07/08) vinculada | Fecha de emisión **+ 3 días calendario** (contados desde el día calendario siguiente) | "No tendrá la calidad de factura electrónica ni de nota electrónica, aun cuando hubiera sido entregada" (12.2) | RS 097-2012 art. 12.1 c), texto de la RS 000003-2023 art. 3 | Facturas emitidas desde la publicación de la RS 000003-2023 (RS del 04-01-2023) |
| Ídem, desde 2027 | Igual (3 días); pasa al literal a) | Igual | RS 000048-2026 art. 9 (art. 12.1 a)); vigencia: RS 000143-2026 art. 3.4 | **01-01-2027** |
| Boleta (03) y nota vinculada, **envío individual** (opcional) | Fecha de emisión **+ 5 días calendario** | Solo se puede informar por RC | RS 097-2012 art. 12.3 (texto de la RS 244-2019 art. 4) | 01-02-2020 |
| Boleta y nota vinculada, **resumen diario (RC)** | El día de emisión o **hasta el 7.º día calendario siguiente** | Envío fuera de plazo = declaración rectificatoria (21.1 c) | RS 097-2012 art. 21.1 b) (texto de la RS 114-2019 art. 2.7) | 01-07-2019 |
| Comunicación de baja (RA) | §4 | — | art. 14.1 b) | — |
| GRE remitente (09) | **Antes del inicio del traslado** y dentro del plazo del 12.1 b) (fecha de emisión o hasta el día calendario siguiente) | No tiene calidad de GRE | RS 097-2012 art. 34 (texto de la RS 000123-2022 art. 5) | 13-07-2022 |

- **Cálculo del plazo:** `plazo_envio = fecha_emision + N días`, hasta el fin de ese día. La norma habla de "día calendario" y no fija zona horaria. **Decisión del usuario (2026-12-10):** se calcula en la zona `America/Lima` (UTC−5, sin horario de verano). La alerta de 24 h del diseño se mantiene.
- ✅ (conf. 2026-12-10) **Cómo lo aplica el validador** (reglas de validación v2026-11-25, `IssueDate`):
  - factura o nota F fuera de plazo → **ERR-2108** "Presentación fuera de fecha", según el "plazo máximo vigente" (por cambio del 11-10-2024, ya no por parámetro);
  - boleta o nota B enviada sola con más de 5 días → **ERR-1079** "Solo puede enviar el comprobante en un resumen diario";
  - RC con más de 7 días → solo **OBS-4443** "informado fuera del plazo" (no se rechaza; sí queda registrado el incumplimiento, art. 21.1 c).
- **Contingencia (P-SUN-20) — ⚠️ PARCIAL.**
  - La contingencia normativa es **emitir en formato impreso** cuando, por causas no imputables, no se puede emitir electrónicamente (RS 300-2014; no leída; solo extracto de buscador de `cpe.sunat.gob.pe/informacion_general/procedimiento_contingencia`, ❌).
  - **No se encontró norma que prorrogue el plazo de envío si el servicio web de SUNAT no responde.**
  - Para el runbook: reintentos más alerta, con margen de 3 días para facturas y 7 para el RC.
- **Fuentes:**
  - [RS 000003-2023](https://www.sunat.gob.pe/legislacion/superin/2023/000003-2023.pdf) (04-01-2023)
  - [RS 000048-2026](https://www.sunat.gob.pe/legislacion/superin/2026/000048-2026.pdf) (26-03-2026)
  - [RS 000143-2026](https://www.sunat.gob.pe/legislacion/superin/2026/000143-2026.pdf) (29-07-2026; El Peruano 31-07-2026)
  - [RS 244-2019](https://www.sunat.gob.pe/legislacion/superin/2019/244-2019.pdf) (26-11-2019; art. 4 vigente desde 01-02-2020)
  - [RS 114-2019](https://www.sunat.gob.pe/legislacion/superin/2019/114-2019.pdf) (27-05-2019; El Peruano 30-05-2019)
  - [RS 000123-2022](https://www.sunat.gob.pe/legislacion/superin/2022/123-2022.pdf) (08-07-2022)
  - Orientación SUNAT: [Resumen diario BV](https://orientacion.sunat.gob.pe/04-resumen-diario-boleta-de-venta-electronica)
- **Historia, para no confundirse con fuentes viejas:** 7 días (RS 114-2019) → "día siguiente" (RS 193-2020, que nunca rigió: la suspendió la RS 042-2021 y luego la RS 150-2021 la llevó al 01-01-2022) → 3 días (RS 000003-2023). Hay páginas de orientación que aún dicen 7 días: están **desactualizadas**.

## 3. Resumen diario (RC) frente al envío individual de boletas (H-FAC-04; P-SUN-31) — ✅ VERIFICADO

- **Obligación (art. 7.3):** "remitir … la comunicación de baja y el resumen diario, **salvo que opte por enviar, en lugar de ese resumen, un ejemplar de la boleta** de venta electrónica y/o de la nota electrónica vinculada" (RS 114-2019 art. 2.1).
  - Envío individual: método `sendBill`, plazo 5 días (art. 12.3), CDR con estado (art. 13 b).
  - Fuera de plazo: solo RC.
- **Reglas del RC** (art. 21.1, RS 114-2019 art. 2.7):
  - a) cada RC corresponde a **un mismo día de emisión**; se admiten varios RC por día;
  - b) plazo de 7 días;
  - c) para modificar lo informado, se incluye la boleta en otro RC del mismo día de emisión. El nuevo RC sustituye al anterior (dentro del plazo) o lo rectifica (fuera del plazo).
- **Límite:** **500 documentos** como máximo por RC; desde el 01-01-2018 se envía "en bloques de 500 líneas", cada bloque con su correlativo, y los envíos son complementarios. Fuente: Anexo 6, numeral 6.1.3 b.3 ([anexo VI RS 114-2019](https://www.sunat.gob.pe/legislacion/superin/2019/anexoVI-114-2019.pdf)).
- **Nombres de archivo:** `RUC-RC-AAAAMMDD-n.zip` y `RUC-RA-AAAAMMDD-n.zip` (Anexo 6, 6.1.3).
- **Impacto en la spec:**
  - P-SUN-31 resuelta en lo normativo: el envío individual está permitido. `emisores.boletas_individuales` se mantiene; la decisión de negocio queda contigo.
  - H-FAC-04 debe partir el RC en bloques de 500 líneas.

## 4. Anulación: baja frente a NC, plazos y catálogo 09 (H-FAC-05; P-SUN-13b) — ✅ VERIFICADO (salvo lo marcado)

**4.1 Condición general de la baja** (art. 14, primer párrafo, RS 114-2019 art. 2.5): "El emisor electrónico puede dar de baja la numeración de los documentos **no otorgados** aun cuando se hubiera generado … la CDR respectiva".

**Otorgamiento (art. 15):**
- **Boleta:** se otorga al entregarla o ponerla a disposición por medios electrónicos, o por representación impresa al adquirente no electrónico (15.2, RS 114-2019). **El ticket impreso entregado = boleta otorgada.**
- **Factura y sus notas:** se otorga al entregarla o ponerla a disposición "mediante medios electrónicos" (15.1, texto de 2012). ⚠️ No se halló una modificación posterior del 15.1 en los índices revisados.

**4.2 Factura (01) y nota vinculada — comunicación de baja (RA):**

| Aspecto | Hasta 31-12-2026 | Desde 01-01-2027 |
|---|---|---|
| Plazo | Hasta el 7.º día calendario contado desde el día siguiente de **recibida la CDR aceptada** (14.1 b, RS 114-2019) | Hasta el 7.º día calendario contado desde el día siguiente de la **generación del documento** (14.1 b, RS 000048-2026 art. 9) |
| Agrupación | Uno o más documentos "siempre que todos hayan sido generados o emitidos en un mismo día" | "generados en un mismo día" |

- **Requisito previo (14.1, último párrafo):** "No se debe enviar la comunicación de baja respecto de la factura … que no hayan sido enviados a la SUNAT". Una factura `FIRMADO` (no enviada) **primero se envía**.
- **Respuesta:** CDR-Baja aceptada o rechazada (14.1 d), mediante `sendSummary` + `getStatus` (Anexo 6, 6.1.1 b).

**4.3 Boleta (03) y nota vinculada — baja mediante RC con estado "anulado"** (14.2):
- Se incluye en un RC **del día de emisión** de esa boleta, con el estado "anulado" (14.2 a, c).
- **Plazo hasta el 31-12-2026:**
  - i) boleta ya enviada o informada: 7 días desde la CDR (o la CDR-RC) aceptada;
  - ii) boleta no enviada ni informada: 7 días desde su generación.
- **Plazo desde el 01-01-2027:** 7 días desde la generación, en ambos casos (RS 000048-2026).
- ✅ (conf. 2026-12-10) Estado de cada línea del RC, en `cac:Status/cbc:ConditionCode`: **1 = Adicionar**, **2 = Modificar**, **3 = Anulado**. "Anulado: aplicable a documentos informados que no ha[n] sido otorgado[s]". Fuente: guía del RC, versión 2, enero 2018 (`fuentes/`).

**4.4 Nota de crédito (art. 22.1; RS 000048-2026 mantiene el contenido):**
- Se emite "únicamente respecto de la factura electrónica … que cuente con la **CDR respectiva con estado de aceptada** o la **boleta de venta electrónica**, que hayan sido **otorgadas al mismo adquirente**".
- Ese es el texto que rige desde el 01-01-2027 (RS 000048-2026). ⚠️ El texto que rige hasta el 31-12-2026 no se leyó directamente. Por la redacción de la RS 000048-2026 (la NC exige "la CDR respectiva con estado de aceptada" y "otorgadas al mismo adquirente"), el requisito se presume igual.
- NC tipo 13 (corrección de la forma de pago): §8.

**4.5 Catálogo 09 — tipos de NC** (Anexo 8; [anexo III RS 193-2020](https://www.sunat.gob.pe/legislacion/superin/2020/anexo3-193-2020.pdf); vigente desde 01-09-2021):

| Código | Descripción |
|---|---|
| 01 | Anulación de la operación |
| 02 | Anulación por error en el RUC |
| 03 | Corrección por error en la descripción |
| 04 | Descuento global |
| 05 | Descuento por ítem |
| 06 | Devolución total |
| 07 | Devolución por ítem |
| 08 | Bonificación |
| 09 | Disminución en el valor |
| 10 | Otros conceptos |
| 11 | Ajustes de operaciones de exportación |
| 12 | Ajustes afectos al IVAP |
| 13 | Corrección del monto neto pendiente de pago y/o la(s) fecha(s) de vencimiento del pago único o de las cuotas y/o los montos correspondientes a cada cuota, de ser el caso |

✅ (conf. 2026-12-10) Coincide con la hoja "Catálogos" (Anexo 8 consolidado) de las reglas de validación v2026-11-25. El código 03 trae dos redacciones en la misma celda ("… o atención de reclamo …" y "… y/o código de producto SUNAT"); T3 confirma cuál rige. La RS 000048-2026 no modifica el catálogo 09 (modifica el 01, 10, 11 y 51).

**4.6 Propuesta de filas para `reglas_anulacion`** (datos; la tabla del design §2 necesita la columna nueva `base_computo`):

| tipo | condicion | via | plazo | base_computo | vigente_desde | fuente |
|---|---|---|---|---|---|---|
| 01 (y 07/08 de factura) | `FIRMADO` (no enviado) | `ENVIAR_Y_REEVALUAR` | — | — | 2019-07-01 | art. 14.1 último párr. (RS 114-2019); art. 22.1 |
| 01 (y 07/08 de factura) | `ACEPTADO` y no otorgado | `RA` | 7 días | `CDR_ACEPTADA` | 2019-07-01 | art. 14.1 b) (RS 114-2019) |
| 01 (y 07/08 de factura) | `ACEPTADO` y no otorgado | `RA` | 7 días | `GENERACION` | 2027-01-01 | art. 14.1 b) (RS 000048-2026; RS 000143-2026) |
| 01 | `ACEPTADO` y (otorgado **o** fuera de plazo) | `NC` (cat. 09 = 01) | — | — | 2019-07-01 | art. 22.1 |
| 03 (y 07/08 de boleta) | No otorgada y enviada o informada | `RC_ANULADO` | 7 días | `CDR_ACEPTADA` | 2019-07-01 | art. 14.2 b) i (RS 114-2019) |
| 03 (y 07/08 de boleta) | No otorgada, no enviada ni informada | `RC_ANULADO` | 7 días | `GENERACION` | 2019-07-01 | art. 14.2 b) ii (RS 114-2019) |
| 03 (y 07/08 de boleta) | No otorgada (cualquier caso) | `RC_ANULADO` | 7 días | `GENERACION` | 2027-01-01 | art. 14.2 b) (RS 000048-2026) |
| 03 | Otorgada **o** fuera de plazo | `NC` (cat. 09 = 01) | — | — | 2019-07-01 | art. 22.1 |
| 01, 03, 07 | `RECHAZADO` | `NO_APLICA` (Ventas reemite con número nuevo, FAC-R5) | — | — | — | ✅ (conf. 2026-12-10) Manual del programador, may-2021, §4.1: en facturas y notas rechazadas "la numeración se considera ya utilizada, pero la factura o nota electrónica no es válida … tendrá que generar un nuevo documento … y asignar un nuevo número" |

**Regla efectiva para la carga inicial (conf. 2026-12-10).**
- El validador (ERR-2957; control de cambios del 06-04-2021: "plazo máximo de 7 días contados a partir del día siguiente de la fecha de emisión", también exigido al OSE) rechaza toda baja (RA y línea 3 del RC) pasados **7 días desde la emisión**. Aplica a series que no empiezan con número.
- Por eso las filas con `base_computo = CDR_ACEPTADA` quedan **documentadas pero no se cargan**. Se carga `GENERACION` con `vigente_desde = 2019-07-01`, que coincide además con la RS 000048-2026 desde 2027.
- La columna `base_computo` se mantiene para futuros cambios.

**Impacto en la spec:**
- `AnulacionVentaSolicitada` debe llevar `otorgado: bool` (o `09` lo infiere: boleta con ticket impreso o entregado = otorgada).
- H-FAC-05: cambiar "factura `ACEPTADO` y dentro del plazo" por "**no otorgada**, `ACEPTADO` y dentro del plazo".
- La regla para `FIRMADO` queda fijada: enviar primero.
- En un POS, casi toda anulación de un comprobante entregado será por **NC**.

## 5. Formato del QR y del hash (P-SUN-15; L5) — ✅ VERIFICADO

**Fuente:** RS 097-2012, Anexo N.º 6, numerales 6.2 y 6.4 (sustituido por el [anexo VI de la RS 114-2019](https://www.sunat.gob.pe/legislacion/superin/2019/anexoVI-114-2019.pdf); anexos de la RS 114-2019 vigentes desde 01-07-2019, según su disposición complementaria final; la RS 000048-2026 solo agrega tipos nuevos al 6.1.3).

- **Obligación del QR:** "A partir del 1.1.2020, en la representación impresa … se debe colocar el código QR" (art. 7.4 d, [RS 309-2018](https://www.sunat.gob.pe/legislacion/superin/2018/309-2018.pdf) del 28-12-2018). Desde 2020 el PDF417 ya no es una opción.
- **Valor resumen (hash):** "cadena resumen en **base 64** … resultado de aplicar el algoritmo … (función hash) al formato XML … Corresponde al valor del elemento **`<ds:DigestValue>`**" (6.2 y 6.4.3 i).
- **Contenido del QR**, separado por `|`, "con el mismo formato empleado en el comprobante" y "en la medida que exista":

  ```
  RUC | TIPO DE DOCUMENTO | SERIE | NÚMERO | MTO TOTAL IGV | MTO TOTAL DEL COMPROBANTE | FECHA DE EMISIÓN | TIPO DE DOCUMENTO ADQUIRENTE | NÚMERO DE DOCUMENTO ADQUIRENTE | VALOR RESUMEN
  ```

  "En caso del Valor Resumen, esta información podrá consignarse en la representación impresa, **fuera del código QR**".
- **Características técnicas:**
  - QR Code 2005 (ISO/IEC 18004:2006), sin Micro QR;
  - nivel de corrección de errores **Q**;
  - módulo mínimo de 0,190 mm;
  - codificación UTF-8;
  - parte inferior de la representación impresa;
  - tamaño máximo de 6 × 6 cm;
  - zona de silencio de 1 mm;
  - color negro.
- **Comparación con el legado** (`ticketBoletaElectronica.jrxml:484-490`):
  - usa "BOLETA DE VENTA|FACTURA" en lugar del **código** de tipo (01/03);
  - usa `serie-número` en un solo campo en lugar de dos;
  - usa la fecha `dd/MM/yyyy`, cuando la norma exige "el mismo formato empleado en el comprobante" (UBL: `yyyy-MM-dd`).

  ⚠️ La forma exacta de la fecha y de los importes en el QR ("mismo formato que el comprobante") se fija en T6 con los *fixtures*.
- **Impacto:**
  - `ComprobanteFirmado.qr` se arma con este orden.
  - `hash` = DigestValue en base 64.
  - Para `12`: QR en la parte inferior, nivel Q, máximo 6 cm.
  - El legado **no** se preserva en este punto (L5 cambia).

## 6. Endpoints beta y producción (P-SUN-16; `FAC_ENDPOINTS_*`) — ✅ VERIFICADO (salvo la GRE)

**Fuente:** orientación SUNAT, [Servicios Web disponibles](https://orientacion.sunat.gob.pe/01-servicios-web-disponibles) y [Pautas servicio BETA](https://orientacion.sunat.gob.pe/12-pautas-servicio-beta). Norma: Anexo 6, 6.1.1 ("la dirección será comunicada a través de la página web de la SUNAT").

| Variable propuesta | URL (agregar `?wsdl` para obtener el WSDL) | Estado |
|---|---|---|
| `FAC_ENDPOINTS_BETA_BILL` | `https://e-beta.sunat.gob.pe/ol-ti-itcpfegem-beta/billService` | ✅ |
| `FAC_ENDPOINTS_PROD_BILL` | `https://e-factura.sunat.gob.pe/ol-ti-itcpfegem/billService` | ✅ |
| `FAC_ENDPOINTS_PROD_CONSULTA_CDR` | `https://e-factura.sunat.gob.pe/ol-it-wsconscpegem/billConsultService` | ✅ |
| `FAC_ENDPOINTS_PROD_CONSULTA_VALIDEZ` | `https://e-factura.sunat.gob.pe/ol-it-wsconsvalidcpe/billValidService` | ✅ |
| GRE (REST) | §7 | ❌ |

- **Métodos** (Anexo 6, 6.1.1):
  - `sendBill` (ZIP con un documento → ZIP con la CDR);
  - `sendSummary` (RC/RA → ticket);
  - `getStatus` (ticket → estado y CDR);
  - `sendPack` (lote de hasta 1 000 XML → ticket; no se usa).
- **Seguridad** (6.1.2): WS-Security, UsernameToken, "su código de usuario y la Clave SOL".
  - ✅ (conf. 2026-12-10, manual del programador, may-2021, §2.2): `Username` = **RUC concatenado con el usuario SOL**; `Password` = clave SOL.
  - La clave "**debe ser una clave de tipo secundaria**" con el perfil "**Envío de documentos electrónicos - Grandes emisores**".
- ✅ (conf. 2026-12-10) **`getStatus.statusCode`:** `0` procesó correctamente, `98` en proceso, `99` proceso con errores. El `content` (CDR) solo viene con 0 o 99 (manual §2.5).
- ✅ (conf. 2026-12-10) **Códigos del CDR y errores** (manual §4.1):

  | Rango | Tipo | Consecuencia |
  |---|---|---|
  | 0100–0999 | Excepciones propias de SUNAT | El documento se considera **no informado**: se reintenta |
  | 1000–1999 | Excepciones de formato o estructura del contribuyente | No informado: se corrige y se reenvía |
  | 2000–3999 | Rechazo | Factura o NC: número usado e inválido → reemisión. RC y RA: se rechaza todo el documento y se reenvía corregido |
  | ≥ 4000 | Observaciones | Válido → `OBSERVADO` |

- ✅ (conf. 2026-12-10) La lista oficial "Servicios WEB disponibles" (`cpe.sunat.gob.pe/sites/default/files/2026-05/…`, en `fuentes/`) confirma las cuatro URLs de la tabla y **ya no lista los servicios SOAP de la GRE**.
- **Ambiente beta:**
  - credenciales públicas publicadas por SUNAT: usuario `{RUC}MODDATOS`, clave `MODDATOS` (no son un secreto);
  - "no es necesario contar con un certificado digital registrado en SUNAT";
  - solo prueba estructuras de facturas, boletas y notas;
  - "No usar esta ruta para hacer pruebas de estrés".
- **Homologación:** ya no existe ese ambiente para el SEE-Del contribuyente (eliminado por la RS 287-2017, §11).
- **Legado:** la orientación aún lista GRE SOAP (`e-beta…/ol-ti-itemision-guia-gem-beta/billService` y `e-guiaremision.sunat.gob.pe/ol-ti-itemision-guia-gem/billService`). La norma vigente (Anexo 13, §7) exige REST. **No usar.**
- **Impacto:**
  - `FAC_ENDPOINTS_*` con estos valores.
  - Simulador (T3): WSDL de `billService`.
  - La prueba de carga del simulador **no** se repite contra beta.

## 7. GRE: API y requisitos (H-FAC-06; P-SUN-14b) — ✅ norma / ❌ URLs

**Norma (✅).** RS 097-2012 Anexo N.º 13 "Aspectos técnicos del servicio de recepción", según el [anexo de la RS 000123-2022](https://www.sunat.gob.pe/legislacion/superin/2022/anexo-123-2022.pdf), modificado por el [anexo III de la RS 000108-2026](https://www.sunat.gob.pe/legislacion/superin/2026/anexo-000108-2026.pdf) (vigente desde 01-06-2026):

- **REST:**
  - `POST`: ZIP con un único XML más **el hash del ZIP** → **ticket**. Desde el 01-06-2026 solo se exige el hash del ZIP; antes también el del XML.
  - `GET`: con el ticket → JSON con el estado y, si terminó, la CDR adjunta.
- **Seguridad:** OAuth 2.0, tokens JWT "utilizando las credenciales y su clave SOL".
- **Hash:** SHA-256.
- **Nombre de archivo:** `RUC-09-TAAA-n.zip`. La serie empieza por **T** (remitente) o **V** (transportista); el número tiene de 1 a 8 dígitos.
- **Requisitos:**
  - Art. 34 (RS 000123-2022): enviar "antes del inicio del traslado" y "Antes del inicio del traslado el remitente … debe contar con la **CDR con estado aceptada**".
  - Art. 35: la CDR trae "la información necesaria para generar el **código QR**" de la GRE.
- **Catálogos de la GRE:**
  - 20 (motivo de traslado) y 61–65: RS 000123-2022.
  - 61 "Documentos relacionados aplicables a las GRE (versión 2.0)": RS 000108-2026.
  - La RS 000108-2026 también hace obligatoria la fecha de inicio del traslado en ciertos supuestos (Anexo 12).
- **Quién emite la GRE remitente** ([RCP art. 18, compilación SUNAT](https://www.sunat.gob.pe/legislacion/comprob/regla/capituloV.pdf)): en transporte privado, "el propietario o poseedor de los bienes al inicio del traslado, con ocasión de su **transferencia** … **remisión entre establecimientos de una misma empresa** y otros" (18.1.1). Una GRE por cada punto de llegada y destinatario.
  - **P-SUN-14b (decisión tuya):** la norma exige guía también en la **venta con despacho** a cargo del vendedor.
  - Las excepciones del art. 21 del RCP no se revisaron (⚠️).

**URLs e interfaz exactas (❌ NO OFICIAL – confirmar manualmente con el [Manual de servicios web de la plataforma nueva GRE](https://cpe.sunat.gob.pe/sites/default/files/inline-files/Manual_Servicios_GRE%20(1)_0.pdf), bloqueado por HTTP 403):**
- **Token** — ⚠️ PARCIAL (conf. 2026-12-10). La URL, el método `POST`, los campos `grant_type=password`, `client_id`, `client_secret`, `username` y `password`, y la respuesta con `expires_in` están confirmados en la guía oficial SUNAT de los servicios REST de CPE de servicios públicos (`SUNAT_CPE_SSPP_TOKEN_Guia_operacion-Servicios.xlsx`, en `fuentes/`). Esa guía usa la **misma API de seguridad**, pero no la GRE: el *scope* y el uso para la GRE siguen sin verificar. Detalle (extracto de buscador del manual oficial):
  - `POST https://api-seguridad.sunat.gob.pe/v1/clientessol/{client_id}/oauth2/token/` con `grant_type=password` y `scope=https://api-cpe.sunat.gob.pe`, más `client_id`, `client_secret`, `username` = RUC + usuario SOL, y `password` = clave SOL;
  - vigencia de 1 hora;
  - `client_id` y `client_secret` se generan una vez en el menú SOL.
- **Envío y consulta** (fuente secundaria: documentación de la librería Greenter, [deepwiki](https://deepwiki.com/thegreenter/gre-api/4.1-sending-documents)):
  - `POST https://api-cpe.sunat.gob.pe/v1/contribuyente/gem/comprobantes/{ruc}-{tipo}-{serie}-{numero}` con `archivo.nomArchivo`, `archivo.arcGreZip` (base64) y `archivo.hashZip`;
  - `GET …/comprobantes/envios/{numTicket}`.
- **Ambiente beta REST de la GRE:** no verificado.

**GRE rechazada (✅ conf. 2026-12-10, manual del programador §4.1):** "se rechaza el documento completo … tampoco se invalidan los números … El emisor debe corregir el problema y volver a enviar … Puede utilizar el mismo nombre de archivo". **A diferencia de la factura**, una GRE `RECHAZADO` **se corrige y se reenvía con el mismo número**.

**Impacto:**
- El adaptador `gre` es REST/OAuth2 (no el cliente SOAP).
- La GRE **se envía en línea al firmarla**, con reintentos cortos, no en la corrida horaria; la transferencia no puede iniciar el traslado sin la CDR.
- Las credenciales GRE (`client_id`/`secret`) se agregan a la bóveda (H-FAC-01).

## 8. Forma de pago y cuotas (P-SUN-21) — ✅ VERIFICADO (los tags UBL ❌)

**Fuente:** [RS 193-2020](https://www.sunat.gob.pe/legislacion/superin/2020/193-2020.pdf) (05-11-2020), [anexo I](https://www.sunat.gob.pe/legislacion/superin/2020/anexo1-193-2020.pdf) (RS 097-2012 Anexo N.º 1, factura). Vigencia: **01-09-2021** ([RS 042-2021](https://www.sunat.gob.pe/legislacion/superin/2021/042-2021.pdf), 19-03-2021).

- **Campo 49-A "Forma de pago"** (factura; condición de emisión y requisito mínimo):
  - **Contado:** el importe total se paga en la fecha de emisión.
  - **Crédito:** se paga total o parcialmente después de la emisión.
- **64-A "Monto neto pendiente de pago":** obligatorio si es al crédito. Es el saldo del importe total "descontando las **retenciones del IGV, detracciones** … y otras deducciones".
- **64-B "Monto(s) y fecha(s) de vencimiento del pago único o de las cuotas":** obligatorio si es al crédito. Fecha `yyyy-mm-dd`.
- **Corrección:** NC del catálogo 09, código **13**, para corregir 64-A y 64-B (art. 22.3 c, RS 193-2020 art. 3.2). No anula la factura.
- **Alcance:** la obligación está en el Anexo 1 (**factura**). En la boleta no se halló una exigencia equivalente (⚠️: no se revisó el Anexo 2 vigente).
- ✅ (conf. 2026-12-10) **Tags UBL**, según las reglas de validación v2026-11-25 (Factura2_0, ítems 174–177) y `ValidaExprRegFactura-2.0.1.xsl` del 17-11-2026:
  - `cac:PaymentTerms` con `cbc:ID` = `FormaPago` y **un** `cbc:PaymentMeansID` ∈ `Contado` | `Credito` | `Cuota[0-9]{3}` (ERR-3246, 3461);
  - con `Credito`: `cbc:Amount` = monto neto pendiente (no mayor que `PayableAmount`, ERR-3265; moneda igual a la del documento, ERR-2071);
  - cada `CuotaNNN`: `cbc:Amount` y `cbc:PaymentDueDate`, **posterior** a `IssueDate`;
  - **ERROR desde el 01-01-2022:**
    - 3244: falta FormaPago;
    - 3247: `Contado` y `Credito` a la vez;
    - 3249: `Credito` sin cuotas, si el adquirente tiene RUC;
    - 3319: la suma de las cuotas ≠ monto pendiente;
    - 3252: cuota sin `Credito`.
  - En la **boleta** el validador no exige la forma de pago (`ValidaExprRegBoleta` no la valida).
- **Impacto:**
  - `ComprobanteEmitido` (de `09`) debe traer la forma de pago y las cuotas (monto y vencimiento).
  - Con P-SUN-22 (sin retenciones ni detracciones), 64-A = importe total pendiente.

## 9. Conservación legal y puesta a disposición (FAC-R7) — ✅ VERIFICADO

- **Qué conservar** (RS 097-2012 art. 25.1, "de conformidad con … el numeral 7 del artículo 87 del Código Tributario"): "almacenar, archivar y conservar los comprobantes de pago electrónicos, las notas electrónicas y las constancias de rechazo que emita y reciba … así como los resúmenes diarios y las comunicaciones de baja" ([separata El Peruano 29-04-2012](http://contenido.app.sunat.gob.pe/insc/NormasLegales/Res+Superintend/RS+097+2012+SUNAT+Sistema+emision+electr%C3%B3nica+desde+sistemas+contrib.pdf); la RS 000048-2026 modifica solo el 25.2).
- **Cuánto tiempo:**
  - Código Tributario, art. 87.7: "**cinco (5) años o durante el plazo de prescripción del tributo, el que fuera mayor**". Los 5 años se cuentan "a partir del uno (1) de enero del año siguiente a la fecha de vencimiento de la presentación de la declaración" (texto del D. Leg. 1372, vigente desde el 03-08-2018).
  - Art. 43, prescripción: 4 años; **6 años** si no se presentó la declaración; 10 años para el agente de retención o percepción que no pagó. Se cuenta según el art. 44 y puede interrumpirse o suspenderse (arts. 45-46).
  - Fuente: [TUO del Código Tributario, DS 133-2013-EF, compilación SUNAT al 26-06-2026](https://www.sunat.gob.pe/legislacion/codigo/textoCompleto-TUO-CT.pdf).
  - **Cálculo orientativo** (⚠️ interpretación, no asesoría tributaria): para un comprobante de un año *A*, el caso de 6 años sin interrupciones llega hasta alrededor del **31-12 del año A + 7**.
- **Puesta a disposición (obligación nueva para la spec):** "el emisor electrónico deberá poner a disposición del adquirente o usuario, **a través de una página web**, los comprobantes … por el plazo de **un año**, contado desde la emisión … podrá leerlos, descargarlos e imprimirlos". Además debe "definir una forma de **autenticación** que garantice que sólo el adquirente … podrá acceder".
  - Fuentes: art. 25 (separata 2012) y la orientación vigente [Otorgamiento y conservación BV](https://orientacion.sunat.gob.pe/05-otorgamiento-y-conservacion-boleta-de-venta-electronica-desde-see-contribuyente).
- **Impacto:**
  - FAC-R7 queda con "max(5 años, prescripción)".
  - **Propuesta:** no purgar nada en esta entrega (coherente con P-SUN-29) y crear el parámetro `FAC_RETENCION_ANIOS` con valor por defecto 10.
  - Pregunta nueva sobre el portal web del adquirente: P-SUN-33 (§14).

## 10. Certificado digital (H-FAC-01.3) — ✅ VERIFICADO

- **Definición 2.12 "Firma digital"** (RS 097-2012, texto original; la RS 251-2012 sustituyó la definición conservando los requisitos, ⚠️ la RS 251-2012 no se leyó directamente): el certificado digital deberá:
  - "a) Contar con los nombres y apellidos, la denominación o razón social y el **número de RUC del titular**. En caso este último sea persona natural, adicionalmente … el número del documento de identidad";
  - "b) Tener, por lo menos, un **nivel de seguridad medio**".
- **Confirmación vigente:** orientación SUNAT [04. Certificado Digital](https://orientacion.sunat.gob.pe/04-certificado-digital): "Si es persona jurídica, debe contener el RUC de la empresa".
- **Registro:** el emisor debe registrar en SOL "por lo menos un certificado digital vigente que será usado en la emisión electrónica" (art. 6.3 a.i, [RS 287-2017](https://www.sunat.gob.pe/legislacion/superin/2017/287-2017.pdf)). No se puede verificar por API: se documenta en la pantalla de configuración.
- ✅ (conf. 2026-12-10, manual del programador, may-2021, §3.1) **Requisitos técnicos:**
  - formato X.509 v3;
  - clave privada de al menos 1024 bits;
  - identificar al titular (nombre, apellidos y DNI) y "el número de RUC de la empresa que representa";
  - "El número de RUC deberá estar consignado en el campo **OU (Organizational Unit)** del atributo Subject Name";
  - comunicarlo antes a SUNAT ("Actualización de certificado digital" en SOL);
  - debe estar "vigente y no revocado, ya que el receptor de SUNAT valida estos dos requisitos".
- **Impacto:** H-FAC-01.3 pasa a "el *Subject* DEBE contener el RUC del tenant en el OU; si no, **se rechaza la carga**" (decisión del usuario, P-SUN-34). Además, se valida X.509 v3 y una clave de al menos 1024 bits.

## 11. Hechos de ADR-010 (canal directo u OSE) — ✅ VERIFICADO (salvo lo marcado)

| Hecho de ADR-010 | Verificado | Fuente |
|---|---|---|
| Para el envío directo hace falta la condición de emisor electrónico | ✅ Por elección (art. 6: indicarlo en SOL, RUC habido y activo, renta de 3.ª categoría) o por designación de SUNAT | RS 287-2017 (art. 6 de la RS 097-2012) |
| Certificado digital registrado | ✅ Modalidad I: registrar en SOL un certificado vigente y un correo. Modalidad II: autorizar a un PSE | RS 287-2017 art. 6.3 |
| Homologación | ✅ **Eliminada** para el emisor por elección | RS 287-2017 (considerandos y art. 6) |
| Usuario SOL secundario | ✅ (conf. 2026-12-10) "Debe ser una clave de tipo secundaria", con el perfil "Envío de documentos electrónicos - Grandes emisores" | Anexo 6, 6.1.2; manual del programador, may-2021, §2.2 |
| SUNAT expone SOAP `sendBill`, `sendSummary`, `getStatus` | ✅ (más `sendPack`) | Anexo 6, 6.1.1 |
| Ambiente beta gratuito | ✅ Sin certificado registrado; credenciales MODDATOS | Orientación "Pautas servicio BETA" |
| El OSE valida y emite la CDR | ✅ Interfaz `sendBill`/`sendSummary`/`getStatus`, "la dirección será comunicada por el OSE" | RS 117-2017 Anexo B ([anexo C RS 113-2018](https://www.sunat.gob.pe/legislacion/superin/2018/anexoC-113-2018.pdf)) |
| **Contribuyentes obligados a usar OSE** | ✅ Principales contribuyentes (nacionales, Intendencia Lima, intendencias regionales y zonales) con **ingresos anuales ≥ 300 UIT** están "obligados a utilizar el **SEE-OSE y/o el SEE-SOL**" desde el 1 de julio del año siguiente. Es decir, **no pueden enviar directo** | [RS 239-2018](https://www.sunat.gob.pe/legislacion/superin/2018/239-2018.pdf) (10-10-2018), modificada por [RS 044-2019](https://www.sunat.gob.pe/legislacion/superin/2019/044-2019.pdf) (27-02-2019). En los índices 2019–2026 no hay modificaciones posteriores |
| Costo del OSE por documento | No es normativo (contrato privado) | — |

**Impacto:** ADR-010 C se sostiene. Se puede agregar una advertencia en la configuración: "si la empresa es principal contribuyente con ingresos ≥ 300 UIT, el canal debe ser OSE".

## 12. Versiones de UBL, XSD y catálogos — ⚠️ PARCIAL

- **UBL:** "Desde el 1 de julio de 2018 solo se puede utilizar la versión **2.1**" (definición de formato digital, RS 287-2017). ✅ Hoy solo es válido UBL 2.1.
- **Anexo 8 (catálogos):** SUNAT no publica en `sunat.gob.pe/legislacion` una versión numerada única; el consolidado está en `cpe.sunat.gob.pe` (bloqueado). Últimas modificaciones normativas encontradas:

| Catálogo | Última modificación encontrada | Vigente desde |
|---|---|---|
| 01 Tipo de documento | RS 000048-2026 anexo IX (agrega 25 "Documento de atribución" y 56 "Comprobante de pago SEAE / DAE-SEAE") | 01-01-2027 |
| 06 Tipo de documento de identidad | RS 000123-2022 anexo II | 13-07-2022 |
| 09 Tipo de NC | RS 193-2020 anexo III (código 13) | 01-09-2021 |
| 10 Tipo de ND | RS 000048-2026 (agrega 13 "Penalidades") | 01-01-2027 |
| 11 Tipo de valor de venta (RC) | RS 000048-2026 (06–09 gratuitas; deroga el ítem 5) | 01-01-2027 |
| 16 Tipo de precio | No se halló modificación posterior a 2017 | — |
| 18 Modalidad de traslado | No se halló modificación posterior | — |
| 20 Motivo de traslado | RS 000123-2022 anexo II (sustituido) | 13-07-2022 |
| 51 Tipo de operación | RS 000048-2026 anexo IX | 01-01-2027 |
| 61 Documentos relacionados GRE | RS 000108-2026 anexo I ("versión 2.0") | 01-06-2026 |

- ✅ (conf. 2026-12-10) **Reglas de validación vigentes:** `AjustesValidacionesCPEv20261125.xlsx` (versión del 25-11-2026) y las XSL `ValidaExprReg*-2.0.1` del 17-11-2026 (`fuentes/`). Incluyen el **Anexo 8 consolidado** (hoja "Catálogos") y la tabla completa de **códigos de retorno**. Versiones exigidas:

  | Documento | `UBLVersionID` | `CustomizationID` |
  |---|---|---|
  | Factura, boleta y NC | 2.1 | 2.0 |
  | RC (`SummaryDocuments`) | 2.0 | 1.1 |
  | RA (`VoidedDocuments`) | 2.0 | 1.0 |

- ⚠️ (conf. 2026-12-10) **Desde el 01-01-2027:**
  - las validaciones del IGV aceptan "cambio de tasa de 15 %" (ERR-2993, 3291, 3279, 3504; OBS-4019, 4290, 4310);
  - el RC agrega el campo "Tasa del IGV" para operaciones gravadas;
  - se posterga al 01-01-2027 una serie de ajustes antes previstos para el 01-08-2026.

  ✅ (conf. 2026-12-10) Es la tasa especial y temporal de las **MYPE de restaurantes, hoteles y alojamientos turísticos**:

  | Año | IGV | IPM | Tasa aplicable |
  |---|---|---|---|
  | 2026 | 8 % | 2,5 % | 10,5 % |
  | 2027 | 12 % | 3 % | 15 % |
  | Desde 2028 | — | — | 18 % general |

  Requisitos: ventas ≤ 1 700 UIT y al menos 70 % de los ingresos de esas actividades. Fuentes: [orientación SUNAT](https://orientacion.sunat.gob.pe/reduccion-del-igv-para-restaurantes-hoteles-y-alojamiento-turisticos-1) (consultada el 2026-12-10) y la [Ley 32219](https://busquedas.elperuano.pe/dispositivo/NL/2357993-3).

  Impacto: tasas de IGV como datos con vigencia (`06`, P-IGV-01), y el RC con tasa por línea desde 2027 (P-SUN-37, respondida). Las funciones de restaurante siguen DIFERIDAS.
- ✅ (conf. 2026-12-10) **Paquete XSD:** `Archivos XSD (1).zip`, descargado por el usuario de `cpe.sunat.gob.pe`, con 101 XSD fechados el 28-02-2022.
  - Carpeta `2.1/`: UBL 2.1 estándar de OASIS (`maindoc/UBL-Invoice-2.1.xsd`, `UBL-CreditNote-2.1.xsd`, `UBL-DespatchAdvice-2.1.xsd`, `UBL-ApplicationResponse-2.1.xsd` para el CDR, y `common/` con firma y XAdES). En la 2.1, SUNAT no agrega esquemas propios; sus datos van en `ext:UBLExtensions`.
  - Carpeta `2.0/`: esquemas propios de SUNAT para el RC y la RA (`maindoc/UBLPE-SummaryDocuments-1.0.xsd`, `UBLPE-VoidedDocuments-1.0.xsd`, con `common/UBLPE-SunatAggregateComponents-1.0/1.1.xsd`).
  - El XSD valida la estructura; las XSL `ValidaExprReg*` (17-11-2026) validan las reglas de negocio. T5 usa ambos.
  - `XSL Actualizado al 17112026_2.zip` no trae XSD, y el `SFS_v-2.6.zip` era el facturador SFS.
  - El `XSD.ZIP` enlazado desde la orientación (`contenido.app.sunat.gob.pe`) es de **2015** (era UBL 2.0): **no usar**.
- **Impacto:** T3 carga los catálogos desde el consolidado oficial que descargues (§13) y deja la fuente y la fecha en `catalogos_sunat`. Los cambios de 2027 (01, 10, 11, 51) no afectan los tipos 01/03/07 del alcance.

## 13. Pendiente de descarga manual (fuente oficial bloqueada para lectura automática)

**Estado (2026-12-10):** el usuario descargó un primer lote; el índice, con versión, fecha y SHA-256, está en [`fuentes/README.md`](fuentes/README.md) (los binarios no se versionan).
- Llegaron: el 5 (manual del programador, may-2021), el RC (guía v2, ene-2018) y las guías XML de factura, boleta y NC, que son la **v1.0 de may-2017** y por eso **no** incluyen la forma de pago de 2021.
- Segundo lote: **2 (reglas de validación v2026-11-25 y XSL del 17-11-2026) y 3 (Anexo 8 consolidado, dentro de esas reglas)**. La hoja "Comunicación de Baja" de las reglas cubre la estructura de la RA.
- **Siguen pendientes:**
  - 1, XSD: ✅ recibido el 2026-12-10 (§12);
  - 6, manual GRE: según el usuario (2026-12-10) **no está publicado en `cpe.sunat.gob.pe/guias-y-manuales`**. T9 fija las URLs con el Anexo 13, la guía oficial del token (§7) y una prueba controlada contra SUNAT. Lo que quede sin fuente oficial se marca NO OFICIAL y lo aprueba el usuario.

Descargar desde un navegador en `https://cpe.sunat.gob.pe/guias-y-manuales` y dejar en `facturacion/docs/fuentes/` (no versionar si pesan mucho; anotar versión y fecha):

1. Paquete **XSD UBL 2.1** vigente (T3/T5).
2. **Reglas de validación** / listado de validaciones vigente, con su versión y fecha (T5).
3. **Anexo 8 consolidado** (catálogos, Excel o PDF) (T3).
4. Guías XML UBL 2.1: factura, boleta, NC, **resumen diario** y **comunicación de baja**, con la forma de pago (T5/T8).
5. **Manual del programador** (composición del usuario WS-Security, códigos de `getStatus`, rangos de error del CDR) (T7).
6. **Manual de servicios web de la plataforma nueva GRE** (URLs del token, envío y consulta; ambiente de pruebas) (T9).

## 14. Cambios propuestos a la spec (**aplicados el 2026-12-10**)

**Decisiones del usuario (2026-12-10):**
- se aceptan todas las propuestas;
- **P-SUN-31:** boletas **solo por RC**;
- **P-SUN-14b:** la GRE **también** en la venta con despacho;
- **P-SUN-33:** portal del adquirente = **servicio nuevo**;
- **P-SUN-34:** sin RUC en el OU → **se rechaza** la carga;
- **P-SUN-35:** campo `otorgado` en `AnulacionVentaSolicitada`;
- **P-SUN-36:** retención de **10 años**, sin purga automática;
- zona horaria `America/Lima` (confirmada);
- **R65:** plazo de la baja contado desde la emisión (base `GENERACION`, por ERR-2957);
- **R66:** `09-ventas` actualizada (`otorgado`, forma de pago y cuotas, `GuiaVentaSolicitada`);
- **R67:** la tasa del 15 % es norma, no decisión del usuario (P-SUN-37);
- **R68 y R69:** en `09`, `otorgado` lo indica el usuario en el diálogo de anulación (sí por defecto), y la guía de la venta se pide desde el detalle, con el peso bruto ingresado a mano (P-VEN-07 y P-VEN-08);
- **R70:** el paquete XSD está en `fuentes/` (§12).

- **`requirements.md`:**
  - quitar "PENDIENTE DE VERIFICAR" y citar este documento;
  - H-FAC-01.3: el certificado DEBE contener el RUC;
  - H-FAC-03: tabla de plazos (§2);
  - H-FAC-04: bloques de 500 y opción individual permitida;
  - H-FAC-05: condición "no otorgado", RA por fecha de emisión y `FIRMADO` → enviar primero;
  - H-FAC-06: REST/OAuth2, CDR antes del traslado, envío en línea;
  - FAC-R7: max(5 años, prescripción) y la obligación de la web de 1 año;
  - L5: formato del QR normativo (no el del legado).
- **`design.md`:**
  - columna `base_computo` en `reglas_anulacion`;
  - `otorgado` en el payload de anulación;
  - adaptador `gre` REST con credenciales GRE en la bóveda;
  - `FAC_ENDPOINTS_*` (§6);
  - `FAC_RETENCION_ANIOS`.
- **ADR-010:** reemplazar "PENDIENTE DE CONFIRMAR" por la tabla del §11.
- **`preguntas.md`:**
  - P-SUN-13b, P-SUN-15 y P-SUN-16 → RESPONDIDAS (con referencia a este documento);
  - P-SUN-20: plazos RESPONDIDOS, contingencia parcial;
  - P-SUN-21 → RESPONDIDA (tags UBL en T5);
  - P-SUN-31: norma verificada; decisión de negocio pendiente;
  - P-SUN-14b: norma verificada (art. 18 del RCP); decisión pendiente.
- **Preguntas nuevas:**
  - **P-SUN-33:** ¿Quién implementa el portal web, con autenticación del adquirente, para la consulta y descarga durante 1 año (art. 25)? ¿`12`, `14` o un servicio nuevo?
  - **P-SUN-34:** si el RUC no aparece en el *Subject* del certificado, ¿se rechaza la carga (propuesta) o solo se advierte?
  - **P-SUN-35:** ¿Cómo informa Ventas si el comprobante fue **otorgado** (ticket entregado o envío electrónico) para decidir entre baja y NC?
  - **P-SUN-36:** `FAC_RETENCION_ANIOS`: ¿10 por defecto y sin purga automática (propuesta)?
  - **P-SUN-37** (conf. 2026-12-10): tasa IGV del 15 % desde el 01-01-2027 y "Tasa del IGV" en el RC. ¿A qué operaciones o empresas aplica, y qué spec dueña (ventas o impuestos) la modela? Mientras tanto, `facturacion` toma la tasa del evento y no la fija en el código.
- **`tasks.md`:** marcar T2.

## 15. Fuentes (consultadas el 2026-12-10)

| Fuente | Fecha de la norma | Vigencia relevante | Enlace |
|---|---|---|---|
| RS 097-2012/SUNAT (separata El Peruano) | 29-04-2012 | 01-06-2012 | [PDF](http://contenido.app.sunat.gob.pe/insc/NormasLegales/Res+Superintend/RS+097+2012+SUNAT+Sistema+emision+electr%C3%B3nica+desde+sistemas+contrib.pdf) |
| RS 287-2017/SUNAT | 08-11-2017 | Día siguiente a su publicación | [PDF](https://www.sunat.gob.pe/legislacion/superin/2017/287-2017.pdf) |
| RS 113-2018/SUNAT, anexo C (Anexo B de SEE-OSE) | 2018 | — | [PDF](https://www.sunat.gob.pe/legislacion/superin/2018/anexoC-113-2018.pdf) |
| RS 239-2018/SUNAT | 10-10-2018 | — | [PDF](https://www.sunat.gob.pe/legislacion/superin/2018/239-2018.pdf) |
| RS 309-2018/SUNAT | 28-12-2018 | QR desde 01-01-2020 | [PDF](https://www.sunat.gob.pe/legislacion/superin/2018/309-2018.pdf) |
| RS 044-2019/SUNAT | 27-02-2019 | — | [PDF](https://www.sunat.gob.pe/legislacion/superin/2019/044-2019.pdf) |
| RS 114-2019/SUNAT y anexo VI | 27-05-2019 | 01-07-2019 / 01-01-2020 | [PDF](https://www.sunat.gob.pe/legislacion/superin/2019/114-2019.pdf) · [anexo VI](https://www.sunat.gob.pe/legislacion/superin/2019/anexoVI-114-2019.pdf) |
| RS 244-2019/SUNAT | 26-11-2019 | 01-02-2020 (art. 4) | [PDF](https://www.sunat.gob.pe/legislacion/superin/2019/244-2019.pdf) |
| RS 000193-2020/SUNAT y anexos I y III | 05-11-2020 | 01-09-2021 | [PDF](https://www.sunat.gob.pe/legislacion/superin/2020/193-2020.pdf) · [anexo I](https://www.sunat.gob.pe/legislacion/superin/2020/anexo1-193-2020.pdf) · [anexo III](https://www.sunat.gob.pe/legislacion/superin/2020/anexo3-193-2020.pdf) |
| RS 000042-2021/SUNAT | 19-03-2021 | — | [PDF](https://www.sunat.gob.pe/legislacion/superin/2021/042-2021.pdf) |
| RS 000150-2021/SUNAT | 2021 | — | [PDF](https://www.sunat.gob.pe/legislacion/superin/2021/150-2021.pdf) |
| RS 000123-2022/SUNAT y anexo | 08-07-2022 | 13-07-2022 | [PDF](https://www.sunat.gob.pe/legislacion/superin/2022/123-2022.pdf) · [anexo](https://www.sunat.gob.pe/legislacion/superin/2022/anexo-123-2022.pdf) |
| RS 000003-2023/SUNAT | 04-01-2023 | Día siguiente a su publicación | [PDF](https://www.sunat.gob.pe/legislacion/superin/2023/000003-2023.pdf) |
| RS 000048-2026/SUNAT y anexo | 26-03-2026 | **01-01-2027** (postergada) | [PDF](https://www.sunat.gob.pe/legislacion/superin/2026/000048-2026.pdf) · [anexo](https://www.sunat.gob.pe/legislacion/superin/2026/anexo-000048-2026.pdf) |
| RS 000108-2026/SUNAT, anexo y fe de erratas | 29-05-2026 | 01-06-2026 | [PDF](https://www.sunat.gob.pe/legislacion/superin/2026/000108-2026.pdf) · [anexo](https://www.sunat.gob.pe/legislacion/superin/2026/anexo-000108-2026.pdf) · [fe de erratas](https://www.sunat.gob.pe/legislacion/superin/2026/feErratas-000108-2026.pdf) |
| RS 000143-2026/SUNAT | 29-07-2026 (El Peruano 31-07-2026) | — | [PDF](https://www.sunat.gob.pe/legislacion/superin/2026/000143-2026.pdf) |
| TUO del Código Tributario (DS 133-2013-EF) | Compilación al 26-06-2026 | — | [PDF](https://www.sunat.gob.pe/legislacion/codigo/textoCompleto-TUO-CT.pdf) |
| Reglamento de Comprobantes de Pago, cap. V (compilación SUNAT) | — | — | [PDF](https://www.sunat.gob.pe/legislacion/comprob/regla/capituloV.pdf) |
| Orientación SUNAT: Servicios Web, Pautas BETA, Resumen diario, Otorgamiento y conservación, Certificado digital | Sin fecha | — | [WS](https://orientacion.sunat.gob.pe/01-servicios-web-disponibles) · [Beta](https://orientacion.sunat.gob.pe/12-pautas-servicio-beta) · [RC](https://orientacion.sunat.gob.pe/04-resumen-diario-boleta-de-venta-electronica) · [Conservación](https://orientacion.sunat.gob.pe/05-otorgamiento-y-conservacion-boleta-de-venta-electronica-desde-see-contribuyente) · [Certificado](https://orientacion.sunat.gob.pe/04-certificado-digital) |
| Índices de RS 2019–2026 | — | — | [2026](https://www.sunat.gob.pe/legislacion/superin/2026/indices/indcor.htm) (y los equivalentes de cada año) |
| ❌ Manual GRE (cpe, 403) · ❌ Greenter/deepwiki (secundaria) | — | — | [Manual GRE](https://cpe.sunat.gob.pe/sites/default/files/inline-files/Manual_Servicios_GRE%20(1)_0.pdf) · [deepwiki](https://deepwiki.com/thegreenter/gre-api/4.1-sending-documents) |
