**Acceder a la ruta de los proyectos de UnrealEngine**
* d:
* cd "ruta/hasta/proyectos/unreal_engine"
* md "nombre proyecto" (opcional)
***
**Clonar el proyecto base de github y establecerte con tu user y mail**
* cd "nombre proyecto" (si ha sido creado antes)
* git clone https://github.com/eaguirrezaba001/SuperMario3D.git
***
**Establecer tu user y email**
* git config --global user.name tu_user
* git config --global user.email tu_mail
***
**Crear tu propia rama para no liarla a los demas**
* cd SuperMario3D
* git branch nombre_rama
* git checkout nombre_rama
***
> ANTES DE CONTINUAR... Si ya tienes cambios hechos, copia la carpeta "Content" de tu proyecto a este proyecto
***
**Necesario para hacer los commits a tu rama**
* git remote add origin https://github.com/eaguirrezaba001/SuperMario3D.git
* git remote -v
* git push --set-upstream origin nombre_rama

