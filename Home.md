# 🧪 Informe Consolidado de Accesibilidad – Evaluación QA

**Objetivo:** Identificar patrones comunes de violaciones de accesibilidad y proponer acciones correctivas priorizadas para garantizar el cumplimiento de buenas prácticas y estándares como **WCAG 2.1**.

---

## 🔍 Resumen de Vulnerabilidades Más Frecuentes

| Violación             | Frecuencia | Impacto   | Categoría               |
|-----------------------|------------|-----------|--------------------------|
| `region`              | Alta (3/3) | Moderado  | Estructura / Landmarks   |
| `landmark-one-main`   | Alta (3/3) | Moderado  | Estructura / Landmarks   |
| `color-contrast`      | Media (2/3)| Crítico   | Visibilidad / Lectura    |
| `label`               | Media (2/3)| Serio     | Formularios              |
| `button-name`         | Media (2/3)| Serio     | Controles Interactivos   |
| `image-alt`           | Media (2/3)| Moderado  | Percepción Visual        |

---

## ✅ Recomendaciones Prioritarias

| Violación             | Recomendación QA                                                                                     | Prioridad |
|-----------------------|-------------------------------------------------------------------------------------------------------|-----------|
| `region`              | Encapsular todo el contenido dentro de landmarks semánticos como `<main>`, `<section>`, `<header>`, etc. | Alta      |
| `landmark-one-main`   | Asegurar que cada página contenga un solo `<main>` para delimitar el contenido principal del documento. | Alta      |
| `color-contrast`      | Verificar que el contraste entre texto y fondo cumpla la proporción mínima de **4.5:1**.             | Alta      |
| `label`               | Asociar todos los campos de formulario con etiquetas `<label for="...">`, incluso los inputs ocultos. | Alta      |
| `button-name`         | Asegurar que todos los botones tengan un nombre accesible (`visible`, `aria-label` o `aria-labelledby`). | Media     |
| `image-alt`           | Agregar el atributo `alt` a todas las imágenes con descripciones significativas.                      | Media     |
| `html-has-lang`       | Incluir siempre el atributo `lang` en la etiqueta `<html>` para facilitar la lectura por lectores de pantalla. | Media     |

---

## 🧩 Conclusiones y Siguientes Pasos

- **Estructura semántica deficiente:** Las violaciones relacionadas con landmarks (`region`, `landmark-one-main`) son las más frecuentes. Esto afecta la navegación por teclado y el entendimiento estructural del contenido por tecnologías asistivas.
  
- **Problemas en formularios:** La falta de etiquetas asociadas y nombres accesibles en botones genera ambigüedad en la interacción para usuarios con discapacidades visuales.

- **Contraste insuficiente:** Se detectaron textos con bajo contraste, lo cual representa una barrera crítica de accesibilidad visual.

---

## 🚀 Plan de Acción Propuesto

1. Refactorizar la estructura HTML para incorporar landmarks semánticos correctamente.
2. Auditar los estilos visuales para garantizar contraste adecuado en todos los elementos de texto.
3. Revisar todos los formularios y botones para asegurar que cuenten con etiquetas y nombres accesibles.
4. Documentar los cambios y aplicar pruebas automatizadas con herramientas como **Axe**, **Lighthouse** o **Pa11y** antes de cada release.

---



