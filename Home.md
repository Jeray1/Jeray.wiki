# Sintaxis Wiki 

En esta wiki recopilaremos información sobre la sintaxis utilizada en git, Se utilizara como guía a la hora de creación y utilización de ficheros basados en git.

## Comandos Git

### Init

Este comando sirve para iniciar el repositorio. **IMPORTANTE** Debe ser el primer comando en utilizarse.

git init

### Status

este comando sirve para ver los archivos incluidos para el commit, y ver el estado del repositorio git en este instante

git status

### Add

el comando add, sirve para añadir archivos para después hacer el commit, con el añades la referencia al commit

git Add  "Nombre archivo" | * para añadir todos los ficheros.

### Commit

El comando commit se utiliza para crear un punto de guardado del repositorio que estas utilizando, los archivos añadidos previamente serán guardados en la memoria.

Git commit -m "nombre del commit"  este comando guarda los cambios de los archivos ya añadidos con add.
Git commit -am "nombre del commit" este comando añade los archuivos y luego los guarda.
git commit --amend con este comando cambias el nombre del ultimo commit.

### Log

Este comando te permite ver el historial de los commits realizados

git log muestra los logs con toda su informacion.
git log --oneline muestra los logs resumidos en 1 linea

### Branch 

con este comando puedes crear ramas en el repositorio, para trabajar de manera mas ordenada entre varios usuarios.

Git Branch "nombre de la rama"

### Checkout

con este comando cambiamos de rama

git Checkout "nombre de la rama"

### Remote
### pull
### push
### remove




