**esto es para llegar a donde estan los poyectos de unreal y creamos una carpeta para meter el proyecto "carpeta"**

* d:
* cd Usuarios
* cd Alumno
* cd Documentos
* cd "Unreal Projects"
* md "carpeta"

**"clonar el proyecto desde github y establecerte con tu user y mail"**

* cd "nombre proyecto"
* git clone https://github.com/eaguirrezaba001/SuperMario3D.git
* git config --global user.name "tu user"
* git config --global user.email "tu mail"

**"para crear tu propia rama y no liarnosla a los demas"**

* cd SuperMario3D
* git branch abeltran
* git checkout abeltran

**"esto es para hacer los commits a tu rama"**

* git remote add origin https://github.com/eaguirrezaba001/SuperMario3D.git
* git remote -v
* git push --set-upstream origin abeltran

