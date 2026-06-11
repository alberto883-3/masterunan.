# masterunan

## Comandos de Git Utilizados en el Trabajo Final

### 1. Repositorio masterunan
git clone <URL_DE_TU_REPOSITORIO>

### 2. README y Commit inicial
touch README.md
git add README.md
git commit -m "commit inicial"
git push origin master

### 3. Ignorar archivos
echo "privado.txt" > .gitignore
echo "/privada" >> .gitignore
git add .
git commit -m "añadido fichero.gitignore"

### 4. Añadir fichero 1.txt y Crear el tag v0.1
git add 1.txt
git commit -m "Añadir fichero 1.txt"
git tag v0.1
git push --tag origin master

### 5. Crear una rama v0.2 y añadir fichero 2.txt
git branch v0.2
git checkout v0.2
git add 2.txt
git commit -m "Añadir un fichero 2.txt en la rama v0.2"
git push origin v0.2

### 6. Merge directo
git checkout master
git merge v0.2

### 7. Merge con conflicto
# (Modificar 1.txt en master)
git add 1.txt
git commit -m "Hola en master"

git checkout v0.2
# (Modificar 1.txt en v0.2)
git add 1.txt
git commit -m "Adios en v0.2"

git checkout master
git merge v0.2

### 8. Listado de ramas
git branch --merged
git branch --no-merged

### 9. Arreglar conflicto
nano 1.txt
git add .
git commit -m "arreglado merge en 1.txt"

### 10. Borrar rama y Listado de cambios
git tag v0.2
git branch -d v0.2
git config --global alias.list 'log --oneline --decorate --graph --all'
git list