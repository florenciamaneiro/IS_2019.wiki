# Cambios al código fuente
Conforme al avance del proyecto, los artefactos evolucionan incrementalmente hasta cumplir plenamente con sus requerimientos. Cada uno de los incrementos implica un cambio de estado del artefacto; y una versión representa uno de esos estados relevantes. Una versión constituye una “foto” (un momento estático) de las configuraciones y el código fuente en un instante determinado de su desarrollo.

Todo incremento en el sistema que constituya una versión debe ser discriminado claramente, por lo cual todas las versiones son identificadas con un número único de versión. 

## Numeración de Versiones

A continuación se realiza una recomendación de la utilización para versionado

"<version> ::= <mayor>.<minor>.<fix>[-<qualifier>]"

"<mayor>::= {<digit>}"

"<minor>::= {<digit>}"

"<fix>::= {<digit>}"

"<qualifier>::= SNAPSHOT | M{<digit>} | RC{<digit>}"


### mayor

Numerador de versión de modificaciones mayores. Cambia cuando se realiza una modificación importante a la aplicación o con problemas de compatibilidad hacia atrás o corresponde a cambios la reingeniería de la aplicación (cambios tecnológicos de base).

La primera versión de una aplicación será la 1.0.0. En el caso de RUS, se deberá determinar por ejemplo que la primera versión nomenclada con el presente esquema será el de 8.11.0


### minor

Numerador de versión de modificaciones menores. Cambia cuando se introduce una nueva funcionalidad que no impacta de manera significativa o cuando se agrega un grupo nuevo de funcionalidades pequeñas (sprint).


### fix

Este numerador cambia cuando una nueva versión del mismo producto con fixes es liberada. Normalmente se utiliza para arreglo de bugs en entornos productivos.


### qualifier

Calificadores utilizados para indicar el tipo de versión en el que se está trabajando o se está liberando. Los valores posibles serán:

• Sin calificador: se considera un release Productivo listo para el pase a producción.

• SNAPSHOT: utilizado para indicar que el código pertenece a una versión en desarrollo.

• M<nroIncremental>: indica el release de un milestone. Un milestone contiene una cantidad parcial de funcionalidades finalizadas respecto a las funcionalidades totales planificadas para la versión. También puede considerarse un milestone la primera versión con todas las funcionalidades finalizadas antes de su primer ciclo de testing.

• RC<nroIncremental>: indica un release candidate. Contiene el total de las funcionalidades

planificadas para la versión con al menos 1 ciclo de testing. Estas versiones deberían ser las

candidatas a pasar a producción salvo que un bug mayor sea encontrado.



**Ejemplos:**

8.10.0

Versión productiva

8.11.0-SNAPSHOT

Versión inicial de desarrollo de una aplicación.

8.11.0-M1

Milestone nro 1: Contiene alguna de las funcionalidades comprometidas para la versión 8.11.0

8.11.0-M2

Milestone nro 2: Contiene una mayor cantidad de funcionalidades finalizadas y fixes que el M1.

8.11.0-RC1

Release candidate 1: Esta versión contiene todas las funcionalidades a desarrollar finalizadas y se le ha aplicado al menos 1 ciclo de testing.

8.11.0

Release productivo inicial (último RC que pasó exitosamente los test).

8.12.0-SNAPSHOT

Versión de desarrollo de una nueva versión de la aplicación.

8.11.1

Release productivo con hotfixes sobre la versión 8.11.0

8.12.0

Release productivo que contiene nuevas funcionalidades sobre la versión 8.11.0




