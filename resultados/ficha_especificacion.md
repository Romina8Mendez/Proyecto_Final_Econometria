
# Ficha de especificación econométrica

**Proyecto:** Proximidad al Cablebús y tamaño de los establecimientos comerciales en Iztapalapa

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Alumna:** Méndez González Romina Estephania


---

## 1. Pregunta empírica

> ¿En qué medida la proximidad a las estaciones de la Línea 2 del Cablebús se relaciona con la probabilidad de que los establecimientos comerciales pertenezcan a estratos superiores de personal ocupado en Iztapalapa, considerando su actividad económica, infraestructura y entorno comercial?
 


## 2. Datos

| Aspecto | Especificación |
|---|---|
| Fuentes | [DENUE del INEGI](https://www.inegi.org.mx/app/mapa/denue/default.aspx) y [cartografía del STE de SEMOVI](https://www.datos.cdmx.gob.mx/dataset/geolocalizacion-de-lineas-y-estaciones-paradas-del-servicio-de-transportes-electricos). |
| Archivos | `denue_inegi_09_.csv` (CSV, latin1) y `STE_Cablebus_estaciones.shp` (Shapefile con sus componentes). |
| Unidad de observación | Establecimiento económico registrado, no trabajador ni empresa consolidada. |
| Cobertura geográfica | Alcaldía Iztapalapa (entidad 09, municipio 007); siete estaciones de la Línea 2 del Cablebús. |
| Cobertura económica | Comercio al por menor (SCIAN 46) y preparación de alimentos y bebidas (SCIAN 722). |
| Periodo | Único corte transversal; la edición y fecha exactas de las descargas originales quedan por validar. |
| N esperado | 9895 |


### 2.1. Variable dependiente

Nuestra variable dependiente es la variable `per_ocu` es **categórica ordinal**, no continua; de hecho, el DENUE registra intervalos de personal ocupado, no el número puntual de empleados. De manera que las categorias son las siguientes:

| Orden | Estrato de personal ocupado |
|---:|---|
| 1 | 0 a 5 personas |
| 2 | 6 a 10 personas | 
| 3 | 11 a 30 personas | 
| 4 | 31 a 50 personas | 
| 5 | 51 a 100 personas | 
| 6 | 101 a 250 personas |
| 7 | 251 y más personas | 


### 2.2. Variables explicativas

| Variable / grupo | Origen y significado | Unidades | Justificación |
|---|---|---|---|
| `dist_estacion_km` | Coordenadas DENUE y STE; distancia mínima a una de las siete estaciones. | Kilómetros, continua. | Regresor central: aproxima la cercanía espacial al transporte masivo. |
| `scian_*` | Primeros tres dígitos de `CODIGO_ACT`: 461–469 y 722. | Binarias 0/1. | Las actividades económicas requieren escalas de personal distintas; controlamos esa heterogeneidad. |
| `fijo`, `semifijo` | `TIPOUNIECO`, modalidad de unidad económica. | Binarias 0/1. | La infraestructura y el espacio de operación se relacionan con la escala del negocio. |
| `entorno_*` | `TIPOCENCOM`, tipo de conjunto comercial. | Binarias 0/1. | Distingue la organización del espacio comercial y la posible concentración de demanda. |
| `vialidad_*` | `TIPO_VIAL`, tipo de vialidad. | Binarias 0/1. | Aproxima diferencias de acceso, visibilidad y condiciones logísticas. |
| `estacion_*` | Estación más cercana, determinada con las coordenadas. | Binarias 0/1. | Controla diferencias entre áreas de influencia de las estaciones de la misma línea. |





## 3. Modelo

### 3.1. Especificación y estimador

Planteamos un modelo Logit ordinal e introducimos una variable latente $Y_{i}^{*}$ que resume la propensión de un establecimiento a pertenecer a un estrato de personal más alto:


$$
\begin{aligned}
Y^* &= X_i'\beta+\varepsilon_i\\
&=\beta_d d_i+A_i'\beta_A+U_i'\beta_U
+C_i'\beta_C+V_i'\beta_V+E_i'\beta_E+\varepsilon_i
\end{aligned}
$$

Donde:

- $d_i$: distancia a la estación más cercana, en kilómetros.
- $A_i$: indicadores de actividad económica (SCIAN).
- $U_i$: modalidad de la unidad económica.
- $C_i$: indicadores del entorno comercial.
- $V_i$: indicadores del tipo de vialidad.
- $E_i$: indicadores de la estación más cercana.
- El término de error sigue una distribución logística estándar.

Además, es importante mencionar las siguientes características:

- **Estimador:** Modelo de respuesta ordenada (Logit Ordinal)

- **Linealidad:** Nuestro modelo es lineal en los parámetros; sin embargo, es no lineal en las probabilidades de pertenecer a cada estrato de personal ocupado, debido a la incorporación de la función de distribución logística

- **Errores estándar:** en la implementación actual son los convencionales del modelo de máxima verosimilitud. No se agrupan por estación ni por AGEB. 


## 4. Qué se debe reportar


| Resultado o diagnóstico | Evidencia que debemos reportar |
|---|---|
| **Distribución de la variable de respuesta** | Frecuencias absolutas y relativas de los estratos de personal ocupado antes y después del muestreo, con la finalidad de identificar cómo cambia la composición de la muestra. |
| **Muestreo** | Realizar un muestreo del 14 % de las observaciones del estrato de 0 a 5 personas, conservando la totalidad de los estratos restantes, con la finalidad de reducir el predominio del primer estrato. |
| **Selección de categorías de referencia** | Exclusión de los indicadores `scian_461`, `fijo`, `entorno_sin_registro`, `vialidad_calle` y `estacion_constitucion` de la matriz de regresores, con la finalidad de evitar problemas de multicolinealidad y establecer categorías de referencia para la interpretación de los coeficientes. |
| **Estimación del modelo** | Coeficientes estimados, errores estándar, estadísticos z, valores p, intervalos de confianza al 95 % y umbrales que delimitan las categorías de respuesta. |
| **Ajuste del modelo** | Número de observaciones, regresores y parámetros estimados, así como la convergencia del algoritmo, la log-verosimilitud y los criterios de información AIC y BIC. |
| **Significancia estadística** | Identificación de los regresores estadísticamente significativos al nivel de significancia establecido, considerando el signo y la magnitud de sus coeficientes. |
| **Razones de odds (OR)** | Magnitud y dirección de la asociación entre los regresores y las odds de pertenecer a estratos superiores de personal ocupado, acompañadas de sus intervalos de confianza. |
| **Efectos marginales (AME y MEM)** | Variaciones marginales en las probabilidades de pertenecer a cada estrato, distinguiendo entre los efectos evaluados en las medias y el promedio de los efectos individuales. |
| **Probabilidades estimadas** | Distribución de las probabilidades de pertenecer a cada estrato para un establecimiento con características específicas, verificando que su suma sea igual a uno. |


## 5. Qué NO hay que hacer

- No convertir los rangos de personal ocupado a un conteo exacto de empleados, ni usar MCO como si la respuesta fuera una variable continua.
- No recortar establecimientos por un radio arbitrario ni transformar la distancia en categorías, puesto que el regresor central es continuo.
- No eliminar los «sin registro» de entorno ni mezclarlos con otros entornos registrados.
- No introducir todos los indicadores de un grupo en la matriz de estimación, añadir un intercepto separado o eliminar las categorías de referencia del CSV.
- No presentar las probabilidades de la submuestra como probabilidades poblacionales.
- No interpretar un coeficiente logit como puntos porcentuales, ni una derivada de un indicador binario como su cambio discreto efectivo.
- No confundir tamaño con formalización laboral, ni asociación con creación de empleos, gentrificación o efecto causal de la apertura.
- No inferir que una categoría carece de importancia por tener un coeficiente impreciso; no completar resultados faltantes con números de una especificación distinta.

---

## Procedimiento de la actividad 
1. **Escribe el código tú primero**, o al menos su esqueleto: qué se lee, qué se
   transforma, qué se estima, qué se imprime.
2. **Pásale esta ficha a un asistente de IA** y pídele la implementación.
3. **Compara** lo que produjo con `Escribir_Con_Especificacion.ipynb`, que está verificada. No
   compares el estilo del código: compara los **números**.
4. **Anota las diferencias** y clasifícalas:

## 4. Diferencias identificadas y clasificación

### 4.1. Tabla comparativa de resultados

| Indicador | Modelo original | Modelo generado por IA |
|---|---:|---:|
| Semilla aleatoria | 42 | 2027 |
| Número de observaciones | 9,895 | 9,895 |
| Número de regresores | 30 | 30 |
| Parámetros estimados | 36 | 36 |
| Coeficiente de distancia | 0.0961 | 0.0885 |
| Valor p de la distancia | < 0.001 | < 0.001 |
| Odds Ratio de distancia | 1.1008 | 1.0925 |
| Variación de las odds (%) | 10.08 % | 9.25 % |
| IC del 95 % de la OR | [1.0643, 1.1387] | [1.0566, 1.1297] |
| Log-verosimilitud | -7,030.4 | -6,992.5 |
| AME distancia (0 a 5 personas) | -0.01397 | -0.01276 |
| MEM distancia (0 a 5 personas) | -0.01632 | -0.01497 |
| Convergencia | Sí | Sí |

### 4.2. Diferencias de estilo, sin efecto en los resultados

La IA utilizó nombres de variables más cortos, redujo los
comentarios, automatizó la selección de regresores y empleó
operaciones vectorizadas para calcular los efectos marginales
(AME y MEM). Estas diferencias modifican la estructura y
eficiencia del código, manteniendo la metodología econométrica.

### 4.3. Decisiones que el asistente tomó y la ficha no especificaba

- **Semilla aleatoria:** utilizó `2027`, mientras que nuestro
  modelo empleó `42`.
- **Optimización:** estableció un máximo de 5,000 iteraciones
  para el algoritmo BFGS.
- **Perfil de predicción:** utilizó las categorías de referencia
  y la distancia mediana, mientras que nosotros definimos un
  establecimiento con características específicas.
- **Reponderación:** incorporó un ajuste adicional de las
  probabilidades para compensar el submuestreo.
- **Significancia estadística:** estableció explícitamente un
  nivel de significancia del 5 %.

### 4.4. Errores que cambian un número

Las diferencias numéricas observadas se explican principalmente
por la elección de una semilla aleatoria distinta, que modifica
las observaciones seleccionadas durante el muestreo, aun cuando
ambos modelos conservan el mismo tamaño muestral.Esto representa una limitación en la reproducibilidad de los
resultados, sin constituir necesariamente un error de programación.





## Lo que hay que observar en el resultado

- **Convergencia no significa identificación:** BFGS terminó exitosamente, pero el coeficiente de tianguis (−10.7301, EE=44.977, p=0.811) tiene un intervalo muy amplio [−98.883, 77.423]. Con 32 observaciones en esa categoría de la submuestra, amerita examinar posible separación o falta de soporte por estrato. También hay solo cinco observaciones de SCIAN 469 y diez del estrato superior.
- **Significancia no significa causalidad:** el coeficiente de distancia excluye cero bajo la inferencia convencional, pero no mide lo que habría ocurrido con los mismos comercios sin el Cablebús. El sentido de la asociación es contrario al que podría sugerir la hipótesis inicial y merece discutirse, no corregirse para conseguir un resultado esperado.
- **La escala de interpretación importa:** el efecto marginal impreso de tianguis para el primer estrato es 1.560047 en unidades de probabilidad por unidad del regresor. Es una pendiente sobre una extensión continua de una variable binaria, no un aumento de 156 puntos porcentuales entre dos establecimientos. Por eso no usamos ese valor como cambio discreto.
- **La muestra importa:** el rebalanceo aumenta artificialmente la representación de los estratos altos. Debemos recuperar una estimación adecuada al universo original antes de presentar probabilidades poblacionales o afirmar que los resultados descriptivos se mantienen fuera de la submuestra.

La conclusión que sí podemos sostener con la ejecución disponible es que, dentro de la especificación rebalanceada, una mayor distancia se relaciona con una mayor propensión estimada a pertenecer a estratos de personal superiores; esta asociación coexiste con diferencias importantes de giro, modalidad, entorno, vialidad y estación. La evidencia no identifica un efecto causal ni permite concluir que alejarse de una estación haga crecer un negocio.
















