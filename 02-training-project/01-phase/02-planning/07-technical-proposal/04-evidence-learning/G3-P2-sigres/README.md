# G3 · Propuesta tecnica · README de entrega

## 1. Identificacion

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta tecnica y validacion |
| Usuario de GitHub del autor | josephchurta2009-arch |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | C |
| Caso de estudio (nombre del proyecto de mi fork) | SIGRES — Sistema Integral de Gestion para Restaurantes |
| Fecha de la ultima actualización | 2026-12-04 |
| Plazo de entrega | A mas tardar el sabado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Que reutilice de mi trabajo del ano

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Como lo reutilice |
|---|---|---|
| Fichas tecnicas y costos preliminares (P1) | `02-training-project/01-phase/02-planning/07-technical-proposal/04-evidence-learning/G3-P1-sigres/` | Use las fichas `FT-SW-02`, `FT-HW-01`, `FT-HW-02` y la hoja `A6` como base exacta para el comparativo `B1` y el presupuesto `B2`. |
| Arquitectura de 3 capas de G1 | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-sigres/` | Adapte y redibuje el esquema cliente-servidor en un diagrama de despliegue propio con nodos, protocolos y trazabilidad hacia el presupuesto `B2`. |

## 3. Que ajuste o construi desde cero

| Artefacto | Que cambie o construi | Por que (necesidad del caso o criterio de la rubrica) |
|---|---|---|
| B1 y B2 (Comparativo y Presupuesto) | Construi comparativo de 2 categorias x 3 proveedores reales con TCO a 36 meses y libro `.xlsx` con formulas vivas, trazabilidad a nodos, contingencia por riesgos (8,30 %), IVA 19 % y margen 20 %. | Criterios C1 y C2 de `Rubricas_G3.md` bajo tope de $110.000.000 COP (Variante C). |
| B3 y B4 (Propuesta v1.0 y Presentacion) | Redacte propuesta de 12 secciones con EDT de 11 tareas y ruta critica (40 dias), matriz de 6 riesgos y guion de 10 diapositivas con 4 objeciones. | Criterios C3 y C4 de `Rubricas_G3.md`. |
| B5, B6 y B7 (Acta, Contrato/TdR/ANS y v1.1) | Documente acta de validacion con `TheKelex` (4 sugerencias, 1 rechazada, 2 ajustes cuantificados), lista de 12 elementos de contrato, 6 TdR, 4 metricas ANS y propuesta v1.1. | Criterios C5, C6 y C7 de `Rubricas_G3.md`. |

## 4. Enlaces a los entregables

### Solo Producto 2

- [x] B1. Analisis comparativo de proveedores (2 categorias, 3 alternativas cada una): [B1-Comparativo-Proveedores.md](./B1-Comparativo-Proveedores.md)
- [x] B2. Presupuesto de software y hardware (hoja de calculo con formulas, columna de trazabilidad a los nodos del diagrama y fila de margen): [B2-Presupuesto-SIGRES.xlsx](./B2-Presupuesto-SIGRES.xlsx)
- [x] B3. Propuesta tecnica (12 secciones, 6 a 12 paginas, diagrama de arquitectura o despliegue) version 1.0: [B3-Propuesta-Tecnica-v1.0.md](./B3-Propuesta-Tecnica-v1.0.md) · [arquitectura-despliegue.svg](./arquitectura-despliegue.svg) · [arquitectura-despliegue.drawio](./arquitectura-despliegue.drawio)
- [x] B4. Presentacion a la contraparte: [B4-Presentacion-Contraparte.md](./B4-Presentacion-Contraparte.md)
- [x] B5. Acta de validacion (sugerencias clasificadas y ajustes): [B5-Acta-Validacion.md](./B5-Acta-Validacion.md)
- [x] B6. Lista de verificacion para contrato, matriz de cumplimiento de terminos de referencia y ANS: [B6-Contrato-TdR-ANS.md](./B6-Contrato-TdR-ANS.md)
- [x] B7. Propuesta ajustada version 1.1 con control de cambios: [B7-Propuesta-Ajustada-v1.1.md](./B7-Propuesta-Ajustada-v1.1.md)

## 5. Autoevaluacion de minimos (marca solo lo que verificaste)

| Minimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoria / criterios que suman 100 % | 3 por categoria (6 total) / si |
| [P2] Riesgos en la matriz (6 o mas) / tareas de la EDT (10 o mas, con duracion y predecesoras) | 6 riesgos / 11 tareas |
| [P2] Sugerencias clasificadas (4 o mas) / ajustes de parametros (2 o mas) | 4 sugerencias / 2 ajustes |
| [P2] Fecha del acta de validacion (anterior a la entrega) | 2026-12-02 |
| Mis hojas de calculo usan formulas | si |

## 6. Historial de trabajo

| Fecha | Que hice ese dia | Commits |
|---|---|---|
| 2026-12-02 | Generacion inicial de B1, B2 (.xlsx), B3 (.md + .drawio/.svg), B4, B5 y B6 para Variante C | 8 commits en G3-P2-sigres |
| 2026-12-04 | Incorporacion de propuesta ajustada v1.1 (B7) y publicacion de README | 2 commits de cierre en G3-P2-sigres |

Regla: commits en al menos 2 dias distintos entre la publicacion de la guia y la entrega, con un minimo de 3 commits por producto.

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para que la use |
|---|---|---|
| DigitalOcean Pricing (https://www.digitalocean.com/pricing) | 2026-12-02 | Precios de Droplets, Managed PostgreSQL y backups para B1 y B2. |
| AWS EC2 Pricing (https://aws.amazon.com/ec2/pricing/) | 2026-12-02 | Cotizacion de alternativa descartada en Categoria 1 (B1). |
| Microsoft Azure Pricing (https://azure.microsoft.com/en-us/pricing/) | 2026-12-02 | Cotizacion de alternativa 3 en Categoria 1 (B1). |
| MercadoLibre Colombia / Falabella / Alkosto | 2026-12-02 | Referencias de precios de kits POS, impresoras 80 mm y tabletas en Categoria 2 (B1). |

## 8. Uso de herramientas de IA (declaracion)

| Herramienta | Para que la use | Que parte del producto | Como verifique el resultado |
|---|---|---|---|
| Asistente de IA | Estructurar documentos de B1 a B7 segun `Rubricas_G3.md` y generar el libro `.xlsx` y el diagrama de despliegue | B1 a B7 | Verifique las formulas de Excel (IVA, contingencia 8,30 %, margen), la coherencia entre nodos del diagrama y rubros, y el calculo de ruta critica (40 dias). |

## 9. Declaracion de autoria

Declaro que este producto es de mi autoria, que lo elabore reutilizando y ajustando el trabajo que realice durante el ano en mi fork, que las fuentes estan citadas, que los usos de IA estan declarados arriba y que puedo explicar cada decision y cada calculo en la verificacion oral del sabado 5 de diciembre de 2026. Si trabaje con companeros de equipo, lo indico aqui: caso base del proyecto formativo SIGRES trabajado en equipo; el comparativo, presupuesto, propuesta, acta y ajustes son individuales (contraparte de validacion: `TheKelex`).

Declaro ademas que no inclui datos personales reales ni documentos reales de terceros en este repositorio publico.

Usuario de GitHub: josephchurta2009-arch · Fecha: 2026-12-04
