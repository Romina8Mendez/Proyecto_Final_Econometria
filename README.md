# Accesibilidad al transporte público y desarrollo comercial en Iztapalapa: un análisis econométrico mediante modelos de elección binaria.

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Méndez González Romina Estephania

---

## Pregunta empírica

> ¿En qué medida la cercanía a las estaciones de la Línea 2 del Cablebús se relaciona con la probabilidad de que un establecimiento comercial, situado en Iztapalapa, presente una estructura comercial diferente a la de aquellos ubicados en zonas más alejadas de alguna estación del Cablebús?

## Datos

| | |
|---|---|
| Fuente | [encuesta, institución, artículo; con liga] |
| Archivo | `datos/[archivo]` |
| Unidad de observación | [individuo / empresa / municipio-año] |
| N | [número] |
| Periodo | [años] |

| Variable | Significado | Unidades |
|---|---|---|
| | | |

Si los datos no se pueden versionar por tamaño o licencia, `codigo/descargar_datos.py`
debe obtenerlos y el README debe decir cómo.

## Modelo y estimador

> [La ecuación. Qué estimador y por qué. A qué nivel se agrupan los errores estándar
> y por qué a ése. Si el modelo es no lineal, qué efecto marginal se reporta —AME o
> MEM— y por qué.]

## Estrategia de identificación

> [El supuesto que hace creíble la interpretación causal, enunciado de manera que se
> pueda discutir. Qué lo pondría en duda. Qué evidencia se ofrece a su favor.
>
> Si el trabajo es descriptivo, decirlo aquí explícitamente y evitar lenguaje causal
> en el resto del documento. Un trabajo descriptivo honesto vale más que uno causal
> sin identificación.]

## Resultados principales

> [Dos o tres afirmaciones empíricas, cada una con su magnitud, sus unidades y su
> margen de error. No una tabla de regresión sin traducir.]

## Verificación

> [Cuál de las tres se hizo, y su resultado:
>  - contraste contra un número publicado: [cuál, qué tan cerca quedó]
>  - dos implementaciones independientes que coinciden: [cuáles, a qué tolerancia]
>  - identidad matemática comprobada: [cuál, qué valor dio]
>
> Este apartado es obligatorio.]

## Cómo reproducir

```bash
git clone [url]
cd [carpeta]
pip install -r requirements.txt
```

Después, ejecutar en este orden:

1. `codigo/[cuaderno_1].ipynb` — [qué hace, qué produce]
2. `codigo/[cuaderno_2].ipynb` — [qué hace, qué produce]

Los cuadros y figuras se escriben en `resultados/`.

**Semilla aleatoria:** [número]. **Tiempo de ejecución:** [aproximado].

## Declaración del uso de inteligencia artificial

> [En qué se usó: escribir código, depurar, redactar, buscar referencias, ninguna.
>
> Confirmación de que toda referencia bibliográfica fue verificada contra la fuente
> real, y que ningún resultado numérico proviene de un modelo generativo.]

Lista de verificación de `05_Reproducibilidad/lista_de_verificacion.md`: **recorrida y
adjunta**.

## Contribuciones

| Integrante | Qué hizo |
|---|---|
| Romina Estephania Mèndez Gonzàlez | [p. ej., limpieza de datos, estimación principal, verificación] |


## Referencias

> [Sólo las que se consultaron de verdad. Cada una verificada contra la fuente.]



##########################################################
# Proximidad al Cablebús y tamaño de los establecimientos comerciales en Iztapalapa: un análisis mediante Logit ordinal

**Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I**

**Equipo:** Méndez González Romina Estephania

---

## Pregunta empírica

> ¿En qué medida la proximidad a las estaciones de la Línea 2 del Cablebús se relaciona con la probabilidad de que los establecimientos comerciales pertenezcan a estratos superiores de personal ocupado en Iztapalapa, considerando su actividad económica, infraestructura y entorno comercial?

Nos interesa conocer si la cercanía al transporte masivo distingue a los establecimientos de mayor tamaño de los pequeños comercios, una vez consideradas otras características del negocio y de su ubicación. A diferencia de un análisis que se limite a contar locales alrededor de las estaciones, estudiamos la distribución del personal ocupado entre los establecimientos ya registrados.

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


## Modelo y estimador

Usamos un **Logit ordinal** porque conocemos el orden de los intervalos de personal ocupado, pero no el número exacto de personas que trabajan en cada establecimiento. Asignar un valor de empleados a cada rango, especialmente al último intervalo abierto, introduciría supuestos innecesarios.

Sea $Y_i\in\{1,\ldots,7\}$ el estrato del establecimiento $i$, desde el menor hasta el mayor. A partir de la formulación de respuesta ordinal de McCullagh (1980), especificamos:

$$
\begin{aligned}
Y_i^* &= X_i'\beta+\varepsilon_i, \qquad \varepsilon_i\sim\text{Logística}(0,1),\\
X_i'\beta &= \beta_d d_i + A_i'\beta_A + U_i'\beta_U
             + C_i'\beta_C + V_i'\beta_V + E_i'\beta_E,\\
P(Y_i\le j\mid X_i)&=\Lambda(\kappa_j-X_i'\beta),
\qquad j=1,\ldots,6,\\
P(Y_i=j\mid X_i)&=\Lambda(\kappa_j-X_i'\beta)
                  -\Lambda(\kappa_{j-1}-X_i'\beta).
\end{aligned}
$$

Aquí $d_i$ es la distancia; $A_i$, $U_i$, $C_i$, $V_i$ y $E_i$ son los grupos de actividad, modalidad de unidad, entorno, vialidad y estación, respectivamente. $\Lambda(z)=1/(1+e^{-z})$ y los umbrales satisfacen $-\infty=\kappa_0<\kappa_1<\cdots<\kappa_6<\kappa_7=+\infty$.

Estimamos los parámetros por máxima verosimilitud mediante `OrderedModel(..., distr='logit')` de Statsmodels y el algoritmo BFGS. De los 35 regresores originales omitimos, exclusivamente de la matriz de estimación, una categoría por grupo: SCIAN 461, fijo, sin registro, calle y Constitución de 1917. Así evitamos la colinealidad y la constante implícita; no desaparece ningún establecimiento. El modelo incluye 30 coeficientes y seis umbrales, sin intercepto separado.

La ejecución guardada utiliza errores estándar convencionales basados en la curvatura de la verosimilitud, **sin agrupamiento espacial**. Dado que negocios cercanos pueden compartir condiciones económicas no observadas, proponemos contrastar la inferencia agrupando por AGEB en una extensión. En este ajuste, los intervalos y valores p son nominales y dependen de los supuestos del modelo.

Para la distancia reportamos principalmente el efecto marginal promedio (AME), porque resume las pendientes de las probabilidades para los distintos perfiles de la submuestra. También calculamos el efecto marginal en la media (MEM), como comparación. En los regresores binarios, una derivada no es un cambio discreto 0→1: el contraste apropiado en probabilidades requiere cambiar una categoría por su referencia, manteniendo perfiles válidos.

## Estrategia de identificación

La investigación es **descriptiva y asociativa**, no causal. Comparamos establecimientos con características observadas semejantes y distintas distancias, controlando incluso por la estación más cercana. En términos estadísticos, el coeficiente de la distancia mide una asociación condicional dentro de esta especificación.

No podemos asegurar que la localización de las estaciones o de los comercios sea exógena. La densidad poblacional, el flujo peatonal, el precio y la superficie del local, el ingreso de los habitantes o el acceso a otros medios de transporte pueden relacionarse tanto con la distancia como con el tamaño del establecimiento. Además, la distancia en línea recta no equivale a la accesibilidad real a pie. El modelo supone una pendiente común para los seis umbrales y una relación lineal de la distancia con el índice latente; la prueba de paralelismo no se completó en el cuaderno adjunto.

En consecuencia, no medimos la creación de empleos por la inauguración del Cablebús, el cambio en la formalidad laboral ni el desplazamiento comercial. El personal ocupado es una medida ordinal de escala, no un indicador de formalidad.

## Resultados principales

El ajuste guardado terminó satisfactoriamente después de 256 iteraciones. La log-verosimilitud es −7,030.4, el AIC es aproximadamente 14,130 y el BIC 14,390. Estos criterios ayudan a comparar especificaciones ajustadas sobre las mismas observaciones; no certifican por sí solos la calidad predictiva.

Las siguientes afirmaciones corresponden a los resultados de la submuestra rebalanceada, con intervalos de confianza nominales del 95 %:

1. **Distancia:** el coeficiente de la distancia es positivo ($\widehat\beta_d=0.0961$; IC: [0.062, 0.130]; $p<0.001$). Manteniendo los demás regresores constantes, cada kilómetro adicional de distancia se asocia con una razón de *odds* de 1.101 para pertenecer a un estrato superior a un umbral dado (IC: [1.064, 1.139]). Es decir, las *odds* son aproximadamente 10.1 % mayores al estar un kilómetro más lejos; un kilómetro de mayor proximidad corresponde a unas *odds* 9.2 % menores. No equivale a un cambio del 10.1 % en la probabilidad.
2. **Entorno:** frente a la referencia «sin registro», un establecimiento en una plaza comercial presenta *odds* de ubicarse en un estrato superior aproximadamente 3.79 veces mayores (IC: [3.02, 4.77]). La central de abasto presenta una asociación de magnitud semejante, 3.76 (IC: [3.20, 4.42]). El entorno que alberga al negocio parece importar para distinguir escalas de operación.
3. **Modalidad:** frente a los negocios fijos, los semifijos presentan una razón de *odds* de 0.237 (IC: [0.181, 0.312]), equivalente a unas *odds* 76.3 % menores de superar un umbral. Esto no significa que la modalidad cause un menor tamaño; puede reflejar distintos requerimientos de espacio y operación.

En probabilidades, el AME de la distancia para pertenecer a un estrato de seis o más personas es **+1.397 puntos porcentuales por kilómetro adicional** (MEM: +1.632 puntos porcentuales por kilómetro). Una mayor cercanía tiene la dirección contraria. No reportamos un intervalo para el AME porque no está calculado en la ejecución disponible. Tampoco interpretamos este resultado como una predicción calibrada para el universo original.

El hallazgo central no coincide con una expectativa simple de que los negocios mayores siempre se encuentren más cerca del Cablebús. Puede haber una composición comercial distinta alrededor de las estaciones y de las vialidades de mayor capacidad. Es una posibilidad que merecería investigarse con información de demanda, suelo y accesibilidad. Por último, la categoría tianguis tiene solo 32 observaciones en la submuestra y un error estándar de 44.977: su coeficiente es demasiado impreciso para formular una conclusión firme.

## Verificación

Verificamos identidades matemáticas y reconstruimos una predicción por una vía distinta del método `predict`:

- **Codificación:** en el primer cuaderno, las sumas por fila de los indicadores de SCIAN, entorno, vialidad y estación son 1 en los 52,990 registros de cada grupo. Las dos modalidades de unidad económica también suman 52,990 observaciones en sus frecuencias. Esto confirma que no se pierden categorías en esos grupos.
- **Coordenadas:** la transformación directa e inversa concuerda a una tolerancia de 0.001 m en las comprobaciones guardadas para estaciones y establecimientos. Verifica la coherencia numérica de la transformación; no la precisión de las coordenadas originales ni la distancia por calles.
- **Probabilidades:** el perfil hipotético del segundo cuaderno (negocio fijo de alimentos, plaza, avenida, estación Xalpa a 0.29 km) genera las probabilidades 0.284294, 0.413303, 0.214844, 0.046520, 0.024181, 0.014085 y 0.002773. Suman exactamente 1.000000 a la precisión impresa.
- **Reconstrucción independiente:** a partir de los coeficientes y parámetros de umbral impresos en el resumen, recuperamos el índice del perfil ($X'\widehat\beta\approx3.284969$), reconstruimos los seis cortes y aplicamos las diferencias de la función logística. La máxima diferencia absoluta frente a las siete probabilidades guardadas fue $1.863\times10^{-5}$, inferior a $10^{-4}$. Los parámetros publicados solo tienen cuatro decimales. Esta comprobación se efectuó para la preparación de este README, sin volver a estimar el modelo.
- **AME:** las siete derivadas impresas de la distancia suman 0.000000, como exige la identidad $\sum_j \partial P(Y=j\mid X)/\partial d=0$. Una ganancia de probabilidad en algunos estratos supone una pérdida en otros.

Estas verificaciones revisan coherencia matemática, pero no sustituyen la evaluación predictiva fuera de muestra, la prueba de pendientes proporcionales ni la revisión de la incertidumbre espacial. La última celda de conclusiones del segundo cuaderno falla con `NameError: name 'efectos' is not defined`; también hace referencia a `p_lm`, que no se calcula previamente. No presentamos esos diagnósticos como realizados.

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

Para garantizar la continuidad y reproducibilidad del análisis, es importante ejecutar ambos cuadernos en el orden indicado, ya que la base generada en el primero constituye el insumo principal para la estimación del modelo econométrico en el segundo. Si se trabaja desde Google Colab, deberán seguirse los siguientes pasos:

a) Subir `denue_inegi_09_.csv` y los cinco componentes de `STE_Cablebus_estaciones` al directorio de trabajo del archivo `01_Preparacion_bases_Cablebus.ipynb`. 
b) Ejecutar `01_Preparacion_bases_Cablebus.ipynb` con el objetivo de generar el archivo `base_Ordinal_Logit.csv`, mismo que se encuentra en la carpeta `datos/`.
c) Subir `base_Ordinal_Logit.csv` al entorno del segundo cuaderno llamado `02_Logit_Ordinal_Cablebus.ipynb` y ejecutarlo.



**Semilla aleatoria:** 42. **Tiempo de ejecución:** no se registró un tiempo total verificable; depende del equipo y de la optimización. El ajuste guardado requirió 256 iteraciones.

La ejecución disponible no exporta automáticamente todos los cuadros y figuras a `resultados/`; permanecen en las salidas del cuaderno. Si se desea una reproducción íntegra, falta registrar las versiones de las dependencias, automatizar dicha exportación y corregir la celda final.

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
- McCullagh, P. (1980). Regression models for ordinal data. *Journal of the Royal Statistical Society: Series B, 42*(2), 109–142 (incluida la discusión). https://doi.org/10.1111/j.2517-6161.1980.tb01109.x
- Secretaría de Movilidad de la Ciudad de México. (2026, 1 de septiembre). *Ubicación de líneas y estaciones/paradas del Servicio de Transportes Eléctricos*. Portal de Datos Abiertos. https://datos.cdmx.gob.mx/dataset/geolocalizacion-de-lineas-y-estaciones-paradas-del-servicio-de-transportes-electricos
- Shrivastava, A. (2026, 26 de mayo). *Getting Started with PyProj in Python. LizardTech*. https://www.lizardtech.com/post/getting-started-with-pyproj-in-python
- Statsmodels. (s. f.). *OrderedModel*. https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html
- Statsmodels. (s. f.). *OrderedModel.transform_threshold_params*. https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.transform_threshold_params.html

































































































































































































































































































































































































































