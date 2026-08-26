# telecom-analysis

## Descripción

Este proyecto analiza datos de clientes de **ConnectaTel** utilizando Python y Pandas. El objetivo es limpiar y preparar los datos, explorar el comportamiento de los usuarios e identificar distintos segmentos según su **edad y nivel de uso** de los servicios.

## Objetivos

* Identificar y corregir problemas de calidad en los datos.
* Analizar la distribución y comportamiento de los usuarios.
* Detectar valores atípicos en las variables de uso.
* Segmentar a los clientes por edad.
* Clasificar a los clientes según su nivel de uso.
* Obtener conclusiones que puedan apoyar la toma de decisiones de ConnectaTel.

## Proceso

### 1. Limpieza y preparación de datos

Se revisaron los datasets para detectar problemas como valores ausentes, edades inválidas, ciudades sin información y fechas inconsistentes.

También se analizaron los valores faltantes de las variables relacionadas con llamadas y mensajes para determinar cuáles correspondían a la estructura natural de los datos y cuáles requerían corrección.

### 2. Análisis exploratorio

Se utilizaron estadísticas descriptivas y visualizaciones para estudiar la distribución de variables como:

* Edad de los usuarios.
* Cantidad de llamadas.
* Cantidad de mensajes.
* Duración de las llamadas.

También se utilizó el método **IQR (rango intercuartílico)** para identificar posibles valores atípicos.

### 3. Segmentación por edad

Los usuarios se clasificaron en tres grupos:

* **Joven:** menores de 30 años.
* **Adulto:** entre 30 y 59 años.
* **Adulto Mayor:** 60 años o más.

El grupo **Adulto** resultó ser el segmento con mayor cantidad de usuarios.

### 4. Segmentación por nivel de uso

Los clientes también fueron clasificados según su actividad en:

* **Bajo uso**
* **Uso medio**
* **Alto uso**

La mayoría de los clientes se encuentra dentro del segmento de **Uso medio**, mientras que el grupo de **Alto uso** representa una proporción considerablemente menor.

## Principales hallazgos

* La mayor parte de los clientes presenta un nivel de uso medio.
* Existen grupos claramente diferenciados según la cantidad de llamadas y mensajes realizados.
* Se encontraron algunos usuarios con consumos considerablemente superiores al resto.
* Los valores atípicos de uso se conservaron, ya que representan comportamientos posibles de clientes y no necesariamente errores en los datos.
* La segmentación permite analizar a los clientes de acuerdo con diferentes patrones de comportamiento.

## Conclusiones

Los resultados muestran que los usuarios de ConnectaTel no presentan un único patrón de consumo. La segmentación por edad y nivel de uso permite identificar diferentes perfiles de clientes y proporciona una base para desarrollar estrategias adaptadas a sus distintos niveles de utilización del servicio.

## Herramientas utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
