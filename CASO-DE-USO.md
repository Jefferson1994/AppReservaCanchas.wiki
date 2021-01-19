
***

![CasosUso](https://user-images.githubusercontent.com/23673408/105099028-fe107980-5a78-11eb-820c-d2354f1f75dc.JPG)

                                    Diagrama de casos de uso 
## MINISESPECIFICACIONES

| Id Nombre | CU-01 Consulta Parqueo |
|------:|:-----------|
| Creado Por | Cristian Apolo,Jefferson Sarango|
| Fecha | 12/12/2019 |
| Actor Principal | Usuario |
| Descripción | El usuario podrá consultar los parqueaderos disponibles que estén más cercanos a su ubicación en donde podrá visualizar el estado del parqueadero que puede ser libre o ocupado como otros datos como  nombre de la empresa y los servicios adicionales que ofrece además del precio mínimo que cobra el parqueadero ya sea por horas o por fracción  y la dirección exacta del lugar donde está ubicado  |
| Disparador | El usuario quiere consultar los parqueaderos más cercanos a su ubicación. |
| Precondiciones | 1.Estar dentro de la plataforma web de usuario |
| Postcondiciones |1. El usuario podrá elegir entre distintas alternativas de locales que ofrecen el servicio de parqueaderos |
| Flujo normal | Consultar  Parqueadero|
||1.debe de estar activado la ubicación del dispositivo|
||2.El usuario visualizará en el mapa su ubicación|
||2.El sistema presenta una opción de buscar parqueaderos disponibles |
||3.el sistema calcula los parqueaderos más cercanos en un rango de 5 km|
||4.el sistema presenta los parqueaderos más cercanos|
||5.el usuario puede visualizar cada uno de los parqueaderos|
||6.al elegir un parqueadero se le presenta dirección,nombre dela empresa, espacios disponibles(ocupado,libre),servicios  adicionales,valores mínimos(hora,fracción)|
||7.el usuario solo podrá visualizar|
| Flujos alternos | 1.al no permitir la ubicación del dispositivos se le presentaran todas las empresas que están registradas en el sistema |
| Excepciones | 1.El sistema alertara al usuario para que active su ubicación |
| Prioridad | Alta |
| Suposiciones | Se supone que los datos proporcionados por las empresas de parqueo son reales, datos como numero de plazas disponibles y estados de la plaza para aparcara(Libre/Ocupado) |
