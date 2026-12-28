---
created: 2026-09-04
modified: 2026-12-28
area: Cloud
tipo_nota: tecnica
status: creciendo
nivel-comprension: bien
proxima-revision: 2027-01-27
tiempo-repaso: 10min
prioridad: alta
innerlevel_card_id: obsidian-area-cloud-2026-12-27
innerlevel_last_sync: 2026-12-27
---

# Amazon Redshift

> [!info] Contexto captura
> **Fecha**: 2026-09-04 14:45
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Amazon Redshift es un servicio de data warehouse administrado de AWS, diseñado para analizar grandes volúmenes de datos mediante SQL.


### 🎯 Detalles / Contenido

Se utiliza para:

- Consultar terabytes o petabytes de información.
- Combinar datos de distintas fuentes.
- Ejecutar informes y análisis complejos.
- Alimentar dashboards de herramientas como QuickSight.
- Crear procesos de inteligencia empresarial y analítica histórica.

A diferencia de Athena y RDS *(Clave Examen CLF-C02 — Q54)*:

- **Amazon Redshift (Data Warehouse / OLAP):** almacenamiento columnar gestionado para **data warehousing** y consultas analíticas SQL complejas sobre terabytes o petabytes.
- **[[Amazon RDS]] / [[Amazon Aurora]] (OLTP):** bases de datos relacionales para transacciones operativas del día a día (pedidos, usuarios), **NO** son data warehouses.
- **[[Amazon Athena]]:** consultas SQL serverless directamente sobre archivos en S3 pagando por datos escaneados.


---

## 🔑 Keywords / Conceptos clave

`AWS`, `Redshift`, `SQL`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Qué servicio de AWS está diseñado específicamente para Data Warehousing en la nube?::Amazon Redshift, un servicio de data warehouse gestionado para ejecutar consultas analíticas SQL complejas a escala de petabytes (OLAP). #aws #redshift #clf-c02 #card <!--SR:!2027-01-01,4,270-->

¿Por qué NO elegir Amazon RDS cuando el enunciado pide un Data Warehouse?::Porque RDS está optimizado para cargas transaccionales (OLTP), mientras que Amazon Redshift está optimizado para Data Warehousing y analítica masiva (OLAP). #aws #redshift #clf-c02 #card <!--SR:!2027-01-01,4,270-->

## 🧪 Autoevaluación rápida (CLF-C02)

1. **¿Qué servicio proporciona a un usuario la capacidad de hacer data warehousing en la nube de AWS?**
   - A) Amazon VPC
   - B) Amazon Redshift
   - C) Amazon EFS
   - D) Amazon RDS

> [!success]- Ver respuesta
> **B.** **Data warehouse** en AWS siempre equivale a **Amazon Redshift**.

> 💡 **Formato recomendado**:
> - Inline: `¿Pregunta?::Respuesta #tags`
> - Reversa: `Término:::Definición #tags`
> - Cloze: `Texto con ==palabra== oculta`
---

---

## 💭 Notas adicionales / Ideas rápidas

El Amazon Redshift es simplemente una manera de almacenamiento de datos masivos para análisis OLAP, distinto de OLTP que son para almacenamiento de datos transaccionales como lo que hace AWS Redshift.
