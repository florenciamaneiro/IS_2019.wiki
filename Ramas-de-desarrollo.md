# Ramas para desarrollo
A modo de mantener el código organizado, y facilitar las tareas de integración de las distintas ramas, cada Jira deberá tener asociado su correspondiente branch en git del tipo que corresponda:
## features
Cada nueva funcionalidad (jira del sprint) se debe realizar en una rama nueva, específica para esa funcionalidad. Estas se deben sacar de develop. Una vez que la funcionalidad esté desarrollada, se hace un merge de la rama sobre develop, donde se integrará con las demás funcionalidades.
(Por cada jira del sprint se deberá crear un branch del estilo feature/keyJIRA)
## hotfix
Son bugs que surgen en producción, por lo que se deben arreglar y publicar de forma urgente. Es por ello, que son ramas sacadas de master. Una vez corregido el error, se debe hacer un merge de la rama sobre master. Al final, para que no quede desactualizada, se debe realizar el merge de master sobre develop y release.
(Por cada jira del tipo hotfix para producción se deberá crear un branch del estilo hotfix/keyJIRA)
## fix
Son bugs que surgen en la rama de release, por lo que se deben arreglar y publicar previo a la liberación de esa versión. Estas ramas se originan de la rama de release. Una vez corregido el error, se debe hacer un merge de la rama sobre realese. Al final, para que no quede desactualizada, se debe realizar el merge de release sobre develop.
(Por cada jira del tipo fix de la rama release vigente se deberá crear un branch del estilo fix/keyJIRA)

![](https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwiwuNe_9L3lAhV4ErkGHVzqArMQjRx6BAgBEAQ&url=https%3A%2F%2Fwww.allinmobile.co%2Fknow-how%2Fgit-basic-hygiene-of-working-with-repository%2F&psig=AOvVaw1mjiSZwr8L72hS5JwAWQkt&ust=1572316042795907)