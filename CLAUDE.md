# CLAUDE.md — sisventas-v2/facturacion

Guía para Claude Code en este repo. Spec: [`../../.specs/11-facturacion-sunat/`](../../.specs/11-facturacion-sunat/) (requirements, design, tasks). Firma: ADR-004. Canal: ADR-010. Numeración: ADR-009. Estructura de repos: ADR-018 (`../../.specs/adr/`).

## Qué es

Facturación electrónica SUNAT de la v2 (Go): consumidor de `ComprobanteEmitido` → UBL 2.1 → XSD → firma XMLDSig → `ComprobanteFirmado`; batch de envío (`sendBill`, `sendSummary`, `getStatus`) por el puerto `CanalEnvio` (SUNAT directo u OSE); resumen diario (RC), comunicación de baja (RA), GRE opcional; bóveda cifrada del certificado y credenciales.

## Comandos

- `gitleaks detect` — escaneo de secretos.
- Pendiente: compilar, probar, lint y levantar el servicio (T3, desde la plantilla `plataforma/templates/go-service`).

## Arquitectura

- `docs/normativa.md` (T2, aprobada el 2026-12-10): reglas normativas verificadas con fuente oficial, fecha y enlace. Toda regla de plazos, anulación, QR, endpoints, GRE y versiones de XSD/catálogos sale de aquí.
- `docs/fuentes/`: documentos oficiales de SUNAT descargados a mano (`cpe.sunat.gob.pe` bloquea la descarga automática). **Los binarios no se versionan**: solo `fuentes/README.md` (índice con SHA-256). Las reglas de validación (`AjustesValidacionesCPEv*.xlsx`) y las XSL `ValidaExprReg*` son la referencia para los catálogos (T3) y para el UBL (T5). Si se reemplazan por una versión nueva, se actualizan el índice y la normativa §12.
- Pendiente (design §1): `dominio/`, `ubl/`, `firma/`, `canal/`, `batch/`, `boveda/`, `simulador/` (T3–T9).

## Reglas de oro

- No modificar nada fuera de `sisventas-v2/`. El legado (`Angular-Frontend`, `Java-Backend`, `bd`) es solo lectura.
- Sin secretos en git: `.env`, certificados (`*.pfx`, `*.p12`…) y llaves están en `.gitignore`; `gitleaks detect` debe salir limpio. No copiar secretos del legado. Certificado y clave SOL reales: solo por la API de la bóveda (R21), nunca en archivos ni en el chat.
- E/S no bloqueante, deadlines y cancelación (ADR-007). Multiempresa: tenant del token + RLS (ADR-005).
- Reglas normativas como datos (`reglas_anulacion`, plazos), citando `docs/normativa.md`; no codificar plazos fijos.
- Si una decisión no está en la spec o en una ADR aceptada: detenerse y preguntar.
- Rama principal `master`. Una tarea de `tasks.md` = una rama `tarea/<spec>-<Tn>` = un PR. Commits convencionales. Sin merge sin revisión del usuario.
- Al terminar una tarea: marcar la casilla en `.specs/<spec>/tasks.md`, actualizar `trazabilidad.md`/`preguntas.md` si corresponde y este archivo si cambian comandos o convenciones.
