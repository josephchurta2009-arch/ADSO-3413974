# B6. Contrato, Matriz de Terminos de Referencia (TdR) y ANS — SIGRES

---

## 1. Lista de verificacion para elaboracion del contrato (12 elementos)

| # | Elemento contractual obligatorio | Seccion de la propuesta / artefacto donde se cumple | Estado |
|---|---|---|---|
| 1 | Identificacion de las partes | Propuesta v1.1 (`B3` / `B7` encabezado) y Acta `B5` | Completo |
| 2 | Objeto del contrato | `B3` Seccion 1 (Resumen ejecutivo: implementacion SIGRES 3 sedes) | Completo |
| 3 | Alcance (inclusiones y exclusiones) | `B3` Seccion 3 (Inclusiones, exclusiones y supuestos) | Completo |
| 4 | Valor total del contrato y discriminacion de IVA | `B2-Presupuesto-SIGRES.xlsx` y `B7` v1.1 (`$100.117.080 COP` con IVA) | Completo |
| 5 | Forma e hitos de pago | `B3` Seccion 11 (40 % inicio, 30 % Hito 2, 30 % Hito 3) | Completo |
| 6 | Plazos y cronograma de ejecucion | `B3` Seccion 6 (EDT de 11 tareas, ruta critica de 40 dias habiles) | Completo |
| 7 | Entregables verificables | `B3` Seccion 3 y `A2` Fichas tecnicas (software, nube, 3 kits POS, 6 tabletas) | Completo |
| 8 | Criterios de aceptacion | `A2` Caracteristicas medibles (pruebas de 60 concurrentes, <= 5 s cocina) | Completo |
| 9 | Garantias y soporte post-entrega | `B3` Seccion 10 (12 meses software, 24 meses POS, 12 meses tabletas) | Completo |
| 10 | Propiedad intelectual y titularidad | `A3` (Ley 23/1982 y Decision Andina 351), `A4` y `B3` Seccion 11 | Completo |
| 11 | Confidencialidad y proteccion de datos personales | `A3` (Ley 1581 de 2012 y Decreto 1074 de 2015) | Completo |
| 12 | Acuerdos de Niveles de Servicio (ANS), vigencia y terminacion | `B6` Seccion 3 (ANS) y `B3` Seccion 12 (vigencia 30 dias) | Completo |

---

## 2. Matriz de cumplimiento contra Terminos de Referencia (TdR)

| # | Requisito de los Terminos de Referencia (TdR) | Estado | Evidencia en la entrega |
|---|---|---|---|
| TdR-01 | Soportar minimo 250 usuarios registrados y 60 usuarios concurrentes en 3 sedes | **Cumple** | `A2` (`FT-SW-01`), `A5` parametro 1 y pruebas de carga definidas en `T10` de `B3`. |
| TdR-02 | Garantizar disponibilidad operativa igual o superior al 99,5 % mensual | **Cumple** | `A2` (`FT-SW-02`), `B1` comparativo DigitalOcean y tabla ANS de `B6`. |
| TdR-03 | Cumplir normatividad colombiana de proteccion de datos (Ley 1581/2012) y derechos de autor | **Cumple** | `A3-Referente-Tecnico.md` y clausulas contractuales en `B3` Seccion 11. |
| TdR-04 | Entregar equipamiento POS y dispositivos moviles completos para las 3 sedes | **Cumple** | `A2` (`FT-HW-01`, `FT-HW-02`), `B1` TechPOS Colombia y `B2` presupuesto. |
| TdR-05 | No superar el tope presupuestal de `$110.000.000 COP` en el primer ano (incluyendo IVA) | **Cumple** | `B2` (`$99.403.080 COP`) y `B7` v1.1 ajustada (`$100.117.080 COP` <= `$110 M`). |
| TdR-06 | Integracion directa con datafonos bancarios en fase inicial | **No cumple** *(excluido por alcance)* | Rechazado tecnicamente en `B5` (`S4`) y declarado en exclusiones de `B3` Seccion 3 (contemplado para fase 2). |

---

## 3. Acuerdo de Niveles de Servicio (ANS / SLA) — Version 1.1 ajustada

| # | Metrica | Valor comprometido | Ventana de medicion | Fuente de medicion | Compensacion por incumplimiento |
|---|---|---|---|---|---|
| 1 | **Disponibilidad mensual del sistema** | `>= 99,5 %` (maximo 3,6 h de caida no programada al mes) | Mensual (00:00 a 24:00) | Monitor de uptime externo y consola DigitalOcean | Descuento del **5 %** en la mensualidad de soporte por cada 0,5 % adicional de indisponibilidad, hasta tope del 20 %. |
| 2 | **Tiempo de respuesta (comanda a cocina / API p95)** | `<= 5 segundos` (cocina) / `<= 500 ms` (API p95) | Mensual en horario pico | Logs de tiempo de API y pruebas de monitoreo sintetico | Revision de optimizacion prioritaria en <= 48 horas sin costo para el cliente. |
| 3 | **RPO (Punto objetivo de recuperacion)** *(ajustado en v1.1)* | `<= 12 horas` (snapshots automaticos cada 12 h) | Diaria (03:00 y 15:00) | Registro automatico de snapshots en Managed PostgreSQL | Verificacion inmediata y ajuste de politica de respaldo sin cargo adicional. |
| 4 | **RTO (Tiempo objetivo de recuperacion)** | `<= 2 horas` ante incidente critico | Por incidente critico | Bitacora de incidentes y tickets de soporte | Extension de 1 semana gratuita de soporte tecnico por cada incidente que supere las 2 horas. |
