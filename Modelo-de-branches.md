# Modelo de Branches
## Ramas de integración
Cada desarrollador o equipo de desarrollo puede hacer uso de Git de la forma que le parezca conveniente. Sin embargo tras algunas iteraciones sobre el modelo decidimos diseñarlo de la siguiente manera:

### master
Es la rama principal. Contiene el repositorio que se encuentra publicado en producción, por lo que debe estar siempre estable. 

### preprod
Esta rama será copia principal de la rama de master. Contiene el repositorio que se encuentra publicado en producción sumado a los desarrollos que se desean impactar derecho a producción pero que necesitan y deben tener una prueba de entorno en ambiente UAT. 

### develop
Es una rama originada a partir de master. Es la rama de integración, todas las nuevas funcionalidades se deben integrar en esta rama.  Una vez culminado el período de construcción del sprint, y a efectos de empezar las etapas de pruebas, esta rama originará una nueva rama de release.
(Hoy en svn, este código se encuentra en la rama que denominamos trunk)

### release
Se originan a partir de la rama develop. Se incorporan a master y develop. Esta rama se utiliza para preparar el siguiente código en producción. Se hacen los últimos ajustes y se corrigen los últimos bugs antes de pasar el código a producción incorporándolo a la rama master para ello.
(Hoy en svn, este código se encuentra en la rama que denominamos RC-xxx)