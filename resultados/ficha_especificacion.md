# Ficha de especificación

Este es el insumo de la actividad. **No es un *prompt*** en el sentido de una frase
ingeniosa que se le dice al modelo: es la especificación econométrica del trabajo, y
tendría que escribirse igual si el código lo fuera a programar una persona.

La tesis de la actividad es que **casi todo el trabajo intelectual está en llenar esta
ficha**. Una vez llena, generar el código es mecánico —lo puede hacer un asistente, y
lo hará bien—. Si la ficha está incompleta, ningún asistente lo va a suplir: va a
elegir por nosotros y no va a decir que eligió.

---

## Ficha del ejercicio: función de costos de Nerlove (1963)

### 1. Pregunta empírica

¿Presenta la industria de generación eléctrica economías de escala? Es decir: ¿el
costo total crece menos que proporcionalmente respecto del producto?

### 2. Datos

| | |
|---|---|
| Archivo | `../../Clase_01_RegresionLineal/nerlove63.dta` |
| Formato | Stata (`.dta`); se lee con `pandas.read_stata` |
| Unidad de observación | Empresa de generación eléctrica, Estados Unidos, 1955 |
| N esperado | 145 |

| Variable | Significado | Unidades |
|---|---|---|
| `totcost` | Costo total | millones de dólares |
| `output` | Producto | miles de millones de kWh |
| `plabor` | Precio del trabajo | índice |
| `pfuel` | Precio del combustible | índice |
| `pkap` | Precio del capital | índice |

### 3. Modelo

Función de costos Cobb-Douglas, estimada en logaritmos:

```
ln(totcost) = b0 + b1·ln(output) + b2·ln(plabor) + b3·ln(pfuel) + b4·ln(pkap) + e
```

- **Estimador:** MCO.
- **Linealidad:** el modelo es lineal en los parámetros, no en las variables. Esta
  distinción está en el capítulo 1 de las notas y es la razón por la que MCO aplica.
- **Errores estándar:** los clásicos. Son datos de corte transversal sin estructura de
  agrupamiento conocida. *(Si la especificación no dijera esto, el asistente elegiría
  por omisión y no lo mencionaría.)*

### 4. Qué se debe reportar

1. Cuadro de coeficientes con errores estándar, estadísticos t y valores p.
2. `N` y `R²`.
3. La **elasticidad costo-producto** `b1` y la medida de economías de escala `1/b1`,
   con su interpretación.
4. La **prueba de homogeneidad de grado uno en los precios**: bajo la teoría, la
   función de costos debe ser homogénea de grado 1 en los precios de los insumos, de
   modo que `b2 + b3 + b4 = 1`. Reportar el estadístico F y su valor p.
5. Una **verificación explícita** contra el resultado publicado: `b1 = 0.721` y
   `N = 145` según Nerlove (1963), reproducido en Greene (2012, cap. 10).

### 5. Qué NO hay que hacer

- No transformar variables que la especificación no pide transformar.
- No eliminar observaciones. Si aparecen faltantes, reportarlos, no descartarlos en
  silencio (ver el BUG 02 de `02_Depurar`).
- No agregar controles «que suelen mejorar el ajuste». El modelo es el que está arriba.

---

## Procedimiento de la actividad

1. **Escribe el código tú primero**, o al menos su esqueleto: qué se lee, qué se
   transforma, qué se estima, qué se imprime.
2. **Pásale esta ficha a un asistente de IA** y pídele la implementación.
3. **Compara** lo que produjo con `Escribir_Con_Especificacion.ipynb`, que está verificada. No
   compares el estilo del código: compara los **números**.
4. **Anota las diferencias** y clasifícalas:
   - ¿Diferencias de estilo, sin efecto en el resultado?
   - ¿Decisiones que el asistente tomó y la ficha no especificaba?
   - ¿Errores que cambian un número?
5. **Registra qué le faltó a la ficha.** Si el asistente tuvo que elegir algo, la
   especificación estaba incompleta. Ése es el hallazgo de la actividad, no el código.

## Lo que hay que observar en el resultado

Cuando la actividad esté terminada, la solución de referencia habrá mostrado dos
cosas incómodas que la ficha no anticipa:

- **La suma de los coeficientes de precios es 0.64, no 1**, y sin embargo la prueba F
  **no rechaza** la restricción de homogeneidad (p = 0.45). «Lejos de 1» y
  «estadísticamente distinto de 1» no son lo mismo. Los errores estándar de esos
  coeficientes son grandes.
- **El coeficiente del precio del capital sale negativo** (−0.22), lo cual es
  económicamente inadmisible: un insumo más caro no puede abaratar el costo total. No
  es un error de programación — está en el artículo original, que lo atribuye a error
  de medición en `pkap`.

Ninguna de las dos cosas la iba a señalar un asistente, porque el código es correcto.
**Replicar un resultado publicado no lo vuelve económicamente defendible**, y detectar
eso es trabajo del economista.

---

## Ejercicio de extensión

Escribe la ficha completa para uno de estos ejercicios, y luego genera el código a
partir de ella:

1. **Elección binaria** (`Clase_05`, cap. 7): logit de participación laboral con los
   datos de Mroz, reportando efectos marginales. *Cuidado: la ficha debe decir si son
   promediados o en la media, y por qué — ver el CASO 2 de `04_Verificar_resultados`.*
2. **Datos panel** (`Clase_04`, cap. 5): efectos fijos sobre el panel de salarios.
   *La ficha debe especificar el nivel de agrupamiento de los errores estándar.*
3. **Variables instrumentales** (`Clase_02`, cap. 3): 2SLS de instituciones sobre
   ingreso. *La ficha debe indicar la muestra base y qué diagnóstico de instrumento
   débil se reporta.*

En los tres casos, la parte difícil es la nota en cursivas.













# Ficha de especificación econométrica

**Proyecto:** Proximidad al Cablebús y tamaño de los establecimientos comerciales en Iztapalapa

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Alumna:** Méndez González Romina Estephania

Esta ficha delimita qué queremos estimar, cómo construimos las variables y bajo qué supuestos podemos interpretar los resultados. Su finalidad es que las decisiones econométricas sean explícitas y que la implementación pueda comprobarse sin depender de quien escribió el código.

---

## 1. Pregunta empírica

> ¿En qué medida la proximidad a las estaciones de la Línea 2 del Cablebús se relaciona con la probabilidad de que los establecimientos comerciales pertenezcan a estratos superiores de personal ocupado en Iztapalapa, considerando su actividad económica, infraestructura y entorno comercial?

La variable que buscamos explicar es el tamaño del establecimiento, aproximado mediante el estrato de personal ocupado, pero no pretendemos estimar el efecto causal de la inauguración del Cablebús en los establecimientos comerciales.. 

La hipótesis económica inicial es que la cercanía al transporte podría favorecer establecimientos de mayor escala, al facilitar el acceso de clientes y trabajadores. En ese caso, al medir la distancia —y no la proximidad— esperaríamos un coeficiente negativo. No obstante, es posible que cerca de las estaciones predominen pequeños negocios orientados al consumo cotidiano y que los comercios de mayor tamaño requieran ubicaciones con más espacio o facilidades logísticas. 



## 2. Datos

| Aspecto | Especificación |
|---|---|
| Fuentes | [DENUE del INEGI](https://www.inegi.org.mx/app/mapa/denue/default.aspx) y [cartografía del STE de SEMOVI](https://www.datos.cdmx.gob.mx/dataset/geolocalizacion-de-lineas-y-estaciones-paradas-del-servicio-de-transportes-electricos). |
| Archivos | `denue_inegi_09_.csv` (CSV, latin1) y `STE_Cablebus_estaciones.shp` (Shapefile con sus componentes). |
| Unidad de observación | Establecimiento económico registrado, no trabajador ni empresa consolidada. |
| Cobertura geográfica | Alcaldía Iztapalapa (entidad 09, municipio 007); siete estaciones de la Línea 2 del Cablebús. |
| Cobertura económica | Comercio al por menor (SCIAN 46) y preparación de alimentos y bebidas (SCIAN 722). |
| Periodo | Único corte transversal; la edición y fecha exactas de las descargas originales quedan por validar. |
| N esperado | 88,000 |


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


Los estratos permiten estudiar diferencias de escala en la ocupación, pero no equivalen a categorías de formalidad laboral ni a un conteo de puestos de trabajo creados.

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

Planteamos un modelo Logit ordinal de probabilidades acumuladas proporcionales (McCullagh, 1980). Introducimos una variable latente $Y_{i}^{*}$ que resume la propensión de un establecimiento a pertenecer a un estrato de personal más alto:


per_ocu* = b1·dist_estacion_km
         + b2·scian_462 + b3·scian_463 + b4·scian_464
         + b5·scian_465 + b6·scian_466 + b7·scian_467
         + b8·scian_468 + b9·scian_469 + b10·scian_722
         + b11·semifijo
         + b12·entorno_mercado + b13·entorno_central_abasto
         + b14·entorno_plaza + b15·entorno_otro + b16·entorno_tianguis
         + b17·vialidad_avenida + b18·vialidad_eje_vial
         + b19·vialidad_circuito + b20·vialidad_calzada
         + b21·vialidad_otro + b22·vialidad_cerrada
         + b23·vialidad_andador + b24·vialidad_periferico
         + b25·estacion_quetzacoatl + b26·estacion_las_torres
         + b27·estacion_xalpa + b28·estacion_lomas
         + b29·estacion_san_miguel + b30·estacion_santa_marta
         + e


La función $\Lambda$ es la distribución logística estándar; $\kappa_0=-\infty$ y $\kappa_7=+\infty$. Los seis umbrales finitos deben estar estrictamente ordenados. No incorporamos una constante separada porque los umbrales ya determinan la localización de la distribución latente.

De cada grupo de indicadores omitimos una categoría al estimar:

| Grupo | Referencia | N.º de regresores incluidos |
|---|---|---:|
| Distancia | No aplica (continua) | 1 |
| SCIAN | 461 | 9 |
| Modalidad | Fijo | 1 |
| Entorno | Sin registro | 5 |
| Vialidad | Calle | 8 |
| Estación | Constitución de 1917 | 6 |
| **Total** | | **30** |

Esto no elimina observaciones ni categorías de la base exportada; establece con respecto a qué categoría se comparan los coeficientes. Por ejemplo, un establecimiento fijo queda representado por `semifijo=0`, y uno del SCIAN 461 por cero en los nueve indicadores SCIAN incluidos.

El estimador es máxima verosimilitud, aplicada a la submuestra y sin ponderaciones ni penalización, con seis umbrales y 30 pendientes (36 parámetros). La función que maximizamos es:

$$
\ell(\beta,\kappa)=\sum_{i=1}^{n}\sum_{j=1}^{7}
\mathbf{1}\{Y_i=j\}\log\left[
\Lambda(\kappa_j-\eta_i)-\Lambda(\kappa_{j-1}-\eta_i)
\right].
$$

Implementación: `OrderedModel(y, X_modelo, distr='logit')` y `fit(method='bfgs')`. Statsmodels parametriza el primer umbral libremente y los restantes mediante logaritmos de incrementos positivos, lo que garantiza el orden de los cortes. Las pendientes y umbrales se estiman conjuntamente.

**Errores estándar:** en la implementación actual son los convencionales del modelo de máxima verosimilitud. No se agrupan por estación ni por AGEB. Las observaciones geográficamente próximas podrían compartir factores no observados, por lo que la independencia condicional puede fallar; los intervalos reportados son nominales. Como revisión de sensibilidad, se propone una covarianza agrupada por AGEB, comprobando primero el número y tamaño de grupos. Agrupar solo por las siete estaciones ofrecería pocos conglomerados para una aproximación asintótica convencional.

### 3.2. Hipótesis de interés e interpretación

Para el coeficiente de la distancia:

$$
H_0:\beta_d=0\qquad\text{vs.}\qquad H_1:\beta_d\ne0.
$$

Usamos un nivel de significancia de 5 %. El modelo implica

$$
\log\frac{P(Y_i>j\mid X_i)}{P(Y_i\leq j\mid X_i)}
=\eta_i-\kappa_j,\quad j=1,\ldots,6.
$$

Por tanto, $e^{\beta_d}$ es la razón de *odds* de superar cualquier umbral asociada con un kilómetro adicional de distancia, con las demás variables constantes. El signo positivo señala una mayor propensión a estratos superiores conforme aumenta la distancia, no conforme aumenta la cercanía. Los coeficientes de los indicadores se interpretan frente a su categoría de referencia.

### 3.3. Efectos marginales

Para la distancia, con $f(z)=\Lambda(z)[1-\Lambda(z)]$, las pendientes individuales y promedios son:

$$
\begin{aligned}
\frac{\partial P(Y_i=j\mid X_i)}{\partial d_i}
&=\beta_d[f(\kappa_{j-1}-\eta_i)-f(\kappa_j-\eta_i)],\\
AME_j&=\frac{1}{n}\sum_{i=1}^n\frac{\partial P(Y_i=j\mid X_i)}{\partial d_i},\\
MEM_j&=\left.\frac{\partial P(Y_i=j\mid X_i)}{\partial d_i}\right|_{X_i=\bar X}.
\end{aligned}
$$

Reportamos prioritariamente los AME, pues consideramos la heterogeneidad de las observaciones en vez de evaluar solo un perfil construido con las medias. Multiplicamos por 100 para expresar los efectos en puntos porcentuales por kilómetro. Para responder directamente por estratos superiores a cinco personas, sumamos los efectos de $j=2,\ldots,7$ (equivalentemente, cambiamos el signo del efecto del primer estrato).

El MEM es un complemento: en un modelo no lineal, el promedio de los efectos no equivale al efecto en las medias. Las medias de indicadores binarios tampoco describen necesariamente un establecimiento existente.

Para los indicadores de modalidad, actividad, vialidad, entorno y estación, el contraste económico adecuado en probabilidades es un **cambio discreto** frente a la referencia, no una derivada infinitesimal. Debe calcularse $P_j(X_i^{(c)})-P_j(X_i^{(ref)})$ y promediarse, asegurando que solo una categoría del grupo se active. El cuaderno actual imprime derivadas también para las variables binarias; no interpretarlas como diferencias efectivas de probabilidades entre dos tipos de negocio.

### 3.4. Alcance e identificación

La especificación supone una asociación lineal de la distancia con el índice latente y pendientes iguales entre todos los umbrales. Estas restricciones deben evaluarse (por ejemplo, con un diagnóstico de odds proporcionales y una especificación flexible de distancia); la ejecución adjunta no proporciona esos resultados.

Se trata de un análisis transversal, sin observaciones anteriores y posteriores a la apertura ni grupo de comparación diseñado para identificación causal. Controlar la actividad, modalidad, entorno, vialidad y estación contribuye a diferenciar perfiles comerciales, pero no garantiza exogeneidad. La elección de ubicación, el valor del suelo, el flujo de clientes, la infraestructura de otros transportes y la superficie de los negocios son posibles factores omitidos. Además, un traslado hipotético que cambia la distancia manteniendo fija la estación se interpreta como comparación dentro del área asociada a esa estación, no como una intervención que pueda realizarse literalmente en cualquier lugar.

## 4. Qué se debe reportar

| Resultado o diagnóstico | Evidencia del cuaderno / criterio |
|---|---|
| Distribución de la respuesta | N completo y submuestra por estrato; mostrar cómo cambia la composición. |
| Estimación | Tabla de coeficientes, errores estándar, valores z, valores p e intervalos del 95 %; seis umbrales ordenados. |
| Ajuste | N=9,895; 30 regresores, 36 parámetros, 256 iteraciones con optimización exitosa; log-verosimilitud −7,030.4, AIC ≈14,130, BIC ≈14,390. No corresponde reportar el R² de MCO. |
| Distancia | Coeficiente 0.0961; EE ≈0.017, z=5.577, p<0.001, IC95 % [0.062, 0.130]. OR=1.101 (IC95 % [1.064, 1.139]) por km adicional. |
| AME de distancia | −1.397 pp/km para 0–5 personas; +1.397 pp/km para seis o más personas. MEM acumulado: +1.632 pp/km. Falta calcular IC del AME. |
| Probabilidades | Mostrar siete probabilidades para el perfil hipotético válido de la sección 4 y verificar la suma unitaria. No afirmar calibración para todos los comercios. |
| Categorías de baja frecuencia | Examinar apoyo por estrato y posibles problemas de separación, especialmente tianguis y SCIAN 469. |
| Diagnóstico de pendiente común y sensibilidad | Pendiente de cálculo: prueba de proporcionalidad, estimación con base completa o diseño ponderado, y covarianza espacialmente agrupada. |

### Resultados que responden a la pregunta

En la submuestra, el signo positivo de la distancia contradice la dirección que inicialmente esperábamos: un kilómetro adicional se asocia con unas *odds* de estratos superiores 10.1 % mayores, condicionales a los regresores. Si trasladamos la interpretación a probabilidades, la pendiente promedio de pertenecer a seis o más personas es +1.397 puntos porcentuales por kilómetro adicional. Su inversa en términos de cercanía es una asociación negativa. La evidencia nominal contra $H_0$ se refiere al coeficiente; el intervalo del AME no se obtuvo en el cuaderno.

Este resultado puede convivir con que las estaciones concentren numerosos comercios pequeños: nuestra variable dependiente mide escala, no densidad comercial. El entorno de plaza y de central de abasto, frente a «sin registro», muestra razones de *odds* cercanas a 3.79 y 3.76 (IC95 % [3.02, 4.77] y [3.20, 4.42]), mientras que la modalidad semifija, frente a la fija, presenta una razón cercana a 0.237 (IC95 % [0.181, 0.312]). Una avenida frente a una calle tiene un coeficiente de 0.8367, con IC95 % [0.707, 0.967]; esto puede reflejar oportunidades comerciales y logística diferentes. Las diferencias entre estaciones se interpretan respecto a Constitución de 1917 y no como efectos de las estaciones por sí mismas.

Estos resultados deben leerse conjuntamente: la cercanía al transporte es una característica de localización relevante, pero no resume toda la estructura comercial de Iztapalapa. La literatura sobre comercio en zonas de transporte masivo (Ganning y Miller, 2020) también señala el valor del contexto urbano. El ajuste no permite aislar un efecto de la inauguración del Cablebús.

### Ejemplo de predicción

El cuaderno considera un negocio fijo de preparación de alimentos, en una plaza sobre una avenida, a 0.29 km de Xalpa. La distribución estimada es:

| Estrato | Probabilidad (%) |
|---|---:|
| 0 a 5 | 28.4294 |
| 6 a 10 | 41.3303 |
| 11 a 30 | 21.4844 |
| 31 a 50 | 4.6520 |
| 51 a 100 | 2.4181 |
| 101 a 250 | 1.4085 |
| 251 y más | 0.2773 |
| **Total** | **100.0000** |

La categoría modal es 6 a 10 personas y la probabilidad acumulada de pertenecer a seis o más es 71.5706 % para ese perfil en el modelo rebalanceado. No es una frecuencia observada ni una probabilidad poblacional validada.

## 5. Qué NO hay que hacer

- No convertir los rangos de personal ocupado a un conteo exacto de empleados, ni usar MCO como si la respuesta fuera una variable continua.
- No recortar establecimientos por un radio arbitrario ni transformar la distancia en categorías, puesto que el regresor central es continuo.
- No eliminar los «sin registro» de entorno ni mezclarlos con otros entornos registrados.
- No introducir todos los indicadores de un grupo en la matriz de estimación, añadir un intercepto separado o eliminar las categorías de referencia del CSV.
- No presentar las probabilidades de la submuestra como probabilidades poblacionales. No afirmar que reducir el desbalance elimina sesgos.
- No interpretar un coeficiente logit como puntos porcentuales, ni una derivada de un indicador binario como su cambio discreto efectivo.
- No confundir tamaño con formalización laboral, ni asociación con creación de empleos, gentrificación o efecto causal de la apertura.
- No inferir que una categoría carece de importancia por tener un coeficiente impreciso; no completar resultados faltantes con números de una especificación distinta.

---

## Procedimiento de la actividad y verificación

1. **Preparación.** Ejecutar el cuaderno 01 con las bases DENUE y STE. Comparar el número de registros, el orden de los estratos, las frecuencias y las dimensiones del CSV con lo especificado aquí.
2. **Estimación.** Ejecutar el cuaderno 02 utilizando el CSV anterior y semilla 42. Verificar el nombre y orden de los 30 regresores, las categorías de referencia y la convergencia.
3. **Comprobación numérica.** En las salidas del cuaderno 01, los indicadores suman uno en los 52,990 registros para cada uno de los cuatro grupos comprobados y las coordenadas recuperadas satisfacen una tolerancia de 0.001 m. En el cuaderno 02, las siete probabilidades del ejemplo suman 1.000000 y los siete AME de distancia suman 0.000000 a la precisión impresa. Como comprobación independiente efectuada al preparar esta ficha, reconstruimos los cortes a partir de los parámetros impresos:

$$
\begin{aligned}
\kappa_1&=\theta_1,\quad \kappa_j=\kappa_{j-1}+\exp(\theta_j),\quad j=2,\ldots,6,\\
\widehat\eta&\approx3.284969.
\end{aligned}
$$

Evaluamos las siete diferencias de probabilidades con la función logística y obtuvimos una discrepancia máxima de $1.863\times10^{-5}$ frente a `predict` (tolerancia $10^{-4}$; coeficientes redondeados). Es una verificación de la predicción guardada, no una nueva estimación.

4. **Registrar diferencias y limitaciones.** La última celda de conclusiones presenta un `NameError` porque el objeto `efectos` no existe y hace referencia a un diagnóstico `p_lm` tampoco calculado en la versión adjunta. Corregir esa celda después de implementar los intervalos de los AME y el diagnóstico de paralelismo, o redactar la conclusión con los resultados disponibles. Un resultado de otra versión del notebook no debe sustituir el faltante.
5. **Valorar la robustez.** Comparar en una extensión con la población completa, considerar incertidumbre agrupada por AGEB y calcular cambios discretos para los indicadores. Revisar la estabilidad de categorías con pocos registros y, si se busca predicción, evaluar probabilidades y calibración con datos que preserven la composición original.

## Lo que hay que observar en el resultado

- **Convergencia no significa identificación:** BFGS terminó exitosamente, pero el coeficiente de tianguis (−10.7301, EE=44.977, p=0.811) tiene un intervalo muy amplio [−98.883, 77.423]. Con 32 observaciones en esa categoría de la submuestra, amerita examinar posible separación o falta de soporte por estrato. También hay solo cinco observaciones de SCIAN 469 y diez del estrato superior.
- **Significancia no significa causalidad:** el coeficiente de distancia excluye cero bajo la inferencia convencional, pero no mide lo que habría ocurrido con los mismos comercios sin el Cablebús. El sentido de la asociación es contrario al que podría sugerir la hipótesis inicial y merece discutirse, no corregirse para conseguir un resultado esperado.
- **La escala de interpretación importa:** el efecto marginal impreso de tianguis para el primer estrato es 1.560047 en unidades de probabilidad por unidad del regresor. Es una pendiente sobre una extensión continua de una variable binaria, no un aumento de 156 puntos porcentuales entre dos establecimientos. Por eso no usamos ese valor como cambio discreto.
- **La muestra importa:** el rebalanceo aumenta artificialmente la representación de los estratos altos. Debemos recuperar una estimación adecuada al universo original antes de presentar probabilidades poblacionales o afirmar que los resultados descriptivos se mantienen fuera de la submuestra.

La conclusión que sí podemos sostener con la ejecución disponible es que, dentro de la especificación rebalanceada, una mayor distancia se relaciona con una mayor propensión estimada a pertenecer a estratos de personal superiores; esta asociación coexiste con diferencias importantes de giro, modalidad, entorno, vialidad y estación. La evidencia no identifica un efecto causal ni permite concluir que alejarse de una estación haga crecer un negocio.

## Referencias de apoyo

- Ganning, J., y Miller, M. M. (2020). Transit oriented development and retail: Is variation in success explained by a gap between theory and practice? *Transportation Research Part D: Transport and Environment, 85*, 102357. https://doi.org/10.1016/j.trd.2020.102357
- INEGI. (s. f.). *Directorio Estadístico Nacional de Unidades Económicas*. https://www.inegi.org.mx/app/mapa/denue/default.aspx
- McCullagh, P. (1980). Regression models for ordinal data. *Journal of the Royal Statistical Society: Series B, 42*(2), 109–142 (incluida la discusión). https://doi.org/10.1111/j.2517-6161.1980.tb01109.x
- SEMOVI. (s. f.). *Ubicación de líneas y estaciones/paradas del STE*. https://www.datos.cdmx.gob.mx/dataset/geolocalizacion-de-lineas-y-estaciones-paradas-del-servicio-de-transportes-electricos
- Statsmodels. (s. f.). *OrderedModel*. https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html
- Statsmodels. (s. f.). *OrderedModel.transform_threshold_params*. https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.transform_threshold_params.html

Material de apoyo del curso: práctica `Estimacion_OrdinalLogit`, Econometría I, Facultad de Ciencias, UNAM.















