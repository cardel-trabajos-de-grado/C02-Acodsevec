# Acodsevec

Aplicación de escritorio en Java que clasifica enfermedades caninas a partir de los síntomas anotados en historias clínicas.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Análisis comparativo de dos sistemas expertos para el apoyo diagnóstico veterinario en los caninos (ACODSEVEC) |
| Autores | Carlos Andrés Cabrera Matabajoy, Christian David Noreña Valencia |
| Director | Joshua David Triana Madrid |
| Codirector | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2016 |
| Repositorios del trabajo | [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec): clasificador en Java con conteo de síntomas<br>[C02-TFIDFAcodsevec](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevec): variante con pesos TF-IDF<br>[C02-TFIDFAcodsevecGUI](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevecGUI): variante TF-IDF con pantalla de diagnóstico<br>[C02-RLMacodsevec](https://github.com/cardel-trabajos-de-grado/C02-RLMacodsevec): prototipo en Python con regresión lineal múltiple |
| Repositorio original | [Christian1994/Acodsevec](https://github.com/Christian1994/Acodsevec) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C02-acodsevec-web/ |

## De qué trata

Los perros que viven en fundaciones no siempre cuentan con la atención oportuna de un especialista. El trabajo compara dos técnicas de inteligencia artificial que proponen un diagnóstico presuntivo a partir de los síntomas: una red neuronal entrenada con backpropagation y un clasificador de documentos, que trata cada historia clínica como un texto.

Se conservan cuatro repositorios. Tres son aplicaciones en Java con el clasificador de documentos; el cuarto es un prototipo en Python con regresión lineal múltiple. Este es el primero de los tres en Java y corresponde a la variante del documento llamada bolsa de palabras con normalización, que usa conteos de síntomas. Los otros dos cambian los conteos por pesos TF-IDF.

## Cómo funciona

El programa trae 463 historias clínicas escritas en `Dataset.java`. Cada una tiene una enfermedad y una lista de síntomas. Entre todas suman 144 descripciones de síntomas distintas. Según el documento, 379 historias vienen de una clínica veterinaria de Cali y 84 de tres consultorios de Tuluá.

| Enfermedad | Historias |
|---|---|
| Gastroenteritis | 137 |
| Hemoparásitos | 108 |
| Dermatitis | 93 |
| Traqueítis | 50 |
| Otitis | 29 |
| Coccidiosis | 21 |
| Amebiasis, cistitis, demodicosis, moquillo y parvovirosis | 5 cada una |

El clasificador sigue estos pasos:

1. Escoge al azar el 80 % de las historias para entrenar y deja el resto para probar.
2. Cuenta cuántas veces aparece cada síntoma en cada enfermedad y forma una matriz.
3. Divide cada fila de la matriz por su norma vectorial.
4. Calcula el producto punto entre cada fila y los síntomas del caso. La enfermedad con el valor más alto es el diagnóstico.

La ventana tiene cuatro acciones: `Entrenar`, `Probar`, `Estadísticas` y `Pruebas cíclicas`. La última repite 100 veces el entrenamiento y la prueba, y escribe un `Reporte.txt` con la precisión mejor, peor y promedio, además de los tiempos.

## Tecnologías

- Java 8 y Swing
- Proyecto de NetBeans con Ant
- Generador de números aleatorios `MersenneTwisterFast`, de terceros

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `src/logica/DatasetLogica.java` | Entrenamiento, similitud, pruebas y reportes |
| `src/modelo/Dataset.java` | Las 463 historias clínicas |
| `src/modelo/Diagnostico.java` | Clase de una historia clínica |
| `src/vista/DatasetVista.java` | Ventana principal |
| `src/mersennetwister/` | Generador aleatorio |
| `nbproject/`, `build.xml` | Configuración de NetBeans y Ant |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

Con Java 8 o superior, se abre la carpeta como proyecto de NetBeans y se ejecuta la clase `vista.DatasetVista`. También se puede usar Ant:

```bash
ant run
```

El programa no necesita base de datos ni conexión a internet. Primero se entrena y después se prueba.

## Resultados

El documento (capítulo 6) reporta 27.000 pruebas con la red neuronal, repartidas entre una, dos y tres capas ocultas, y 100 con la clasificación de documentos. Estos son los mejores promedios de cada técnica:

| Técnica | Aciertos | Historias de entrenamiento | Tiempo |
|---|---|---|---|
| Red neuronal backpropagation, con dos capas ocultas | 73,52 % | 70 % | 22,1 s |
| Bolsa de palabras con normalización | 65,41 % | 70 % | 0,06 s |
| Bolsa de palabras con TF-IDF y normalización | 76,64 % | 80 % | 0,128 s |

Los autores concluyen que la variante con TF-IDF es la más apropiada, por aciertos y por tiempo. También contrastaron los dos sistemas con nueve casos atendidos por un veterinario, y reportan un 66,67 % de aciertos para cada uno.

## Limitaciones

- La red neuronal que describe el documento no está en ninguno de los cuatro repositorios.
- El documento cuenta 140 síntomas para esta técnica y el código tiene 144 descripciones distintas.
- Las historias clínicas están dentro del código, así que agregar casos exige recompilar.
- Cinco de las once enfermedades tienen solo cinco historias.
- El repositorio no guarda los reportes de las pruebas.
- No hay pruebas automáticas.

## Licencia

El repositorio no declara licencia.
