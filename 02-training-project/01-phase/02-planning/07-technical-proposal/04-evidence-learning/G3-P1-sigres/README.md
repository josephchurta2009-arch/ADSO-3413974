# G3 · Propuesta tecnica · README de entrega

## 1. Identificacion

| Campo | Valor |
|---|---|
| Producto | P1 Especificaciones tecnicas |
| Usuario de GitHub del autor | josephchurta2009-arch |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | C |
| Caso de estudio (nombre del proyecto de mi fork) | SIGRES — Sistema Integral de Gestion para Restaurantes |
| Fecha de la ultima actualización | 2026-12-04 |
| Plazo de entrega | A mas tardar el sabado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Que reutilice de mi trabajo del ano

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Como lo reutilice |
|---|---|---|
| Requisitos funcionales y no funcionales base (SRS) | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-sigres/03-Matriz-Requisito-CU.md` | Tome los 17 RF y los 12 RNF para definir las metas medibles de la ficha `FT-SW-01` y los 8 items de esfuerzo en `A6`. |
| Referencia de stack tecnologico y modelo de datos | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-sigres/04-Modelo-Entidad-Relacion.md` | Tome las tecnologias declaradas (PostgreSQL, Node.js/Express, React, QR) para dimensionar las licencias e inventariar las 6 dependencias en `A4`. |

## 3. Que ajuste o construi desde cero

| Artefacto | Que cambie o construi | Por que (necesidad del caso o criterio de la rubrica) |
|---|---|---|
| A1 y A2 (Formato y 4 fichas tecnicas) | Construi un formato de 14 campos basado en ISO/IEC/IEEE 29148 y diligencie 4 fichas (2 de software y 2 de hardware) sin marcas comerciales y con 6+ caracteristicas medibles. | Criterios C1 y C2 de `Rubricas_G3.md` aplicados a la Variante C (250 usuarios, 60 concurrentes, 3 sedes, 99,5 %). |
| A3 (Referente tecnico legal) | Construi tabla con 5 referentes (Ley 1581/2012 + Decreto 1074/2015, Ley 23/1982, Decision Andina 351/1993, ISO/IEC 25010 y Ley 1273/2009) con enlaces oficiales y fecha de consulta, separados de reglas internas. | Criterio C3 de `Rubricas_G3.md`. |
| A4, A5 y A6 (Licencias, condiciones tecnicas y economicas) | Construi dimensionamiento de 7 componentes + 6 dependencias + decision de licencia comercial; 6 parametros de capacidad con formulas y hoja `.xlsx` con formulas vivas a 12 y 36 meses. | Criterios C4, C5 y C6 de `Rubricas_G3.md`, respetando el tope de $110.000.000 COP de la Variante C. |

## 4. Enlaces a los entregables

### Solo Producto 1

- [x] A1. Formato de ficha tecnica: [A1-Formato-Ficha-Tecnica.md](./A1-Formato-Ficha-Tecnica.md)
- [x] A2. Fichas tecnicas diligenciadas (4 o mas): [A2-Fichas-Tecnicas.md](./A2-Fichas-Tecnicas.md)
- [x] A3. Referente tecnico (4 referentes obligatorios con fecha y enlace de verificacion; un quinto opcional): [A3-Referente-Tecnico.md](./A3-Referente-Tecnico.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [A4-Dimensionamiento-Licencias.md](./A4-Dimensionamiento-Licencias.md)
- [x] A5. Estimacion de condiciones tecnicas (5 o mas parametros): [A5-Condiciones-Tecnicas.md](./A5-Condiciones-Tecnicas.md)
- [x] A6. Estimacion preliminar de condiciones economicas (hoja de calculo con formulas): [A6-Estimacion-Economica.xlsx](./A6-Estimacion-Economica.xlsx)

## 5. Autoevaluacion de minimos (marca solo lo que verificaste)

| Minimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / caracteristicas medibles por ficha | 4 fichas / 6 a 7 por ficha |
| [P1] Referentes tecnicos (4 o mas) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decision Andina 351 y un estandar | 5 referentes / si |
| [P1] Componentes de licencias / dependencias inventariadas | 7 componentes / 6 dependencias |
| Mis hojas de calculo usan formulas | si |

## 6. Historial de trabajo

| Fecha | Que hice ese dia | Commits |
|---|---|---|
| 2026-12-02 | Generacion inicial de A1, A2, A3, A4, A5 y A6 (Excel con formulas) para Variante C | 6 commits en G3-P1-sigres |
| 2026-12-04 | Revision final, verificacion de minimos y publicacion de README | Commit de cierre en G3-P1-sigres |

Regla: commits en al menos 2 dias distintos entre la publicacion de la guia y la entrega, con un minimo de 3 commits por producto.

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para que la use |
|---|---|---|
| Secretaria del Senado - Ley 1581 de 2012 (http://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html) | 2026-12-02 | Verificar exigencias de proteccion de datos personales en A3. |
| Funcion Publica - Decreto 1074 de 2015 (https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608) | 2026-12-02 | Verificar reglamentacion de la Ley 1581 en A3. |
| Secretaria del Senado - Ley 23 de 1982 (http://www.secretariasenado.gov.co/senado/basedoc/ley_0023_1982.html) | 2026-12-02 | Verificar marco de derechos de autor en Colombia para A3 y A4. |
| Funcion Publica - Decision Andina 351 de 1993 (https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=37917) | 2026-12-02 | Verificar proteccion de software y licenciamiento en A3 y A4. |
| ISO - ISO/IEC 25010:2011 (https://www.iso.org/standard/35733.html) | 2026-12-02 | Referente tecnico de calidad de producto software en A3. |

## 8. Uso de herramientas de IA (declaracion)

| Herramienta | Para que la use | Que parte del producto | Como verifique el resultado |
|---|---|---|---|
| Asistente de IA | Estructurar los documentos tecnicos segun `Rubricas_G3.md` y generar el libro `.xlsx` con formulas | A1, A2, A3, A4, A5, A6 | Verifique los parametros de la Variante C, las formulas de la hoja A6 y las citas normativas en las fuentes oficiales. |

## 9. Declaracion de autoria

Declaro que este producto es de mi autoria, que lo elabore reutilizando y ajustando el trabajo que realice durante el ano en mi fork, que las fuentes estan citadas, que los usos de IA estan declarados arriba y que puedo explicar cada decision y cada calculo en la verificacion oral del sabado 5 de diciembre de 2026. Si trabaje con companeros de equipo, lo indico aqui: caso base del proyecto formativo SIGRES trabajado en equipo; todas las fichas, calculos de Variante C y redaccion de esta carpeta son individuales.

Declaro ademas que no inclui datos personales reales ni documentos reales de terceros en este repositorio publico.

Usuario de GitHub: josephchurta2009-arch · Fecha: 2026-12-04
