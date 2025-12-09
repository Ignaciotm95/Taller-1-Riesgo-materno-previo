# Taller-1-Riesgo-materno-previo
Este proyecto implementa un flujo de Machine Learning para predecir riesgo de muerte materna usando un dataset sintético. Incluye:
Generación de datos
Modelo base (inferencial)
Modelo predictivo (validación cruzada)
Métricas de rendimiento
Reflexión clínica y ejecutiva
1. Preparación del Dataset
El dataset contiene:
Edad
Atención Prenatal (días de retraso en la primera consulta)
Presión Arterial (mmHg sistólica)
Riesgo Previo (1 = antecedente de alto riesgo)
Muerte Materna (1 = ocurrió, 0 = no ocurrió)
Se simularon 1500 registros mediante un modelo logístico para generar el outcome como evento clínico raro.

2. Enfoque A — Inferencia
Se ajustó un modelo de regresión logística sobre el Training Set.
✔ Coeficiente de Riesgo_Previo
El coeficiente obtenido fue:
β = 1.4399
Odds Ratio
OR = exp(β) = 4.22
Interpretación clínica
Las mujeres con antecedente de alto riesgo tienen 4.22 veces mayor odds de muerte materna, ajustado por edad, presión arterial y retraso en control prenatal.
Esto confirma que Riesgo_Previo es un factor fuertemente asociado.

3. Enfoque B — Predicción y Robustez
Se usó Validación Cruzada con 5 folds (K=5) en el Training Set.
✔ AUC promedio CV
AUC_CV ≈ 0.79
✔ Métricas en el Test Set
AUC Test: 0.79
Sensibilidad (Recall): 0.00
VPP (Precision): 0.00
Interpretación
El modelo logra buena discriminación global (AUC 0.79).
Sin embargo, no predice ningún caso positivo debido a la baja prevalencia del evento, lo que resulta en:
Sensibilidad = 0
VPP = 0
Esto es típico de modelos en eventos extremadamente raros.

4. Reflexión Epidemiológica
a. Inferencia
OR = 4.22 para Riesgo_Previo.
Significa que las mujeres con antecedente de alto riesgo presentan más de cuatro veces mayor odds de muerte materna que las mujeres sin antecedentes.
b. Robustez (CV vs Test)
El AUC promedio de CV fue similar al AUC en Test:
AUC_CV ≈ AUC_Test ≈ 0.79
Interpretación:
El modelo es estable y no presenta signos de sobreajuste.
No se observa un Bias–Variance Tradeoff desfavorable.
c. Prioridad Clínica: Minimizar Falsos Negativos
El hospital prioriza no dejar sin vigilancia a ninguna paciente de alto riesgo, lo que implica:
Métrica clave: Sensibilidad
Resultado:
Sensibilidad = 0.00
Interpretación:
El modelo no identifica ningún caso positivo → NO es adecuado como herramienta de tamizaje clínico, aunque tenga buen AUC.

4. Conclusión Ejecutiva (para Gerencia del Hospital)
El modelo predictivo ofrece una clasificación global razonable (AUC 0.79), pero su capacidad para identificar pacientes de alto riesgo es limitada debido a la baja prevalencia del evento. Su principal fortaleza es la estabilidad y simplicidad; su debilidad es la falta de sensibilidad. Se recomienda utilizar este modelo como apoyo, pero no como herramienta única para vigilancia de riesgo materno.
