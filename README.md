# Modelado bayesiano con PyMC: Iris, salarios y pingüinos

Trabajo práctico integrador de la materia **Estadística e Inferencia II**. Aplica el flujo de trabajo bayesiano completo (análisis exploratorio, elección de priors, ajuste por MCMC, diagnóstico, comparación de modelos e interpretación) a tres conjuntos de datos.

**Autores:** Rocío Rivera y Alejandro Echeverri

**Herramientas:** Python · PyMC · ArviZ · pandas · NumPy · SciPy · seaborn · Matplotlib

## Resumen

| Problema | Datos | Modelos | Resultado principal |
|:---|:---|:---|:---|
| ¿Difiere el largo del pétalo entre especies? | Iris (150 flores) | Normal por especie, jerárquico y no jerárquico | Las tres especies se distinguen con claridad; el modelo jerárquico no mejora la predicción |
| ¿Cómo se relaciona el salario con la educación y el género? | wage1 (526 personas, EE. UU., 1976) | Regresión lineal bayesiana, con y sin género e interacción | Unos 0,54 USD más por hora por año de educación, y una brecha de género de 2,27 USD por hora |
| ¿Cuántos grupos se distinguen por el largo del pico? | Palmer Penguins (342 mediciones) | Mezcla de Normales con K = 2, 3 y 4 | Dos grupos: el pico no alcanza para separar las tres especies |

## Resultados

### Salarios: educación y género

![Salario medio según educación y género](img/salario_educacion_genero.png)

- A igual educación (en el nivel promedio), las mujeres ganan en promedio 2,27 USD menos por hora (HDI del 94%: entre 1,74 y 2,80 menos).
- No hay evidencia clara de que el efecto de la educación sea distinto según el género.
- Incluir el género mejora la predicción: la diferencia de `elpd_loo` es de 29,6, unas 4 veces su error estándar.

**El efecto de un prior mal elegido.** Una primera versión del modelo restringía el intercepto a valores positivos, porque un salario no puede ser negativo. Pero el intercepto es la ordenada al origen de la recta, no un salario observado, y esa restricción sesgaba la pendiente:

| | Prior `HalfNormal(10)` | Prior `Normal(0, 10)` | Mínimos cuadrados |
|:---|:---:|:---:|:---:|
| Intercepto | 0,31 | -0,92 | -0,90 |
| Efecto de un año de educación | 0,45 | 0,54 | 0,54 |

### Pingüinos: ¿dos o tres grupos?

![Mezcla de dos Normales ajustada al largo del pico](img/mezcla_pinguinos.png)

- Los modelos con K = 2, 3 y 4 predicen de forma similar según el WAIC, por lo que elegimos el más simple.
- Aunque hay tres especies, Gentoo y Chinstrap difieren en solo 1,3 mm de largo de pico. Una componente corresponde a Adelie y la otra agrupa a esas dos especies.
- Con esa correspondencia, el 94% de los pingüinos queda en la componente esperada, sin que el modelo haya usado la especie.

### Iris: modelo jerárquico y no jerárquico

- Los dos modelos predicen prácticamente igual (diferencia de `elpd_loo` de 0,11, con un error estándar de 0,23).
- Casi no hay *shrinkage*: con 50 flores por especie y especies muy distintas, los datos pesan mucho más que la información compartida.

## Limitaciones y próximos pasos

- El modelo de salarios usa una distribución Normal y puede predecir valores negativos. Una mejora sería modelar el logaritmo del salario.
- Los resultados sobre salarios describen asociaciones, no efectos causales: no se controló por experiencia, antigüedad ni ocupación.
- Para recuperar las tres especies de pingüinos haría falta una mezcla multivariada, con más medidas además del largo del pico.

## Contenido

```text
├── TP_Integrador_EEI2_RocioRivera_AlejandroEcheverri.ipynb   # Análisis completo
├── wage1.csv                                                  # Datos de salarios
├── img/                                                       # Gráficos del README
└── README.md
```

## Cómo ejecutarlo

```bash
pip install pymc "arviz<1" scikit-learn pandas numpy scipy seaborn matplotlib jupyter
jupyter notebook TP_Integrador_EEI2_RocioRivera_AlejandroEcheverri.ipynb
```

El notebook también puede abrirse en Google Colab; en ese caso hay que subir `wage1.csv` al entorno. Penguins se descarga al ejecutar, así que se necesita conexión a internet.

## Datos

- **Iris:** incluido en scikit-learn (`load_iris`).
- **wage1:** dataset de los libros de econometría de Jeffrey M. Wooldridge.
- **Palmer Penguins:** recopilado por la Dra. Kristen Gorman y cargado con seaborn (`load_dataset("penguins")`).
