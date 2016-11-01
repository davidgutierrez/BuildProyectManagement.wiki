# “Planteamiento del problema e identificación de las tareas de análisis”

##Comprensión del Negocio:

### Acerca de la compañia

Una multinacional que se encarga de la construcción e instalación de proyectos.

### Cliente Directo

El cliente directo es el Director de PMO (Project Management Office). Una de sus principales labores es presentar a la junta directiva los avances de cada uno de los proyectos comparándolos con la línea base.

### Identificación del Problema

Con el fin de garantizar y controlar cada uno de sus proyectos la oficina de administración de proyectos debe generar reportes semanales y mensuales de diferentes departamentos para verificar constantemente el avance del proyecto y la administración de dinero en cada área.
Estos reportes deben ser unificados de diferentes fuentes y formatos de datos que maneja cada departamento para ser presentado en un único formato que va dirigido al área gerencial. Basado en estos reportes finales unificados la gerencia toma decisiones de ajustes y restructuración en cada proyecto de ser necesario. Este formato final debe ser claro, entendible y debe resaltar las características más relevantes para el proyecto.
Actualmente el proceso de verificación y unificación de las fuentes se hace a mano a través de múltiples tablas de Excel, por otro lado, parte de la información es procesada por un software llamado primavera propietaria de Oracle que permite la administración y control de múltiples proyectos, para el caso del cliente lo que le aporta esta herramienta no es muy relevante ya que ellos no manejan múltiples proyectos a la vez. Primavera también genera una especie de dashboard que es muy restrictivo en cuanto a la visualización de los parámetros de interés del cliente. El cliente ha venido trabajando en el mejoramiento del proceso de generación de los informe de :

###Actividad y Desempeño.

Costos.
Con este propósito ha venido trabajando con los múltiples departamentos y con la gerencia para determinar los datos relevantes y la presentación de los datos para cada uno de los informes. Gracias a este trabajo se logro un dashboard de actividad y desempeño depurado con solo los parámetros de interés para la empresa. Para este dashbord el cliente necesita mejorar la forma de presentación y navegación, ya que actualmente debe gastar tiempo en la generación del dashboard cada vez que requiera generar el informe semanal y mensual para cada proyecto. Sobre el dashboard de Costos el cliente se encuentra en el proceso de depuración y coordinación entre los departamentos y la gerencia. Por el momento cuentan con una base del tablero de costos que no es definitivo, por lo cual requieren una propuesta para representar los costos que implica cada proyecto. Adicionalmente nos manifestó que con el proceso actual le cuesta mucho esfuerzo y tiempo detectar desviaciones de tiempo y dinero en la ejecución de cada uno de los proyectos.


# Caracterización de los Datos

## What

Los datos están en forma de tabla (Todas las tablas se encuentran en un libro de Excel que fue obtenido desde el programa “Primavera”).
En cuanto a los atributos, la mayoría son de tipo cuantitativo secuencial. Pero también existen unos con una semántica especial (Usan una semántica temporal), los cuales se utilizan para identificar una fecha (día, mes y año).

## Why

### Valor ganado

T1. Identificar cuales son las desviaciones en Ingeniería, Procura y Construcción que más influyen en el desempeño.
T2. Presentar la tendencia del Valor planeado (Pv), el ¨Valor Ganado (EV) y el Costo Actual (AC) en Global.
T3. Comparar la distribución del PV, el EV y el AC para las áreas de Ingeniería, Procura y Construcción.
T4. Identificar en una semana en específica los valores para el PV, el EV y el AC.
Histograma

T5. Presentar cuales son los las horas consumidas tanto directa como directamente
T6. Comparar las Horas hombre Programadas con las Reales por cada periodo.
Productividad

T7. Comparar la distribución planeada de los parámetros más relevantes en el proyecto (Concreto, Acero, Estructura, Soldadura) vs la distribución real para determinar los cruces de tiempo y los periodos en donde no se cumplieron los valores esperados para cada parámetro.
T8. Navegar sobre los parámetros de productividad para seleccionar y presentar los parámetros más relevantes para cada proyecto.
T9 Presentar el acumulado de cada corte en el periodo de fecha seleccionado, e identificar los rangos de producción en donde los parámetros observados se encuentran dentro del rango normal esperado.
T10. Comparar la relación entre los múltiples parámetros de producción para determinar causa y efectos que explique el comportamiento de la producción esperada vs la real.

##How

### Dashboard de Desempeño

### Valor ganado

Las marcas utilizadas son las líneas con posición horizontal y vertical, las cuales poseen el canal del color para identificar el EV, PV y AC.

T1, T2 y T3: Para esta tarea se usa un multiChar Line en donde el eje x representa las fechas con intervalos de periodos de corte de la empresa (Semanas y Meses), en el eje y se representa el costo del Valor Planeado, Valor ganado y Costo Actual, para estas categorias se usa el canal hue para identificarlas entre si.