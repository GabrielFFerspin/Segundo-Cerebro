---
created: 2026-12-16
modified: 2026-12-16
area: ""
tipo_nota: captura_rapida
status: "captura"
nivel-comprension: ""
resultado-repaso: ""
proxima-revision: "2026-12-16"
ultima-revision: "2026-12-16"
veces-revisado: 0
intervalo-dias: 2
tiempo-repaso: "5min"
prioridad: "media"
---

# Data Catalog

> [!info] Contexto captura
> **Fecha**: 2026-12-16 16:38
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura y Elaboración

> [!tip] 💡 Idea central (en tus palabras)
> Es la capa de catálogo y gobernanza de Databricks: organiza los datos y permite controlar quién puede descubrirlos y acceder a ellos. 

🧠 ¿Por qué es verdad / cómo funciona?
Organzia los objetos con una jerarquía como metastore -> catálogo -> esquema -> tabla, vista o volumen. 

Ayuda a centralizar permisos y seguir su linaje.


### 📌 Ejemplo concreto / Contraejemplo
<!-- Ancla la teoría a un caso real o compárala con una alternativa -->
COPY INTO catalogo.bronze.usuarios carga archivos en una tabla cuyo destino se identifica mediante catálogo y esquema. Unity Catalog ayuda a definir ese destino y quién puede consultarlo.

### 📥 Fuente / Notas en bruto
<!-- Pega aquí citas, enlaces o apuntes rápidos sin preocuparte por el formato -->

---

## 🔑 Keywords / Conceptos clave

`Databricks`, `gobernanza`, `catálogo`, `permisos`, `linaje`

---

## 🎴 Flashcards

<!-- Crear durante el procesamiento, no en la captura inicial -->
> 💡 **Formato**:
> - Inline: `¿Pregunta?::Respuesta #tags`
> - Reversa: `Término:::Definición #tags`
> - Cloze: `Texto con ==palabra== oculta`


---

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Qué diferencia hay entre un objeto administrado y uno externo en Unity Catalog?
- Ambas pueden estar gobernadas por UC, pero la exterior permanece bajo gestión externa.
- [ ] Respuesta: Se puede utilizar un servicio fuera de Databricks para gestionar la gobernanza de los objetos en Databricks
---

## 🔗 Conexiones (con qué se relaciona y por qué) 

- [[Data Lakehouse]] — Unity Catalog aparece como una capa de catálogo y gobernanza del Lakehouse.
- [[Ingesta con CTAS y COPY INTO]] - el destino de la ingesta puede especificarse con catálogo y esquema.
- [[Lakeflow Connect para ingesta de datos empresariales]] - Las pipelines pueden configurarse para escribir en un catálogo y esquema.

---

## ✅ Checklist procesamiento

- [x] Reescrito con mis palabras + ejemplo concreto
- [x] Conectado con al menos 1 nota existente (`[[]]`)
- [ ] Flashcards creadas (si aplica) y `status` actualizado

---

#pendiente-procesar #captura-rapida

