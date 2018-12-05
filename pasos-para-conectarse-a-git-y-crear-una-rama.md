**esto es para llegar a donde estan los poyectos de unreal y creamos una carpeta para meter el proyecto "carpeta"**

* d:
* cd "ruta/hasta/proyectos/unreal_engine"
* md "nombre proyecto" (opcional)

**"clonar el proyecto desde github y establecerte con tu user y mail"**

* cd "nombre proyecto" (si ha sido creado antes)
* git clone https://github.com/eaguirrezaba001/SuperMario3D.git
* git config --global user.name tu_user
* git config --global user.email tu_mail

**"para crear tu propia rama y no liarnosla a los demas"**

* cd SuperMario3D
* git branch nombre_rama
* git checkout nombre_rama

**"esto es para hacer los commits a tu rama"**

* git remote add origin https://github.com/eaguirrezaba001/SuperMario3D.git
* git remote -v
* git push --set-upstream origin nombre_rama

