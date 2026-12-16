---
created: <% tp.date.now("YYYY-MM-DD") %>
modified: <% tp.date.now("YYYY-MM-DD") %>
area: ""
tipo_nota: captura_rapida
status: "captura"
nivel-comprension: ""
resultado-repaso: ""
proxima-revision: "<% tp.date.now('YYYY-MM-DD', 2) %>"
ultima-revision: "<% tp.date.now('YYYY-MM-DD') %>"
veces-revisado: 0
intervalo-dias: 2
tiempo-repaso: "5min"
prioridad: "media"
---

# <% await tp.system.prompt("📌 Título del concepto:") %>

> [!info] Contexto captura
> **Fecha**: <% tp.date.now("YYYY-MM-DD HH:mm") %>
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura y Elaboración

> [!tip] 💡 Idea central (en tus palabras)
> *Resume el concepto en 1-2 frases sin copiar texto literal*


### 🧠 ¿Por qué es verdad / cómo funciona?
<!-- Interrogación elaborativa: explica el mecanismo o la razón detrás de la idea -->


### 📌 Ejemplo concreto / Contraejemplo
<!-- Ancla la teoría a un caso real o compárala con una alternativa -->


### 📥 Fuente / Notas en bruto
<!-- Pega aquí citas, enlaces o apuntes rápidos sin preocuparte por el formato -->


---

## 🔑 Keywords / Conceptos clave

`keyword1`, `keyword2`, `keyword3`

---

## 🎴 Flashcards

<!-- Crear durante el procesamiento, no en la captura inicial -->
> 💡 **Formato**:
> - Inline: `¿Pregunta?::Respuesta #tags`
> - Reversa: `Término:::Definición #tags`
> - Cloze: `Texto con ==palabra== oculta`


---

## ❓ Preguntas / Dudas pendientes

- [ ] 

---

## 🔗 Conexiones (con qué se relaciona y por qué)

- [[ ]] — Se relaciona porque...

---

## ✅ Checklist procesamiento

- [ ] Reescrito con mis palabras + ejemplo concreto
- [ ] Conectado con al menos 1 nota existente (`[[]]`)
- [ ] Flashcards creadas (si aplica) y `status` actualizado

---

#pendiente-procesar #captura-rapida
