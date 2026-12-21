
# Proximidad al Cablebús y tamaño de los establecimientos comerciales en Iztapalapa: un análisis mediante Logit ordinal

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Méndez González Romina Estephania

---

## Pregunta empírica

> ¿En qué medida la proximidad a las estaciones de la Línea 2 del Cablebús se relaciona con la probabilidad de que los establecimientos comerciales pertenezcan a estratos superiores de personal ocupado en Iztapalapa, considerando su actividad económica, infraestructura y entorno comercial?

La motivación económica es que una mejor accesibilidad puede ampliar el mercado potencial de un negocio y facilitar los desplazamientos de sus trabajadores. Sin embargo, no todos los establecimientos necesitan la misma infraestructura ni responden de igual manera a la demanda local. Los comercios grandes también podrían localizarse en espacios más amplios o sobre vialidades importantes, lejos de una estación. Ganning y Miller (2020) estudian la importancia del contexto urbano para el empleo comercial en zonas con transporte masivo; su trabajo ayuda a entender por qué la cercanía, por sí sola, no garantiza el mismo resultado en todas las zonas.

## Datos

| Aspecto | Descripción |
|---|---|
| Fuente de establecimientos | INEGI, [Directorio Estadístico Nacional de Unidades Económicas (DENUE)](https://www.inegi.org.mx/app/mapa/denue/default.aspx). |
| Fuente de estaciones | SEMOVI, [Ubicación de líneas y estaciones/paradas del STE](https://www.datos.cdmx.gob.mx/dataset/geolocalizacion-de-lineas-y-estaciones-paradas-del-servicio-de-transportes-electricos). |
| Archivos de origen | 	Para el collab `código/[01_Preparacion_bases_Cablebus.ipynb]`, es necesario cargar `datos/[denue_inegi_09_.csv]` y `datos/[STE_Cablebus_estaciones.shp]`, con sus archivos complementarios `datos/[STE_Cablebus_estaciones.shx]`, `datos/[STE_Cablebus_estaciones.dbf]`, `datos/[STE_Cablebus_estaciones.prj]`, `datos/[STE_Cablebus_estaciones.cpg]` . Mientras que para el collab `código/[02_Logit_Ordinal_Cablebus.ipyn]`, se requiere cargar el archivo `datos/base_Ordinal_Logit.csv`. |
| Unidad de observación | Un establecimiento comercial registrado en el DENUE (noviembre, 2026), ubicado en Iztapalapa, Ciudad de México, dedicado al comercio al por menor (SCIAN 46) o a la preparación de alimentos y bebidas (SCIAN 722). |
| Número de observaciones | 52,990 establecimientos de acuerdo a la base exportada `datos/base_Ordinal_Logit.csv` en el archivo `código/[01_Preparacion_bases_Cablebus.ipynb]`; pero 9,895 en la submuestra del modelo de acuerdo a nuestro archivo `código/[02_Logit_Ordinal_Cablebus.ipyn]`. |
| Periodo | La edición del DENUE corresponde a diciembre de 2026 y la fecha de la cartografía del STE corresponden al año 2026.|


### Variables de interés

| Variable | Significado | Tipo / unidades |
|---|---|---|
| `per_ocu` | Estrato de personal ocupado: desde 0–5 hasta 251 o más personas. | Categórica ordinal, siete niveles. |
| `dist_estacion_km` | Menor distancia en línea recta entre el establecimiento y alguna estación de la Línea 2. | Continua, kilómetros. |
| `scian_*` | Subsector de actividad económica (461–469 y 722). | 10 indicadores binarios (0/1). |
| `fijo`, `semifijo` | Modalidad de la unidad económica. | 2 indicadores binarios (0/1). |
| `entorno_*` | Sin registro, mercado público, central de abasto, plaza comercial, tianguis u otro entorno registrado. | 6 indicadores binarios (0/1). |
| `vialidad_*` | Tipo de vía donde se ubica el establecimiento, incluyendo otras vialidades agrupadas. | 9 indicadores binarios (0/1). |
| `estacion_*` | Identidad de la estación de la Línea 2 más cercana. | 7 indicadores binarios (0/1). |
| `ageb_id` | Clave geográfica de la AGEB; se conserva para futuros análisis espaciales. | Identificador; no es regresor. |

Adicionalmente, de acuerdo con el Sistema de Clasificación Industrial de América del Norte (SCIAN), seleccionando los sectores y subsectores seleccionados se describen a continuación:
**Sector 46: Comercio al por menor**

- **SCIAN 461:** Comercio al por menor de abarrotes, alimentos, bebidas, hielo y tabaco.
- **SCIAN 462:** Comercio al por menor en tiendas de autoservicio y departamentales.
- **SCIAN 463:** Comercio al por menor de productos textiles, bisutería, accesorios de vestir y calzado.
- **SCIAN 464:** Comercio al por menor de artículos para el cuidado de la salud.
- **SCIAN 465:** Comercio al por menor de artículos de papelería, para el esparcimiento y otros artículos de uso personal.
- **SCIAN 466:** Comercio al por menor de enseres domésticos, computadoras, artículos para la decoración de interiores y artículos usados.
- **SCIAN 467:** Comercio al por menor de artículos de ferretería, tlapalería y vidrios.
- **SCIAN 468:** Comercio al por menor de vehículos de motor, refacciones, combustibles y lubricantes.
- **SCIAN 469:** Intermediación de comercio al por menor, y comercio al por menor a través de catálogos impresos, televisión y similares.

**Sector 72: Servicios de alojamiento temporal y de preparación de alimentos y bebidas**

- **SCIAN 722:** Servicios de preparación de alimentos y bebidas.



## Modelo y estimador

Dado que nuestra variable de interés, `per_ocu`, presenta siete categorías con un orden natural, pero no conocemos el número exacto de personas ocupadas en cada establecimiento, recurrimos a un **modelo Logit ordinal**. Este modelo nos permite estimar la probabilidad de pertenecer a cada estrato sin asumir que la diferencia entre dos categorías consecutivas es constante.

Partimos de una variable latente que representa la propensión del establecimiento a pertenecer a un estrato superior de personal ocupado:

$$
\begin{aligned}
Y_i^* &= X_i'\beta+\varepsilon_i\\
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

Aunque la variable latente no es directamente observable, conocemos el estrato al que pertenece cada establecimiento. De esta manera, estimamos la probabilidad de pertenecer a la categoría j mediante:

$$P(Y_i=j\mid X_i)=
\Lambda(\kappa_j-X_i'\beta)
-\Lambda(\kappa_{j-1}-X_i'\beta)$$

Donde los parámetros kappa representan los umbrales que separan los siete estratos de personal ocupado y Lambda corresponde a la función de distribución logística:

$$
\Lambda(z)=\frac{1}{1+e^{-z}}
$$


Adicionalmente, nuestro trabajo presentó las siguientes características:
| Característica | Descripción |
|---|---|
| **Máxima verosimilitud** | Estimamos 30 coeficientes y 6 umbrales mediante el algoritmo BFGS, el cual convergió después de 256 iteraciones. | 
| **Errores estándar** | Utilizamos errores estándar convencionales, sin agrupamiento geográfico. | L
| **Efectos marginales en la media (MEM)** | Evaluamos las derivadas en la media de los regresores. | 
| **Efectos marginales promedio (AME)** | Calculamos las derivadas individuales y posteriormente las promediamos. |





## **Estrategia de identificación**

Nuestra investigación es de carácter **descriptivo y asociativo**, pues buscamos comprender cómo se relaciona la proximidad a las estaciones de la Línea 2 del Cablebús con la probabilidad de que los establecimientos comerciales pertenezcan a estratos superiores de personal ocupado, sin atribuir a la infraestructura de transporte un efecto causal sobre su tamaño.

Partimos de la idea de que el tamaño de un establecimiento comercial, aproximado mediante su estrato de personal ocupado (`per_ocu`), no necesariamente responde a un único factor, sino a la interacción entre sus características económicas y las condiciones del espacio donde desarrolla sus actividades. En este sentido, mientras que el giro económico permite distinguir actividades con diferentes requerimientos de mano de obra, la modalidad del establecimiento y el entorno comercial aproximan sus condiciones de infraestructura y capacidad operativa; por su parte, el tipo de vialidad, la estación más cercana y la distancia a esta permiten incorporar diferencias de accesibilidad y localización. Esta perspectiva encuentra respaldo en Ganning y Miller (2020), quienes documentan la relación entre las características urbanas alrededor de las estaciones de transporte y el empleo comercial.

Desde el punto de vista econométrico, la elección del **modelo Logit ordinal** resulta pertinente porque aprovecha el orden natural de los estratos de personal ocupado sin imponer una distancia numérica entre sus categorías, tal como fundamenta McCullagh (1980). De esta manera, la incorporación conjunta de los regresores nos permite comparar establecimientos con características observables similares y analizar en qué medida sus diferencias de localización se relacionan con su escala de operación.

No obstante, para sostener una interpretación causal, tendríamos que asumir que, una vez consideradas dichas características, la distancia a las estaciones es independiente de aquellos factores no observados que también se relacionan con el personal ocupado, supuesto que difícilmente podemos garantizar, ya que tanto la ubicación de los establecimientos como la de las estaciones pueden responder a condiciones económicas y geográficas preexistentes, tales como la densidad poblacional, el valor del suelo o la concentración de consumidores.

Por consiguiente, **no pretendemos demostrar que el transporte masivo determine el tamaño de los establecimientos, sino identificar si su proximidad aporta información estadística adicional para explicar la distribución del personal ocupado**, una vez considerada la heterogeneidad observable de los negocios. Bajo esta perspectiva, interpretaremos nuestros resultados como asociaciones estadísticas condicionadas a las características observadas y a la composición de nuestra submuestra, evitando atribuirles un alcance causal que la naturaleza de nuestros datos no permite sustentar.

## Resultados principales

El ajuste guardado terminó satisfactoriamente después de 256 iteraciones. La log-verosimilitud es −7,030.4, el AIC es aproximadamente 14,130 y el BIC 14,390. Estos criterios ayudan a comparar especificaciones ajustadas sobre las mismas observaciones; no certifican por sí solos la calidad predictiva.

Las siguientes afirmaciones corresponden a los resultados de la submuestra rebalanceada, con intervalos de confianza nominales del 95 %:

1. **Distancia:** el coeficiente de la distancia es positivo ($\widehat\beta_d=0.0961$; IC: [0.062, 0.130]; $p<0.001$). Manteniendo los demás regresores constantes, cada kilómetro adicional de distancia se asocia con una razón de *odds* de 1.101 para pertenecer a un estrato superior a un umbral dado (IC: [1.064, 1.139]). Es decir, las *odds* son aproximadamente 10.1 % mayores al estar un kilómetro más lejos; un kilómetro de mayor proximidad corresponde a unas *odds* 9.2 % menores. No equivale a un cambio del 10.1 % en la probabilidad.
2. **Entorno:** frente a la referencia «sin registro», un establecimiento en una plaza comercial presenta *odds* de ubicarse en un estrato superior aproximadamente 3.79 veces mayores (IC: [3.017, 4.767]). La central de abasto presenta una asociación de magnitud semejante, 3.76 (IC: [3.204, 4.421]). El entorno que alberga al negocio parece importar para distinguir escalas de operación.
3. **Modalidad:** frente a los negocios fijos, los semifijos presentan una razón de *odds* de 0.237 (IC: [0.180, 0.311]), equivalente a unas *odds* 76.3 % menores de superar un umbral. Esto no significa que la modalidad cause un menor tamaño; puede reflejar distintos requerimientos de espacio y operación.

En probabilidades, el AME de la distancia para pertenecer a un estrato de seis o más personas es **+1.397 puntos porcentuales por kilómetro adicional** (MEM: +1.632 puntos porcentuales por kilómetro).

El hallazgo central no coincide con una expectativa simple de que los negocios mayores siempre se encuentren más cerca del Cablebús, ya que puede haber una composición comercial distinta alrededor de las estaciones y de las vialidades de mayor capacidad. Por último, la categoría tianguis tiene solo 32 observaciones en la submuestra y un error estándar de 44.977: su coeficiente es demasiado impreciso para formular una conclusión firme.

## Verificación

Verificamos identidades matemáticas y reconstruimos una predicción por una vía distinta del método `predict`:

- **Codificación:** en el primer cuaderno, las sumas por fila de los indicadores de SCIAN, entorno, vialidad y estación son 1 en los 52,990 registros de cada grupo. Las dos modalidades de unidad económica también suman 52,990 observaciones en sus frecuencias. Esto confirma que no se pierden categorías en esos grupos.
- **Coordenadas:** la transformación directa e inversa concuerda a una tolerancia de 0.001 m en las comprobaciones guardadas para estaciones y establecimientos. Verifica la coherencia numérica de la transformación; no la precisión de las coordenadas originales ni la distancia por calles.
- **Probabilidades:** el perfil hipotético del segundo cuaderno (negocio fijo de alimentos, plaza, avenida, estación Xalpa a 0.29 km) genera las probabilidades 0.284294, 0.413303, 0.214844, 0.046520, 0.024181, 0.014085 y 0.002773. Suman exactamente 1.000000 a la precisión impresa.
- **AME:** las siete derivadas impresas de la distancia suman 0.000000, como exige la identidad $\sum_j \partial P(Y=j\mid X)/\partial d=0$. Una ganancia de probabilidad en algunos estratos supone una pérdida en otros.



## Cómo reproducir

Para reproducir el proyecto de manera local, clonamos el repositorio de GitHub mediante Git Bash; no obstante, debido al tamaño de las bases de datos, utilizamos Git LFS para gestionar su descarga y garantizar que los archivos estén completos antes de ejecutar los cuadernos de trabajo. A continuación, se describen los pasos para configurar Git, descargar el repositorio y publicar futuras modificaciones:

```bash
#Configuramos nuestro nombre y correo electrónico asociados a GitHub
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"

#Luego verificamos que Git y Git LFS estén instalados
git --version
git lfs version

#Habilitamos Git LFS para gestionar las bases de datos de gran tamaño
git lfs install

#Y Accedemos a la carpeta donde deseamos almacenar el proyecto (OBS: Sustituir la siguiente ruta por la correspondiente a nuestro equipo)
cd "C:/Users/TuUsuario/Documents"

#Clonamos el repositorio sin descargar simultáneamente los archivos pesados
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/Romina8Mendez/Proyecto_Final_Econometria.git

#Accedemos a la carpeta del repositorio:
cd Proyecto_Final_Econometria

#Descargamos los archivos de gran tamaño gestionados por Git LFS:
git lfs pull

#Ahora consultamos los archivos gestionados mediante Git LFS:
git lfs ls-files

#Y verificamos la integridad de los archivos descargados:
git lfs fsck

#Finalmente comprobamos el estado del repositorio:
git status
```

En este repositorio, en la carpeta `código/` se encontrarán dos archivos .ipynb, los cuales son:

1. `código/01_Preparacion_bases_Cablebus.ipynb` — En este collab integramos las bases del DENUE y del STE para identificar los establecimientos comerciales de Iztapalapa y calcular su distancia a la estación más cercana de la Línea 2 del Cablebús. Construimos los indicadores binarios de las variables nominales y obtenemos una base de 52,990 establecimientos y 37 columnas, lista para la estimación econométrica.

2. `código/02_Logit_Ordinal_Cablebus.ipynb` — Estimamos mediante máxima verosimilitud un modelo Logit ordinal con 30 regresores y una submuestra de 9,895 establecimientos. Analizamos la significancia estadística de los coeficientes, calculamos las probabilidades por estrato de personal ocupado y obtenemos los efectos marginales para comprender cómo se relaciona la distancia con la escala de los establecimientos comerciales.



**Semilla aleatoria:** 42. **Tiempo de ejecución:** 48.49 s


## Declaración del uso de inteligencia artificial

Se empleó ChatGPT como herramienta de apoyo en la elaboración, revisión y ejecución del código, principalmente en el primer cuaderno de Google Colab, ubicado en `código/01_Preparacion_bases_Cablebus.ipynb`; su uso se centró en la implementación del código para transformar las coordenadas geográficas de las bases de datos `DENUE` y `STE_Cablebus_Estaciones`, pasando del sistema de referencia EPSG:4326 a una proyección local Acimutal Equidistante, con la finalidad de calcular las distancias en línea recta, expresadas en metros, entre cada estación del Cablebús y cada establecimiento económico.

Asimismo, se recurrió a esta IA para plantear soluciones a los problemas de ejecución presentados en el segundo cuaderno, ubicado en `código/02_Logit_Ordinal_Cablebus.ipynb`. Dichos problemas surgieron durante la estimación del modelo logit ordinal, cuyo tiempo de ejecución superaba los cinco minutos, por ello, se optó por reagrupar determinadas categorías de las variables correspondientes al entorno, tipo de vialidad y clasificación SCIAN dentro de sus respectivas categorías de «Otros», con el propósito de reducir la dimensionalidad del modelo, disminuir la carga computacional y mejorar los tiempos de ejecución.

## Contribuciones

| Integrante | Qué hizo |
|---|---|
| Romina Estephania Méndez González | Planteamiento de la pregunta, preparación y delimitación de las bases DENUE y STE, construcción de variables, estimación ordinal y análisis de resultados, con el apoyo de IA previamente declarado, así como de la clase práctica `Estimacion_OrdinalLogit` del curso Econometría I impartido por el profesor Benjamin Oliva |

## Referencias

- Ganning, J., y Miller, M. M. (2020). Transit oriented development and retail: Is variation in success explained by a gap between theory and practice? *Transportation Research Part D: Transport and Environment, 85*, 102357. https://doi.org/10.1016/j.trd.2020.102357
- Esri. (s. f.). *Acimutal equidistante*. https://doc.esri.com/es/arcgis-pro/latest/help/mapping/properties/azimuthal-equidistant.html
- Instituto Nacional de Estadística y Geografía. (s.f.). *Directorio Estadístico Nacional de Unidades Económicas (DENUE)* 11/2026. https://www.inegi.org.mx/app/descarga/
- Instituto Nacional de Estadística y Geografía. (2023, 28 de julio). *Sistema de Clasificación Industrial de América del Norte, México SCIAN 2023*. https://www.inegi.org.mx/scian/
- McCullagh, P. (1980). Regression models for ordinal data. *Journal of the Royal Statistical Society: Series B, 42*(2), 109–142 https://doi.org/10.1111/j.2517-6161.1980.tb01109.x
- Secretaría de Movilidad de la Ciudad de México. (2026, 1 de septiembre). *Ubicación de líneas y estaciones/paradas del Servicio de Transportes Eléctricos*. Portal de Datos Abiertos. https://datos.cdmx.gob.mx/dataset/geolocalizacion-de-lineas-y-estaciones-paradas-del-servicio-de-transportes-electricos
- Shrivastava, A. (2026, 26 de mayo). *Getting Started with PyProj in Python. LizardTech*. https://www.lizardtech.com/post/getting-started-with-pyproj-in-python
- Statsmodels. (s. f.). *OrderedModel*. https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html
- Statsmodels. (s. f.). *OrderedModel.transform_threshold_params*. https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.transform_threshold_params.html

































































































































































































































































































































































































































