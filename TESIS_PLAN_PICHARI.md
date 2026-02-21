# Plan de trabajo técnico, metodológico y operativo de tesis

**Título:** *Propuesta de un plan de gestión de mantenimiento vial basado en la modelación del deterioro (PCI) y el Análisis de Costo de Ciclo de Vida (LCCA) en la avenida La Libertad, distrito de Pichari, 2026.*

## Supuestos de planificación
- Inicio operativo: **semana del 24 de febrero de 2026**.
- Entrega de redacción completa: **última semana de marzo de 2026**.
- Cierre con correcciones y aprobación: **mediados de abril de 2026**.
- Alcance técnico: pavimento flexible urbano.

---

## Fase 1: Base teórica y diseño metodológico (Semanas 1 y 2)

### Objetivos específicos de la fase
1. Definir el marco teórico mínimo y aplicable de PCI, deterioro y LCCA.
2. Diseñar el protocolo de levantamiento de campo y la base de datos.
3. Aprobar con asesor la matriz de consistencia y el plan estadístico preliminar.

### Tareas concretas y medibles
- Elaborar una matriz de lectura (mínimo 20 fuentes: ASTM, FHWA, TRB, tesis previas, papers).
- Estudiar ASTM D6433 (o versión vigente) y sintetizar:
  - unidades de muestra,
  - tipos de daño,
  - severidad,
  - cálculo CDV y PCI.
- Definir variables de investigación:
  - dependiente: PCI por unidad de muestra/tramo,
  - independientes: edad, tránsito estimado, condición superficial, drenaje, intervenciones previas.
- Diseñar fichas de campo y formato de control de calidad (doble inspección del 10% de unidades).
- Delimitar tramos homogéneos de la Av. La Libertad (segmentación técnica).
- Elaborar matriz de consistencia (problema-objetivos-hipótesis-método-indicadores).

### Entregables de la fase
- E1.1 Estado del arte resumido (8-12 páginas).
- E1.2 Marco metodológico preliminar (muestreo, instrumentos, procedimiento).
- E1.3 Formatos de levantamiento PCI y diccionario de datos.
- E1.4 Cronograma validado por asesor.

### Cronograma semanal (fase 1)
- **Semana 1:** revisión normativa/técnica + matriz de consistencia + estructura de base de datos.
- **Semana 2:** piloto metodológico (1–2 cuadras) + ajuste de fichas + aprobación metodológica.

---

## Fase 2: Trabajo de campo y procesamiento de datos (Semanas 3 y 4)

### Objetivos específicos de la fase
1. Levantar información PCI con trazabilidad y control de calidad.
2. Consolidar y depurar la base de datos final para modelación.
3. Obtener indicadores descriptivos iniciales de condición vial.

### Tareas concretas y medibles
- Reconocimiento de campo y georreferenciación de tramos.
- Levantamiento de daños por unidad de muestra (100% del tramo definido o muestra estadística justificada).
- Registro fotográfico sistemático (mínimo 3 fotos por unidad: inicio, centro, fin).
- Cálculo de PCI por unidad y por tramo en Excel/Python.
- Control de calidad:
  - re-inspección del 10% aleatorio,
  - comparación interevaluador (error absoluto objetivo <= 10 puntos PCI).
- Depuración de datos:
  - estandarización de codificación,
  - tratamiento de datos faltantes,
  - bitácora de decisiones de limpieza.

### Entregables de la fase
- E2.1 Base de datos maestra depurada (Excel + CSV).
- E2.2 Plano o esquema de tramos y unidades de muestra.
- E2.3 Reporte descriptivo (tablas de frecuencias de daños, histogramas PCI, mapas temáticos simples).

### Cronograma semanal (fase 2)
- **Semana 3:** levantamiento de campo completo + evidencias fotográficas.
- **Semana 4:** procesamiento, control de calidad, estadística descriptiva y cierre de base.

---

## Fase 3: Modelación del deterioro y análisis económico (Semanas 5 y 6)

### Objetivos específicos de la fase
1. Construir un modelo de deterioro PCI-tiempo técnicamente defendible.
2. Evaluar estrategias de mantenimiento mediante LCCA.
3. Priorizar intervenciones con base técnico-económica.

### Metodología estadística sugerida para modelar el deterioro
**Enfoque recomendado (realista para nivel básico):**
1. **Modelo principal:** regresión no lineal de PCI en función de edad/tiempo y covariables observables.
   - Alternativas funcionales a comparar:
     - lineal: \(PCI = \beta_0 + \beta_1 t\),
     - exponencial: \(PCI = \beta_0 e^{-\beta_1 t}\),
     - polinómica grado 2: \(PCI = \beta_0 + \beta_1 t + \beta_2 t^2\).
2. **Criterio de selección de modelo:** R² ajustado, RMSE, AIC y coherencia ingenieril.
3. **Validación simple:** partición 80/20 o validación cruzada k-fold (k=5 si tamaño de muestra lo permite).
4. **Análisis de sensibilidad:** ±10% en tasa de deterioro para escenarios optimista/base/pesimista.

**Si no hay series históricas robustas:**
- usar PCI actual + edad de capa + evidencia de intervenciones para calibración inicial,
- complementar con curvas de referencia de literatura para discusión comparativa.

### Enfoque técnico para LCCA en pavimentos flexibles
1. Definir alternativas de intervención (ejemplo):
   - A0: mantenimiento reactivo mínimo,
   - A1: mantenimiento rutinario + sellado periódico,
   - A2: tratamiento superficial + recapeo programado,
   - A3: rehabilitación estructural en año gatillo.
2. Horizonte de análisis: 10–20 años (recomendado 15 años para urbano).
3. Tasa de descuento real: justificar con lineamientos nacionales o escenarios (baja/media/alta).
4. Componentes de costo:
   - costos de agencia (obra, supervisión, señalización, conservación),
   - costos de usuario (si hay data, al menos aproximación por tiempo de demora/operación vehicular).
5. Indicadores de decisión:
   - Valor Presente Neto de costos (VPNc),
   - Costo Anual Equivalente (CAE),
   - análisis incremental entre alternativas.
6. Regla de decisión:
   - seleccionar alternativa con menor costo de ciclo de vida y nivel de servicio aceptable (PCI objetivo).

### Tareas concretas y medibles
- Ajustar 3 modelos de deterioro y documentar parámetros.
- Generar curva de desempeño por alternativa de mantenimiento.
- Cuantificar costos unitarios locales (municipio/S10/local market).
- Correr LCCA base + sensibilidad (tasa descuento, costos, deterioro).
- Elaborar matriz de priorización (tramo, intervención, año óptimo, costo).

### Entregables de la fase
- E3.1 Informe de modelación (ecuaciones, supuestos, validación).
- E3.2 Hoja de cálculo LCCA (escenarios trazables).
- E3.3 Propuesta técnica preliminar del plan de gestión de mantenimiento vial.

### Cronograma semanal (fase 3)
- **Semana 5:** modelación de deterioro + validación estadística.
- **Semana 6:** LCCA + análisis de sensibilidad + propuesta de estrategias.

---

## Fase 4: Redacción técnica y validación (Semanas 7 y 8)

### Objetivos específicos de la fase
1. Redactar versión completa de tesis con rigor técnico y formato APA 7.
2. Validar consistencia entre resultados, discusión, conclusiones y recomendaciones.
3. Cerrar la versión para envío en la última semana de marzo.

### Tareas concretas y medibles
- Redactar capítulos IV y V con tablas/figuras finales.
- Integrar anexos (fichas PCI, fotos, base resumida, hojas de cálculo).
- Revisión de coherencia:
  - cada objetivo específico debe tener resultado y conclusión asociada,
  - todas las tablas/figuras deben ser referenciadas en texto,
  - verificación APA 7 en citas y referencias.
- Validación con asesor (mínimo 2 reuniones de retroalimentación documentadas).

### Entregables de la fase
- E4.1 Borrador completo 100% (última semana de marzo).
- E4.2 Presentación preliminar de resultados (10–15 diapositivas técnicas).

### Cronograma semanal (fase 4)
- **Semana 7:** redacción integral + ensamblaje de resultados.
- **Semana 8:** ajustes por asesor + control de calidad final de documento.

---

## Fase 5: Corrección y cierre (Semanas 9 y 10, hasta mediados de abril)

### Objetivos específicos de la fase
1. Incorporar observaciones formales y de fondo.
2. Optimizar sustentación técnica y narrativa de defensa.
3. Entregar versión final aprobada.

### Tareas concretas y medibles
- Levantar matriz de observaciones (comentario, acción, estado, evidencia).
- Ejecutar correcciones de estilo, método, resultados y formato.
- Preparar sustentación:
  - guion de 12–15 minutos,
  - 20–25 diapositivas,
  - banco de 30 preguntas probables (metodología, estadística, costos, decisiones).
- Simulacro de defensa (mínimo 2 rondas).

### Entregables de la fase
- E5.1 Tesis final corregida y aprobada.
- E5.2 Diapositivas y guion de sustentación.
- E5.3 Carpeta de respaldo técnico (datos, modelos, anexos).

### Cronograma semanal (fase 5)
- **Semana 9:** primera ronda de correcciones + versión casi final.
- **Semana 10:** cierre de observaciones + preparación intensiva de sustentación.

---

## Cronograma consolidado (resumen ejecutivo)
- Sem 1–2: marco teórico + diseño metodológico.
- Sem 3–4: campo + depuración y descriptivos.
- Sem 5–6: modelación PCI + LCCA + priorización.
- Sem 7–8: redacción completa y validación (fin marzo).
- Sem 9–10: correcciones finales y cierre (mediados abril).

---

## Conocimientos técnicos que debes dominar (ruta mínima)

### Núcleo obligatorio (prioridad alta)
1. **ASTM D6433 / PCI:** identificación de fallas, severidad, cálculo DV-CDV-PCI.
2. **Muestreo en pavimentos urbanos:** unidades de muestra, representatividad, sesgos de inspección.
3. **Estadística aplicada básica:** regresión, bondad de ajuste (R², RMSE), validación y sensibilidad.
4. **LCCA para pavimentos flexibles:** descuento, VPN, CAE, comparación incremental.
5. **Gestión de mantenimiento vial:** estrategias rutinaria/periódica/rehabilitación y niveles de servicio.

### Complementario (prioridad media)
6. Costos unitarios y presupuestos de conservación.
7. Redacción científica técnica en APA 7.
8. Visualización de datos para toma de decisiones (gráficos de deterioro, matrices de priorización).

---

## Software recomendado y uso puntual
- **Excel (obligatorio):** base de datos, cálculo PCI, flujo de caja LCCA, tablas dinámicas.
- **Python (recomendado):**
  - `pandas`: limpieza y análisis de datos,
  - `numpy`: cálculo numérico,
  - `statsmodels`/`scikit-learn`: regresión y validación,
  - `matplotlib`/`seaborn`: gráficos técnicos.
- **QGIS (opcional útil):** georreferenciación y mapas de condición de tramos.
- **Mendeley/Zotero:** gestión de referencias APA 7.
- **Word + plantilla institucional:** formato final de tesis.

---

## Índice completo sugerido de tesis (ingeniería civil)

### Preliminares
- Carátula
- Dedicatoria (opcional)
- Agradecimientos (opcional)
- Índice general
- Índice de tablas
- Índice de figuras
- Resumen y palabras clave
- Abstract y keywords

### Capítulo I: Planteamiento del problema
1.1 Realidad problemática  
1.2 Formulación del problema (general y específicos)  
1.3 Objetivos (general y específicos)  
1.4 Hipótesis (si aplica según enfoque institucional)  
1.5 Justificación (técnica, económica, social, metodológica)  
1.6 Delimitación y alcance

### Capítulo II: Marco teórico
2.1 Antecedentes internacionales, nacionales y locales  
2.2 Bases teóricas
- 2.2.1 Pavimentos flexibles urbanos y mecanismos de deterioro
- 2.2.2 Metodología PCI (ASTM)
- 2.2.3 Modelación del deterioro de pavimentos
- 2.2.4 Gestión de mantenimiento vial
- 2.2.5 Análisis de costo de ciclo de vida (LCCA)
2.3 Marco conceptual  
2.4 Marco normativo aplicable

### Capítulo III: Metodología
3.1 Tipo, enfoque y diseño de investigación  
3.2 Área de estudio: Av. La Libertad, Pichari  
3.3 Población, muestra y unidad de análisis  
3.4 Variables, operacionalización e indicadores  
3.5 Técnicas e instrumentos de recolección  
3.6 Procedimiento de levantamiento PCI  
3.7 Plan de procesamiento y análisis estadístico  
3.8 Metodología de LCCA  
3.9 Consideraciones éticas y limitaciones

### Capítulo IV: Resultados
4.1 Diagnóstico de condición vial (PCI)  
4.2 Análisis descriptivo de fallas y severidad  
4.3 Modelación del deterioro (curvas, parámetros, validación)  
4.4 Escenarios de mantenimiento propuestos  
4.5 Resultados de LCCA por alternativa  
4.6 Priorización y programación de intervenciones

### Capítulo V: Discusión
5.1 Contraste con antecedentes y literatura  
5.2 Implicancias técnicas para gestión municipal  
5.3 Limitaciones del estudio y robustez de resultados

### Capítulo VI: Conclusiones y recomendaciones
6.1 Conclusiones por objetivo específico  
6.2 Recomendaciones técnicas y de implementación

### Referencias
- En formato APA 7

### Anexos
- Fichas de inspección PCI
- Evidencia fotográfica
- Base de datos resumida
- Cálculos de modelación y LCCA
- Matriz de consistencia
- Cronograma Gantt

---

## Riesgos técnicos y plan de mitigación
1. **Datos de campo incompletos o inconsistentes**  
   - Mitigación: piloto previo, capacitación, doble inspección 10%, bitácora de control.
2. **Ausencia de historial confiable de intervenciones**  
   - Mitigación: triangulación con entrevistas técnicas y registros municipales; usar escenarios con sensibilidad.
3. **Modelo estadístico con bajo ajuste**  
   - Mitigación: comparar varias funciones, depurar outliers justificados, priorizar coherencia ingenieril.
4. **Costos unitarios no actualizados**  
   - Mitigación: usar 2–3 fuentes y análisis de sensibilidad de costos.
5. **Retraso por observaciones de asesor**  
   - Mitigación: entregas semanales cortas y actas de retroalimentación.
6. **Sobrecarga de redacción al final**  
   - Mitigación: redactar capítulos en paralelo al análisis desde semana 4.

---

## Checklist final antes de sustentación

### Técnico-metodológico
- [ ] Objetivo general responde directamente al problema general.
- [ ] Cada objetivo específico tiene resultados, discusión y conclusión vinculada.
- [ ] Procedimiento PCI reproducible (paso a paso + formatos).
- [ ] Modelo de deterioro validado y con supuestos explícitos.
- [ ] LCCA con horizonte, tasa y costos plenamente justificados.
- [ ] Análisis de sensibilidad incluido (mínimo 3 escenarios).

### Documental
- [ ] Formato APA 7 en citas, tablas, figuras y referencias.
- [ ] Coherencia entre texto, tablas, figuras y anexos.
- [ ] Numeración y títulos revisados (capítulos, tablas, figuras, anexos).
- [ ] Ortografía y estilo técnico revisados.

### Sustentación
- [ ] Diapositivas centradas en problema–método–resultado–decisión.
- [ ] Mensaje de aporte práctico para gestión municipal claramente definido.
- [ ] Respuestas preparadas para preguntas críticas (muestra, modelo, tasa descuento, incertidumbre).
- [ ] Simulacro completo con control de tiempo (12–15 min).

---

## Meta de control semanal (indicador de avance)
- Avance esperado acumulado:
  - Semana 2: 20%
  - Semana 4: 45%
  - Semana 6: 70%
  - Semana 8: 90% (redacción completa)
  - Semana 10: 100% (versión final aprobada)
