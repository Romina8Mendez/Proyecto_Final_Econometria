# Análisis y discusión de resultados: proximidad al Cablebús y escala comercial en Iztapalapa

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Alumna:** Méndez González Romina Estephania

Una vez preparada la base de datos y definido nuestro modelo Logit ordinal, Analizamos los resultados obtenidos con la finalidad de comprender cómo se relacionan las características económicas, comerciales y geográficas de los establecimientos con la probabilidad de pertenecer a distintos estratos de personal ocupado. Para ello, comenzamos con un análisis exploratorio de las variables y, posteriormente, examinamos los coeficientes estimados, las probabilidades y los efectos marginales del modelo.

---
## 1. Exploración y composición de la base de datos
### 1.1. Estructura de la base de trabajo
Como resultado del tratamiento de las bases DENUE y STE, obtuvimos un conjunto de 52,990 establecimientos comerciales ubicados en Iztapalapa, en el cual nuestra variable dependiente, per_ocu, conserva su naturaleza ordinal, mientras que la distancia a la estación más cercana se incorpora como una variable continua expresada en kilómetros y las características nominales de los establecimientos se representan mediante indicadores binarios.

Esta estructura nos permite distinguir establecimientos que, a pesar de encontrarse a distancias similares de las estaciones, presentan diferentes actividades económicas, condiciones de infraestructura y entornos comerciales, evitando limitar nuestro análisis exclusivamente a la proximidad al Cablebús.

<img width="1756" height="485" alt="image" src="https://github.com/user-attachments/assets/973f0c0e-369d-489b-8363-7486fec589ca" />


### 1.2. Distribución del personal ocupado 
Uno de los primeros resultados que llama nuestra atención es la elevada concentración de establecimientos en el estrato de 0 a 5 personas, el cual representa aproximadamente el 94.57 % del total de las observaciones, mientras que únicamente el 5.43 % pertenece a estratos superiores.

Esta distribución refleja el predominio de establecimientos de pequeña escala dentro de nuestro universo de estudio. Asimismo, conforme aumenta el estrato de personal ocupado, disminuye considerablemente el número de observaciones disponibles, llegando a contar con únicamente diez establecimientos en la categoría de 251 y más personas, situación que debemos considerar al interpretar la precisión de las estimaciones correspondientes a los estratos superiores.

<img width="322" height="228" alt="image" src="https://github.com/user-attachments/assets/996817f6-09fe-488f-a193-6b310bcb44d1" />



### 1.3. Análisis descriptivo de la distancia 
Al analizar la distancia de los establecimientos respecto a la estación más cercana, observamos que, en promedio, los negocios se encuentran a 2.887 kilómetros, mientras que aquellos pertenecientes al estrato de 0 a 5 personas presentan una distancia promedio de 2.839 kilómetros.

Aunque inicialmente esta diferencia parece pequeña, al calcular por separado la distancia promedio de los establecimientos de seis o más personas obtenemos aproximadamente 3.71 kilómetros, lo cual sugiere que los negocios de mayor escala tienden a localizarse, en promedio, más lejos de las estaciones.

Este primer hallazgo resulta interesante porque cuestiona nuestra expectativa inicial de que una mayor proximidad al transporte masivo necesariamente se encuentre asociada con establecimientos de mayor tamaño. No obstante, se trata de una comparación descriptiva que todavía no considera las demás características económicas y comerciales.

<img width="276" height="229" alt="image" src="https://github.com/user-attachments/assets/9ec515f8-66b8-4a90-84bb-32633420ff3d" />


### 1.4. Muestreo y rebalanceo de la variable dependiente 
Debido al predominio del primer estrato, implementamos un muestreo aleatorio sin reemplazo, seleccionando el 14 % de los establecimientos de 0 a 5 personas y conservando la totalidad de las observaciones pertenecientes a los demás estratos.

<img width="313" height="228" alt="image" src="https://github.com/user-attachments/assets/5eb39ea7-bd59-48d0-9756-7a442683875d" />

De esta manera, reducimos el predominio de la primera categoría durante la estimación y el costo computacional del modelo. Sin embargo, debemos reconocer que esta decisión modifica la distribución original de la variable dependiente, por lo que las probabilidades estimadas corresponden a nuestra submuestra rebalanceada y no necesariamente a la distribución comercial de Iztapalapa en su conjunto.



## 2. Construcción de los regresores
### 2.1. Distribución de los indicadores binarios 
Al examinar las frecuencias de los indicadores binarios, identificamos características que predominan dentro de nuestra submuestra, particularmente los establecimientos fijos, que representan el 95.34 %, así como las actividades económicas correspondientes a los códigos SCIAN 461 y 722, que concentran conjuntamente alrededor del 59.72 % de las observaciones.

Por otra parte, aproximadamente el 73.12 % de los establecimientos no presenta información registrada sobre su entorno comercial, lo cual justifica haber conservado esta categoría durante el tratamiento de las bases, evitando perder una proporción considerable de información.

También observamos categorías con escasa representación, como scian_469, con cinco establecimientos, y entorno_tianguis, con 32, cuyos coeficientes podrían presentar problemas de precisión o estabilidad durante la estimación.

<img width="575" height="546" alt="image" src="https://github.com/user-attachments/assets/8d48e84e-bc20-4213-a7b0-7765e3a54b95" />


### 2.2. Selección de las categorías de referencia 
La selección de las categorías de referencia del modelo fueron las siguientes:

| Grupo de variables | Categoría de referencia |
|---|---|
| Actividad económica | `scian_461` |
| Modalidad del establecimiento | `fijo` |
| Entorno comercial | `entorno_sin_registro` |
| Tipo de vialidad | `vialidad_calle` |
| Estación más cercana | `estacion_constitucion` |

La exclusión de estos indicadores de la matriz de regresores nos permite evitar problemas de multicolinealidad y establecer una base de comparación para interpretar los coeficientes estimados. Cabe destacar que esta decisión no implica eliminar establecimientos de la base, sino únicamente modificar la parametrización del modelo, pasando de 35 a 30 regresores.


## 3. Estimación del modelo Logit ordinal
### 3.1. Significancia estadística e interpretación de los coeficientes 
El modelo fue estimado mediante máxima verosimilitud, utilizando el algoritmo BFGS, el cual alcanzó la convergencia después de 259 iteraciones. En total, estimamos 36 parámetros, correspondientes a 30 coeficientes y seis umbrales que delimitan los siete estratos de personal ocupado.

Los criterios de información AIC y BIC, junto con la log-verosimilitud, nos proporcionan medidas para comparar esta especificación con modelos alternativos estimados sobre las mismas observaciones, aunque por sí solos no garantizan que el modelo se encuentre correctamente especificado.

Entre los resultados más relevantes encontramos:
<img width="514" height="601" alt="image" src="https://github.com/user-attachments/assets/a8858201-008a-461b-be40-fca3359b50c5" />

<img width="1481" height="210" alt="image" src="https://github.com/user-attachments/assets/aa15746d-60c0-47a7-acaf-3eeefd11b324" /> 

En particular, el coeficiente positivo y estadísticamente significativo de la distancia sugiere que, manteniendo constantes los demás regresores, cada kilómetro adicional se encuentra asociado con unas odds aproximadamente 10.1 % mayores de pertenecer a un estrato superior de personal ocupado.

Por otro lado, las diferencias observadas entre plazas comerciales, centrales de abasto y mercados públicos permiten reconocer que no todos los entornos comerciales presentan las mismas condiciones de operación, mientras que el coeficiente negativo de los establecimientos semifijos resulta consistente con sus posibles restricciones de espacio e infraestructura.

Una observación importante es que entorno_tianguis presenta un coeficiente de −10.7301, acompañado de un error estándar considerablemente elevado y un valor p de 0.811. Por consiguiente, a pesar de la magnitud del coeficiente, no contamos con evidencia estadística suficiente para sostener una asociación concluyente para esta categoría.

Asimismo, debemos recordar que la significancia estadística reportada se basa en errores estándar convencionales, sin considerar un posible agrupamiento espacial.



## 4. Estimación de probabilidades
### 4.1. Probabilidades asociadas con un establecimiento hipotético 
Con la finalidad de ejemplificar la aplicación de nuestro modelo, consideramos un establecimiento fijo dedicado a la preparación de alimentos, ubicado en una plaza comercial sobre una avenida, a 290 metros de la estación Xalpa.

Observamos que la mayor probabilidad estimada corresponde al estrato de 6 a 10 personas, seguido del estrato de 0 a 5 personas. Asimismo, al sumar las probabilidades de los estratos superiores al primero obtenemos una probabilidad aproximada del 71.57 % de contar con seis o más personas ocupadas.

<img width="371" height="210" alt="image" src="https://github.com/user-attachments/assets/23528fa9-a5e3-4666-89e2-4b5c3d9f7885" />


## 5. Análisis de los efectos marginales
### 5.1. Efectos marginales en la media 
Debido a la naturaleza del modelo, los coeficientes estimados no representan directamente variaciones en las probabilidades, por lo que calculamos los efectos marginales en la media (MEM), evaluando las variables explicativas en sus respectivas medias muestrales.
<img width="859" height="418" alt="image" src="https://github.com/user-attachments/assets/a60c5dd0-2967-4959-a565-94675c5f14af" /> 


De esta manera, observamos que un incremento marginal de la distancia se encuentra asociado con una disminución de la probabilidad de pertenecer al primer estrato y con un incremento en las probabilidades de los estratos restantes, particularmente en el de 6 a 10 personas.

Sin embargo, evaluar los efectos marginales en las medias implica considerar un perfil hipotético que no necesariamente corresponde a un establecimiento real, especialmente porque la mayoría de nuestros regresores son indicadores binarios. Por esta razón, complementamos el análisis con los efectos marginales promedio.




### 5.2. Efectos marginales promedio sobre el estrato superior
La gráfica permite identificar los 20 regresores cuyas derivadas marginales promedio presentan mayor magnitud absoluta sobre la probabilidad de pertenecer al estrato de 251 y más personas.

Entre las asociaciones positivas destacan los indicadores scian_462, scian_468 y scian_722, lo cual sugiere que la naturaleza de la actividad económica constituye una característica relevante para distinguir establecimientos de mayor escala. Asimismo, los indicadores correspondientes a plazas comerciales, centrales de abasto y vialidades como calzadas presentan derivadas positivas dentro de la especificación estimada.

Por el contrario, los establecimientos semifijos y aquellos ubicados en mercados públicos presentan derivadas negativas.

Una observación particularmente importante es el comportamiento de entorno_tianguis, pues, aunque presenta la mayor magnitud absoluta de la gráfica, su coeficiente no resulta estadísticamente significativo y cuenta con escasas observaciones. Por lo tanto, una mayor magnitud no necesariamente implica mayor relevancia estadística.

Además, dado que estos regresores son binarios, las derivadas representadas deben considerarse aproximaciones y no cambios discretos efectivos entre categorías. También debemos interpretar con cautela los resultados del último estrato, puesto que únicamente contamos con diez establecimientos pertenecientes a dicha categoría.
<img width="667" height="425" alt="image" src="https://github.com/user-attachments/assets/6b6ea03e-f0e3-4425-912f-0a4ebbcfb402" /> 



### 5.3. Mapa de calor de los efectos marginales promedio 
El mapa de calor nos permite analizar conjuntamente la dirección y magnitud de los efectos marginales promedio de aquellos regresores cuyos coeficientes resultaron estadísticamente significativos al 5 %, distinguiendo mediante colores las asociaciones positivas y negativas para cada estrato de personal ocupado.

A partir de esta visualización, destacamos cuatro hallazgos:
- Distancia: presenta una asociación negativa con la probabilidad de pertenecer al primer estrato y positiva con los estratos restantes.
- Actividad económica: existen diferencias importantes entre los subsectores SCIAN, lo cual refleja la heterogeneidad de sus requerimientos de personal.
- Entorno e infraestructura: las plazas comerciales, centrales de abasto y determinados tipos de vialidad presentan un patrón de asociación hacia estratos superiores, mientras que los mercados públicos y establecimientos semifijos muestran el comportamiento contrario.
- Estación más cercana: los indicadores de las demás estaciones presentan una mayor propensión hacia el primer estrato respecto a Constitución de 1917, manteniendo constantes los demás regresores.
En particular, al sumar los efectos marginales promedio de la distancia correspondientes a los seis estratos superiores, obtenemos:
$$AME_{Y>5}\approx0.013969$$

Expresado en puntos porcentuales:
$$0.013969\times100
=\boxed{1.397\text{ pp/km}}$$

Lo cual indica que, dentro de nuestra submuestra, un incremento marginal de la distancia se encuentra asociado con una pendiente promedio positiva de aproximadamente 1.397 puntos porcentuales por kilómetro en la probabilidad de pertenecer a un estrato de seis o más personas.

<img width="1163" height="1289" alt="image" src="https://github.com/user-attachments/assets/a51cb6ab-d827-438f-a32c-d9fb5448780b" /> 



## 6. Discusión general de los resultados
El principal hallazgo de nuestra investigación radica en que la proximidad al Cablebús, por sí sola, no necesariamente distingue a los establecimientos de mayor escala comercial. De hecho, la asociación positiva de la distancia con los estratos superiores podría ser compatible con una estructura comercial en la que los pequeños negocios se concentran alrededor de las estaciones para atender necesidades de consumo inmediato, mientras que establecimientos de mayor tamaño requieren condiciones adicionales de infraestructura, espacio y acceso logístico.

En este sentido, los resultados permiten reconocer que la actividad económica, el entorno comercial y la modalidad de operación aportan información relevante para comprender la distribución del personal ocupado, más allá de considerar exclusivamente la ubicación geográfica.

Finalmente, dado el carácter transversal de nuestras bases, el rebalanceo de la muestra y la ausencia de una estrategia de identificación causal, nuestros resultados constituyen evidencia de asociaciones estadísticas condicionadas a las características observadas, y no permiten afirmar que la cercanía o el alejamiento del Cablebús genere un aumento o una disminución del personal ocupado.


