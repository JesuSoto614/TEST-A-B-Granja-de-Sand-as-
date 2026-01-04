# 📊 TEST A/B (Granja de Sandías) 

## 📌 Resumen
Complete y corregi las especificaciones tecnicas de un Test A/B, de una tienda en linea de sandias, limpiando, analizando y probando estadisticamente las hipotesis establesidas, delimitando el 98% de su mercado base, utilizando pandas, matplot.lib, numpy, scipy, seaborn, math y statsmodels.

## 🎯 Objeto de Estudio
Como principal objetivo es comprobar las especificaciones tecnicas y completar un Test A/B sobre una modificacion de un tienda en linea de sandias.
Las especificaciones tecnicas anteriores son : 
- Nombre de la prueba: `recommender_system_test`
- Grupos: А (control), B (nuevo embudo de pago)
- Launch date: 2020-12-07
- Fecha en la que dejaron de aceptar nuevos usuarios: 2020-12-21
- Fecha de finalización: 2021-01-01
- Audiencia: 15% de los nuevos usuarios de la región de la UE
- Propósito de la prueba: probar cambios relacionados con la introducción de un sistema de recomendaciones mejorado
- Resultado esperado: dentro de los 14 días posteriores a la inscripción, los usuarios mostrarán una mejor conversión en vistas de la página del producto (el evento `product_page`), instancias de agregar artículos al carrito de compras (`product_card`) y compras (`purchase`). En cada etapa del embudo `product_page → product_card → purchase`, habrá al menos un 10% de aumento.
- Número previsto de participantes de la prueba: 6 000.

## 📂 Dataset
Datos simulados / Los datasets utilizados en este análisis provienen de un proyecto educativo de Practicum.
Los archivos están incluidos en la carpeta `data/` para facilitar la reproducibilidad del análisis.

**Datasets originales:**
- Enlace de referencia: [Notion - Test A/B](https://concrete-web-bad.notion.site/Test-A-B-8bac6e416c4a4c0bbf415d84452ff652)

## 🧠 Metodologia
1. Se importaran los datos.
2. Limpieza de datos:
    - Se imprimira una muestra de los datos y su informacion
    - Se cambiara formato y cualquier error 
3. Analisis de datos 
    - Se separaran los partisipantes por grupo
    - Se filtraran los primeros 14 dias
    - Se analisara las proporciones de participantes por evento
    - Se crearan embudos 
    - Analizaremos los embudos
    - Realizaremos ajustes a los embudos 
4. Prueba de hipotesis:
    - Comprobaremos la igualdad en las muestras
        - Si es nesesario crearemos muestras emparejadas 
    - Estipularemos las hipotesis H0 y H1 de acuerdo a las espesificaciones tecnticas
    - Comprobaremos las diferiencias entre los grupos para comprobar H 
5. Expondremos los resultados en una conclusion.

En cada una de las etapas se ilustratran graficos comparativos

## 📈 Resultados
-  La conversión global del grupo A es:34.17%
-  La conversión global del grupo B es:32.53%
-  La diferencia de conversiones es:1.64%
-  La diferencia significativa entre conversiones es: 0.84
-  Z-score0.00%

## ✅ Conclusiones
Despues de haber preparado los datos, pudimos analizar que la etapa de agregar el producto al carrito, resultaba irrelavante para el embudo ya que aquellas personas que agregaron productos al carrito, en su mayoria, no compraron los productos.\
Durante el proceso del test A/B nos percatamos que las muestras A y B contaban con una discrepancia estadisticamente importante por lo que decidimos investigar la fuente del problema, donde encontramos que el mercado principal esta conformado por clientes de la Union Europea con un 98% de participacion y no con 15% como se mencionaba inicialmente. Es por esto que se decidio trabajar solo con muestras aleatorias balanceadas de usuarios de la EU concluyendo que **no existe una una mejora en la taza de conversion del grupo B respecto al  A siendo imposible negar H0 o Hipotesis nula**, sino al contrario ya que el grupo A muestra una taza de conversion ligera y estadisticamente insignificantemente mayor a la de la muestra B.

## 🛠️ Herramientas Utilizadas
- Python 3.10
- Pandas
- SciPy
- Matplotlib
- Seaborn
- Math 
- Numpy
- Statsmodels

## ▶️ Cómo Ejecutar el Proyecto**
1. Clonar el repositorio.
2. Crear el entorno virtual
    - Instalar el archivo requirements.txt
    - Activar el entorno virtual
3. Ejecutar el Notebook.