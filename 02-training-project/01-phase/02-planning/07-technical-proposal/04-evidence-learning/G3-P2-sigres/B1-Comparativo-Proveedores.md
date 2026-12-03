# B1. Analisis Comparativo de Proveedores — SIGRES (Variante C)

Se evaluan **2 categorias** contra las mismas especificaciones definidas en las fichas del Producto 1 (`FT-SW-02` y `FT-HW-01`/`FT-HW-02` para 3 sedes, 250 usuarios, 60 concurrentes, disponibilidad >= 99,5 %). Todas las fuentes fueron consultadas el **2026-12-02** y la TRM aplicada es **$4.000 COP/USD**.

Los calculos de TCO a 36 meses y la matriz ponderada con formulas vivas se encuentran tambien en la hoja `Comparativo_TCO` del libro [B2-Presupuesto-SIGRES.xlsx](./B2-Presupuesto-SIGRES.xlsx).

---

## Categoria 1 · Infraestructura en la Nube (App + Base de Datos Relacional Gestionada)

**Especificacion base (`FT-SW-02`):** >= 4 vCPU, >= 8 GB RAM (App) + 2 GB RAM (BD), >= 160 GB SSD, >= 4 TB transferencia, respaldo diario, SLA >= 99,5 %.

| Alternativa | Configuracion equivalente | Costo mensual (USD / COP) | TCO 36 meses (COP) | Enlace y fecha de consulta |
|---|---|---|---|---|
| **1. DigitalOcean (Recomendada)** | Droplet 4 vCPU / 8 GB RAM / 160 GB SSD ($48 USD) + Managed PostgreSQL 2 GB RAM ($30 USD) + Backups/Snapshots ($18 USD) | $96 USD / $384.000 COP | **$13.824.000** | [digitalocean.com/pricing](https://www.digitalocean.com/pricing) (2026-12-02) |
| **2. AWS (Mejor descartada)** | EC2 `t3.large` (2 vCPU/8 GB) + EBS 160 GB + RDS PostgreSQL `db.t3.small` Multi-AZ + Transferencia | $148 USD / $592.000 COP | **$21.312.000** | [aws.amazon.com/ec2/pricing](https://aws.amazon.com/ec2/pricing/) (2026-12-02) |
| **3. Microsoft Azure** | VM `B2ms` (2 vCPU/8 GB) + Disco 160 GB + Azure Database for PostgreSQL Flexible | $135 USD / $540.000 COP | **$19.440.000** | [azure.microsoft.com/pricing](https://azure.microsoft.com/en-us/pricing/) (2026-12-02) |

**Matriz ponderada (pesos suman 100 %):**

| Criterio | Peso | DigitalOcean | AWS | Azure |
|---|---|---|---|---|
| Costo total a 36 meses (TCO) | 35 % | 95 | 65 | 72 |
| Cumplimiento tecnico (`FT-SW-02`) | 25 % | 92 | 96 | 90 |
| SLA y disponibilidad (>= 99,5 %) | 20 % | 90 | 95 | 92 |
| Facilidad de administracion y soporte | 10 % | 92 | 80 | 82 |
| Transparencia de facturacion (sin costos ocultos de red) | 10 % | 95 | 70 | 75 |
| **Puntaje ponderado total** | **100 %** | **93,1** | **80,3** | **81,9** |

**Recomendacion Categoria 1:** Se selecciona **DigitalOcean** (TCO 36 meses: `$13.824.000 COP`). Se descarta **AWS** (mejor descartada en robustez empresarial) y **Azure** porque elevan el TCO a 36 meses entre **$5,6 M y $7,5 M COP adicionales** por costos variables de transferencia y Multi-AZ que exceden la necesidad de 3 sedes sin aportar mejora perceptible sobre el SLA del 99,5 %.

---

## Categoria 2 · Hardware POS y Tabletas Operativas (3 Sedes)

**Especificacion base (`FT-HW-01` + `FT-HW-02`):** 3 Kits POS (Terminal All-in-One 8 GB/256 GB SSD/15" + Impresora Termica 80 mm ESC/POS) + 6 Tabletas (4 GB/64 GB/6000 mAh) con funda.

| Alternativa | Paquete por sede (x 3 sedes) | Costo unico por sede (COP) | TCO 36 meses (3 sedes + mant. preventivo) | Enlace y fecha de consulta |
|---|---|---|---|---|
| **1. TechPOS Colombia (Recomendada)** | Kit POS Caja + Impresora 80 mm + 2 Tabletas 10" con funda y garantia 24 meses en sitio | $5.200.000 | **$15.600.000** *(adquisicion)* | [mercadolibre.com.co](https://www.mercadolibre.com.co/) ref. kits POS (2026-12-02) |
| **2. Distribuidor Mayorista POS (Mejor descartada)** | Kit POS equivalente + 2 Tabletas compradas por separado sin garantia unificada en sitio | $5.850.000 | **$17.550.000** | [linio.com.co / falabella](https://www.falabella.com.co/) ref. POS y tabletas (2026-12-02) |
| **3. Retail Empresarial Nacional** | Equipos de gama corporativa con contrato de soporte extendido de marca | $6.400.000 | **$19.200.000** | [alkosto.com](https://www.alkosto.com/) ref. All-in-One y tabletas (2026-12-02) |

**Matriz ponderada (pesos suman 100 %):**

| Criterio | Peso | TechPOS Colombia | Mayorista POS | Retail Empresarial |
|---|---|---|---|---|
| Costo de adquisicion para 3 sedes | 35 % | 95 | 82 | 70 |
| Cumplimiento tecnico (`FT-HW-01` / `FT-HW-02`) | 25 % | 92 | 90 | 95 |
| Garantia en sitio (24 meses POS) | 20 % | 95 | 75 | 90 |
| Tiempo de entrega en las 3 sedes | 10 % | 90 | 85 | 88 |
| Soporte y repuestos termicos 80 mm | 10 % | 92 | 80 | 85 |
| **Puntaje ponderado total** | **100 %** | **93,5** | **82,7** | **83,6** |

**Recomendacion Categoria 2:** Se selecciona **TechPOS Colombia** (`$15.600.000 COP` para las 3 sedes). Se descartan las alternativas mayorista y retail porque incrementan la inversion inicial entre **$1.950.000 y $3.600.000 COP** sin incluir soporte unificado en sitio para las impresoras termicas y terminales de caja.
