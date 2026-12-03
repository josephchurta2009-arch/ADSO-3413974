# B3. Propuesta Tecnica Documentada — SIGRES (Version 1.0)

**Cliente:** Restaurante Multi-Sede (Escenario Variante C — 3 sedes, 250 usuarios, 60 concurrentes)
**Autor (GitHub):** josephchurta2009-arch
**Fecha:** 2026-12-02
**Vigencia de la oferta:** 30 dias calendario a partir de la fecha de emision.

---

## 1. Resumen ejecutivo

La presente propuesta tecnica describe el diseno, implementacion, equipamiento y puesta en marcha del **Sistema Integral de Gestion para Restaurantes (SIGRES)** bajo las condiciones de la **Variante C**: **250 usuarios totales**, **60 usuarios concurrentes en hora pico**, **3 sedes operativas** y un nivel de disponibilidad objetivo del **99,5 % mensual**.

La solucion combina una plataforma web administrativa y de caja, una aplicacion movil para meseros en salon y un menu digital accesible por codigo QR para clientes, respaldados por infraestructura en nube gestionada y equipamiento POS en cada sede. La inversion total estimada para el primer ano (incluyendo desarrollo, hardware, nube, licencias, capacitacion, reserva de contingencia del 8,30 % e IVA del 19 %) asciende a **$99.403.080 COP**, ubicandose **$10.596.920 COP por debajo** del tope presupuestal de $110.000.000 COP.

---

## 2. Entendimiento de la necesidad

Actualmente, la operacion simultanea en multiples sedes sin un sistema integrado genera demoras en la transmision de pedidos entre salon y cocina, inconsistencias en inventarios de insumos, errores manuales de facturacion y ausencia de consolidacion financiera en tiempo real para la gerencia. SIGRES resuelve esta problematica centralizando los datos en una arquitectura cliente-servidor en tiempo real.

---

## 3. Alcance: inclusiones, exclusiones y supuestos

- **Inclusiones:** Desarrollo de los 8 modulos funcionales del SRS (17 RF), despliegue en nube con certificado TLS, suministro de 3 kits POS (terminal + impresora termica 80 mm) y 6 tabletas operativas, capacitacion presencial en las 3 sedes y soporte mensual por 12 meses.
- **Exclusiones:** Adecuaciones electricas o de cableado estructurado en los locales, contratacion del servicio de internet ISP de cada sede, e integracion con pasarelas de pago bancarias externas o plataformas de domicilio de terceros (contempladas para fase futura).
- **Supuestos:** Cada sede contara con enlace de internet estable minimo de 20 Mbps simetricos y cobertura Wi-Fi interna en salon antes de la instalacion del hardware.

---

## 4. Solucion y arquitectura propuesta

SIGRES opera bajo una **arquitectura cliente-servidor de tres capas** con comunicacion cifrada sobre HTTPS/WSS y red privada entre el servidor de aplicaciones y la base de datos gestionada.

- **Diagrama editable:** [arquitectura-despliegue.drawio](./arquitectura-despliegue.drawio)
- **Imagen del diagrama:** [arquitectura-despliegue.svg](./arquitectura-despliegue.svg)

Componentes clave:
1. **Nodos Locales (3 Sedes):** 3 terminales POS con impresora termica (ESC/POS) para caja y 6 tabletas Android para meseros, mas acceso publico sin login mediante QR para clientes.
2. **Nodo Nube (DigitalOcean):** Reverse Proxy Nginx con TLS (Let's Encrypt), Droplet Ubuntu 24.04 LTS (4 vCPU / 8 GB RAM) ejecutando API REST Node.js + React, conectado por red privada VPC a PostgreSQL 16 gestionado.

---

## 5. Especificaciones tecnicas

Las especificaciones completas de software, nube y hardware, los referentes legales (Ley 1581 de 2012, Decreto 1074 de 2015, Ley 23 de 1982, Decision Andina 351 de 1993, ISO/IEC 25010), el dimensionamiento de licencias y las metas de capacidad se encuentran detalladas en los artefactos del Producto 1 (`G3-P1-sigres/A1` a `A5`).

---

## 6. Metodologia, cronograma y EDT con ruta critica

El proyecto se ejecuta bajo metodologia **Scrum** en iteraciones cortas. A continuacion se presenta la Estructura de Desglose de Trabajo (**EDT de 11 tareas**) con duracion en dias habiles, predecesoras y calculo de **ruta critica**:

| ID | Tarea de la EDT | Duracion (dias) | Predecesoras | Inicio temp. (ES) | Fin temp. (EF) | Inicio tard. (LS) | Fin tard. (LF) | Holgura (dias) | En ruta critica? |
|---|---|---|---|---|---|---|---|---|---|
| **T1** | Inicio, planificacion y configuracion de entorno nube | 3 | — | 0 | 3 | 0 | 3 | **0** | **Si** |
| **T2** | Diseno e implementacion de base de datos PostgreSQL | 4 | T1 | 3 | 7 | 3 | 7 | **0** | **Si** |
| **T3** | Modulo 1: Autenticacion JWT y gestion de roles | 4 | T2 | 7 | 11 | 7 | 11 | **0** | **Si** |
| **T4** | Modulo 3 y 6: Menu, categorias, mesas y codigos QR | 5 | T3 | 11 | 16 | 14 | 19 | 3 | No |
| **T5** | Modulo 2: Pedidos y sincronizacion tiempo real cocina | 8 | T3 | 11 | 19 | 11 | 19 | **0** | **Si** |
| **T6** | Modulo 4: Control de inventario e insumos | 5 | T4 | 16 | 21 | 22 | 27 | 6 | No |
| **T7** | Modulo 5: Facturacion, pagos y cierre de caja | 7 | T5 | 19 | 26 | 19 | 26 | **0** | **Si** |
| **T8** | Modulo 7 y 8: Reportes gerenciales y menu digital QR | 5 | T4, T7 | 26 | 31 | 26 | 31 | **0** | **Si** |
| **T9** | Adquisicion e instalacion de hardware POS en 3 sedes | 6 | T1 | 3 | 9 | 25 | 31 | 22 | No |
| **T10** | Pruebas integrales de carga (60 concurrentes) y QA | 5 | T6, T8, T9 | 31 | 36 | 31 | 36 | **0** | **Si** |
| **T11** | Capacitacion en 3 sedes y puesta en produccion (Hito Final) | 4 | T10 | 36 | 40 | 36 | 40 | **0** | **Si** |

- **Ruta critica calculada:** `T1 -> T2 -> T3 -> T5 -> T7 -> T8 -> T10 -> T11`
- **Duracion total del proyecto:** **40 dias habiles** (8 semanas).
- **Hitos clave:** Hito 1 (Dia 11: Core Auth + BD), Hito 2 (Dia 26: Pedidos + Facturacion), Hito 3 (Dia 40: Salida a produccion en 3 sedes).

---

## 7. Equipo y roles

| Rol en el proyecto | Responsabilidad principal | Dedicacion |
|---|---|---|
| Lider Tecnico / Backend | Arquitectura API REST, seguridad JWT, base de datos y despliegue nube | Tiempo completo |
| Desarrollador Frontend Web | Panel administrativo, modulo de caja, reportes y vista QR | Tiempo completo |
| Desarrollador Movil | Aplicacion operativa de meseros y pruebas en tabletas | Tiempo completo |
| Analista / QA | Pruebas funcionales, pruebas de carga (60 concurrentes) y capacitacion | Tiempo completo |

---

## 8. Costos y presupuesto

El desglose detallado con formulas vivas se presenta en [B2-Presupuesto-SIGRES.xlsx](./B2-Presupuesto-SIGRES.xlsx):

| Concepto | Ano 1 (COP) | Horizonte 36 meses (COP) |
|---|---|---|
| Talento humano (460 h desarrollo) | $43.700.000 | $43.700.000 |
| Licencias de software (GitHub + Workspace) | $4.224.000 | $12.672.000 |
| Hardware e infraestructura (3 Kits POS + 6 Tabletas) | $15.600.000 | $15.600.000 |
| Nube y operacion (DigitalOcean) | $4.608.000 | $13.824.000 |
| Capacitacion y soporte mensual | $9.000.000 | $22.200.000 |
| **Subtotal antes de contingencia e IVA** | **$77.132.000** | **$107.996.000** |
| Reserva de contingencia (8,30 %) | $6.400.000 | $6.400.000 |
| **Base gravable** | **$83.532.000** | **$114.396.000** |
| IVA (19 %) | $15.871.080 | $21.735.240 |
| **Total costo del proyecto con IVA** | **$99.403.080** | **$136.131.240** |

*Nota financiera:* El costo del primer ano (`$99.403.080 COP`) cumple el tope de `$110.000.000 COP` de la Variante C. En caso de oferta comercial llave en mano con margen del 20 % sobre el precio (`Costo / (1 - 0,20)`), el precio de venta calculado en `B2` es `$124.253.850 COP`.

---

## 9. Matriz de riesgos (Anexo B)

| N. | Riesgo | Causa | Probabilidad | Impacto (COP) | Valor esperado (COP) | Respuesta | Cubierto con reserva? |
|---|---|---|---|---|---|---|---|
| R1 | Retraso en sincronizacion cocina-mesero | Latencia Wi-Fi o WebSockets | 25 % | $8.000.000 | $2.000.000 | Mitigar | Si |
| R2 | Fluctuacion de TRM en nube/licencias | Alza del dolar > $4.000 | 30 % | $4.000.000 | $1.200.000 | Aceptar | Si |
| R3 | Caida de internet en una de las 3 sedes | Falla del operador ISP | 20 % | $6.000.000 | $1.200.000 | Mitigar | Si |
| R4 | Ajustes menores en reglas de facturacion | Cambios durante validacion | 25 % | $8.000.000 | $2.000.000 | Mitigar | Si |
| R5 | Demora en entrega de hardware POS | Escasez de inventario local | 15 % | $5.000.000 | $750.000 | Transferir | No |
| R6 | Rotacion de personal en capacitacion | Alta rotacion en restaurantes | 20 % | $3.000.000 | $600.000 | Mitigar | No |

**Reserva de contingencia:** `$6.400.000 COP` (8,30 % del subtotal).

---

## 10. Garantias y soporte

- **Software propio:** Garantia de correccion de defectos de codigo por 12 meses sin costo adicional y soporte tecnico mensual en horario operativo.
- **Hardware:** Garantia de 24 meses para terminales POS e impresoras termicas, y 12 meses para tabletas operativas.

---

## 11. Condiciones comerciales y propiedad intelectual

- **Forma de pago sugerida:** 40 % al inicio del proyecto (Hito 0), 30 % contra entrega de modulos centrales (Hito 2) y 30 % contra entrega a satisfaccion en las 3 sedes (Hito 3).
- **Propiedad intelectual:** Bajo Ley 23 de 1982 y Decision Andina 351 de 1993, los derechos patrimoniales del codigo base pertenecen al equipo desarrollador, otorgando al cliente licencia comercial de uso perpetua (o suscripcion operativa) limitada a sus 3 sedes.

---

## 12. Vigencia de la oferta y anexos

Esta propuesta tiene vigencia de **30 dias calendario**. Anexos referenciados: `B1-Comparativo-Proveedores.md`, `B2-Presupuesto-SIGRES.xlsx`, `arquitectura-despliegue.svg` y especificaciones de `G3-P1-sigres`.
