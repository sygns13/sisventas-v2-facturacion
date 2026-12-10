# sisventas-v2 — facturacion

Servicio de facturación electrónica SUNAT de la v2 (Go): arma y firma UBL 2.1 al recibir `ComprobanteEmitido` (ADR-004), envía en batch por el canal de la empresa (ADR-010), guarda XML/ZIP/CDR, resumen diario, comunicación de baja y GRE.

- Spec: `.specs/11-facturacion-sunat/` (workspace `SistemaVentas2020`).
- Normativa verificada: [`docs/normativa.md`](docs/normativa.md) (T2).
- Estructura de repos: ADR-018.
- Licencia: propietaria, todos los derechos reservados (ver `LICENSE`).
