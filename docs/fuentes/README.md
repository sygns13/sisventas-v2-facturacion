# Fuentes oficiales descargadas a mano (T2)

`cpe.sunat.gob.pe` bloquea la descarga automatizada (HTTP 403), así que estos archivos los descargó el usuario desde un navegador el 2026-12-10.

**Los binarios no se versionan** (son públicos y se pueden volver a descargar): ver `.gitignore`. Este índice deja el nombre, el SHA-256 abreviado (primeros 16 caracteres) y para qué sirve cada uno. Contexto: [`../normativa.md`](../normativa.md) §13.

| Archivo | SHA-256 (16) | Versión / fecha | Uso |
|---|---|---|---|
| `AjustesValidacionesCPEv20261125.xlsx` | `97f399ecc5899716` | **Reglas de validación CPE v2026-11-25**; incluye el Anexo 8 consolidado (hoja "Catálogos"), los códigos de retorno y el control de cambios | Fuente principal para T3 (catálogos), T5 (UBL y forma de pago) y T7 (códigos del CDR) |
| `Archivos XSD (1).zip` | `5cac9d9353521340` | **Paquete XSD de SUNAT**, 101 XSD del 28-02-2022: `2.1/` (UBL 2.1 de OASIS) y `2.0/` (UBLPE de SUNAT: RC, RA y `SunatAggregateComponents`) | Validación XSD en T5 (factura, boleta, NC y GRE con `2.1/maindoc`) y T8 (RC y RA con `2.0/maindoc`) |
| `XSL Actualizado al 17112026_2.zip` | `4f47b5a97eaba5f7` | 16 XSL de validación `ValidaExprReg*` (2.0.1 y 1.x), 17-11-2026; **sin XSD** | Validación local en T5 (no reemplaza al XSD) |
| `Estructuras.xlsx` | `bc4a041dd38f0be3` | Estructuras SEE-SFS (TXT/JSON) más catálogos | No aplica (SFS); sirve de referencia cruzada de catálogos |
| `SUNAT_CPE_SSPP_TOKEN_Guia_operacion-Servicios (2)_1 (2).xlsx` | `778ec027486a9246` | Guía de los servicios REST de CPE de servicios públicos (token, envío, consulta) | Confirma la API de seguridad OAuth2 (T9, GRE). **Trae credenciales de ejemplo: no copiarlas** |
| `Listado de observaciones que migran a Error_0 (1).xlsx` (y su copia `(3)`) | `3f72e791c7afa084` | Lista de OBS que pasan a ERROR | T5 (tratar esas OBS como errores) |
| `AjustesValidaciones_Boleto Aereo_v20260227.xlsx`, `Reglas de Validación Recibos de servicios públicos 02.07.2026.xlsx` | `0489ceb3a84182ce`, `916e59ab586aedb1` | Otros tipos de CPE | No aplica |
| `Manual del Servicio WEB de Gestión de Proveedores … RHE_FE.docx`, `Manual_Servicios_Confirmacion_13012022 (1) (4).docx` | `531ad9ab559ccb2e`, `9b288e0fa3e48913` | Plataforma de confirmación RHE/FE | No aplica |
| `manual_programador (1).pdf` | `7ea4dc729d41949e` | Manual del programador SEE-Del contribuyente, mayo 2021 | WS-Security, `getStatus`, CDR, certificado, códigos de error (T4, T6, T7) |
| `Descarga aquí los Servicios WEB Disponibles - Incluye DDJJ de Boletos aéreos.pdf` | `22ce8120b22d1448` | Publicado en `cpe.sunat.gob.pe/sites/default/files/2026-05/` | Endpoints beta y producción (T7) |
| `GUIA_Resumen_de_Boletas_11-01-2018 (2)_2_0 (1)_0.pdf` | `2d16cd5d9dfd2905` | Guía del RC, versión 2, enero 2018 | Estructura del RC y estados 1, 2 y 3 (T8) |
| `guia+xml+factura+version 2-1+1+0 (2)_0 (2).pdf` | `5cd43c9168e4f970` | Guía XML de la factura UBL 2.1, v1.0, mayo 2017 | T5 (no trae la forma de pago, que es de 2021) |
| `guia+xml+boleta+version 2-1+1+0_0_0 (2).pdf` | `9b6ad6ee3ca16087` | Guía XML de la boleta UBL 2.1, v1.0, mayo 2017 | T5 |
| `guia+xml+nota de crédito+version 2-1+1+0_0_0 (2).pdf` | `6ebba82492449ec4` | Guía XML de la NC UBL 2.1, v1.0, mayo 2017 | T5 |
| `guia+xml+nota de débito+version 2-1+1+0_0_0 (2).pdf` | `d10dfd115325d9be` | Guía XML de la ND UBL 2.1, v1.0, mayo 2017 | Fuera de alcance (P-VEN-04) |
| `guia_resumen_de_contingencia_0.pdf` | `0b7b9c5e6669cbe2` | Guía del resumen de contingencia | Runbook (P-SUN-20) |
| `Otros_Aspectos_Interes_OSE (1).pdf` | `fe037fa4d815a137` | Aspectos del OSE | ADR-010 (adaptador OSE) |
| `Manual-de-Consulta-Integrada-de-Comprobante-de-Pago-por-ServicioWEB_v2_0.pdf` | `9a008cb9f31249bd` | Consulta integrada, v2.0 | Referencia (no está en el alcance) |
| `Manual Usuario_Gestión Proveedores_Plataforma Confirmación RHE_FE V.2.pdf` | `29617c13bc09ae32` | v2 | Referencia (no está en el alcance) |
| `Guia+elaboracion+datos+tributarios+recomendados+version+1.0+(ago2013).pdf` | `1b68f30b197c55a3` | v1.0, agosto 2013 | Referencia histórica |
| `Facturador Sunat - Instructivo.pdf`, `Especificaciones Técnicas de Instalación (1).pdf`, `Estructura del Archivo Plano - Facturador SUNAT (1).pdf` | `272a61aa0a87b87d`, `256717f3e274b0fd`, `d21b0d924dc820e2` | SEE-SFS | No aplica (otro sistema de emisión) |
| `000003-2023.pdf`, `000048-2026.pdf`, `000143-2026.pdf`, `114-2019.pdf`, `123-2022.pdf`, `244-2019.pdf` | `db0d9ba0ada64aa2`, `098212468fdadce3`, `a96a028fdc873cc5`, `6cbde49b1b0f4597`, `80ba7e64e32a21a2`, `231b868848ce20ff` | Resoluciones (normativa §15) | Copia local de las RS citadas |
| `anexo-092-2018.pdf` (y su copia `(1)`), `anexoA-117-2017 (1).pdf`, `anexoXIII-1-B-114-2019 (1).pdf`, `anexoXIII-2-C-114-2019 (1).pdf` | `61518aab36660ba7`, `66a7fffd621a5e14`, `7aa28de4ebd6f541`, `7fc0f853b8b35879` | Anexos de RS | Referencia |
| `04. Resumen Diario - Boleta de Venta Electrónica _ ORIENTACION.html` (+ `_files/`) | `2f71351ab32eafec` | Página de orientación guardada | Ya citada en la normativa §2 |

**Aún faltan** (normativa §13; se piden en la tarea que los necesita):
- Manual de servicios web de la plataforma nueva GRE (T9): no está publicado en `cpe.sunat.gob.pe/guias-y-manuales` (usuario, 2026-12-10).
