* **Práctica Web Scraping.docx** - Respuestas a las preguntas de la práctica.
* **GraficoGreenHouseGas1.pdf** - Anexo a la pregunta 7. Línea de tendencia o regresión sobre el inventario de gases de efecto invernadero en la UE.
* **GraficoGreenHouseGas2.pdf** - Anexo a la pregunta 7. Inventario de gases de efecto invernadero en la UE. Muestra de 4 países con respecto al total de la UE.
* **webScraper.py** - Script escrito en Python 3 que recolecta los datos desde la web de Eurostat.

Dentro del directorio **ficherosCSV** se encuentran varios ficheros de datos producidos por el script. Todos muestran:

* En el eje vertical un país de la Unión, además de incluir una fila que representa el agregado total de los 28 países.
* En el eje horizontal, los años que van desde 1990 hasta 2015. Incluye además cuatro columnas correspondientes a los valores mínimo y máximo, desviación estándar y varianza de los valores. Además de un punto representativo para geolocalizar cada país.

Cada uno de los ficheros CSV muestra los valores referidos a un sector de emisión de gases de efecto invernadero particular. Se explica a continuación:

* **GreenHouseGases_CRF1-6X4_MEMONIA.csv** - Todos los sectores (excluyendo UTS, incluyendo la aviación internacional)
* **GreenHouseGases_CRF1A1.csv** - Quema de combustible por industria de la energía
* **GreenHouseGases_CRF1A2.csv** - Quema de combustible por fábricas y construcción
* **GreenHouseGases_CRF1A3.csv** - Quema de combustible por el sector de transportes
* **GreenHouseGases_CRF2.csv** - Procesos industriales y uso de productos
* **GreenHouseGases_CRF3.csv** - Agricultura
* **GreenHouseGases_CRF5.csv** - Gestión de residuos
* **GreenHouseGases_TOTX4_MEMONIA.csv** - Todos los sectores y producción indirecta de CO2 (excluyendo UTS, incluyendo la aviación internacional)

(*) _UTS: Sector de uso de la tierra, cambio de uso de la tierra y silvicultura_