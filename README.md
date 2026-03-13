# Calculadora de Estética Corporal Masculina

Calculadora en HTML/CSS/JS (sin dependencias externas) que estima composición corporal, calorías objetivo y macros según tu objetivo (volumen, definición o recomposición).

## Uso rápido

1. Abre `calculator.html` directamente en el navegador (doble clic) o con **Live Server** en VS Code / Codespaces.
2. Completa todos los campos:
   - **Datos básicos:** edad, altura (cm), peso (kg).
   - **Antropometría:** cuello, cintura en ombligo, cintura punto más estrecho, cadera, muñeca (cm).
   - **Actividad:** factor de actividad física.
   - **Objetivo:** volumen / definición / recomposición.
   - **Historial:** principiante / intermedio / avanzado.
3. Pulsa **🔬 CALCULAR MI PLAN**.
4. Revisa los resultados en las secciones A) Diagnóstico, B) Nutrición y C) KPIs.

## Qué calcula

- **% Grasa corporal (US Navy)** con altura, cuello y cintura en ombligo.
- **Masa libre de grasa (LBM)** y **Masa muscular esquelética (Janssen et al.)**.
- **FFMI y FFMI normalizado** con escala de valoración.
- **TMB (Katch-McArdle)** y **TDEE** aplicando factor de actividad.
- **Calorías objetivo** con superávit/déficit según objetivo y experiencia.
- **Macros diarios**: proteína (2.2–2.5 g/kg LBM), grasas (~22–25% kcal), resto carbohidratos.
- **KPIs**: ratio cintura/altura, cintura ideal (45–47% de la altura), proyección semanal de peso (~7 700 kcal ≈ 1 kg grasa), tiempo estimado a meta.

## Validaciones y avisos

- Todos los campos son obligatorios; se muestra un cuadro de error si falta alguno.
- La cintura (ombligo) debe ser mayor que el perímetro de cuello para usar la fórmula US Navy.

## Ajustes rápidos (ideas)

- Añadir botones de ejemplo para autocompletar datos de prueba.
- Guardar/recuperar últimos valores con `localStorage`.
- Mostrar unidades en sistema imperial como opción.
- Mejorar accesibilidad: `aria-live` en resultados y etiquetas con `for`.

## Tecnologías

- HTML5 + CSS3 (estilos en el propio archivo)
- JavaScript puro (sin librerías)

## Ejecutar en Codespaces

1. Abre el repo en Codespaces.
2. Instala la extensión **Live Server** (si no está).
3. Abre `calculator.html` y elige **Open with Live Server** para recargar en caliente al guardar.

## Estructura del archivo

- **Estilos** en `<style>` con diseño oscuro y tarjetas.
- **Formulario** con rejillas responsivas.
- **Lógica** en `<script>`: utilidades, fórmulas, render de tarjetas, barras de macros y KPIs.

## Disclaimer

Las fórmulas son estimaciones poblacionales; usa los resultados como guía orientativa y consulta a un profesional de salud/deporte para decisiones personalizadas.