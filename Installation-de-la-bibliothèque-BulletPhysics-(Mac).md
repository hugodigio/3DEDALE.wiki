A partir du lien du github de la librairie : https://github.com/bulletphysics/bullet3 , les différentes démarches pour chaque OS sont expliquées.
## Ci-dessous la technique utilisée pour Mac et le Makefile correspondant.

> git clone https://github.com/bulletphysics/bullet3

> cd build3
> ./premake4_osx --double --enable_pybullet gmake

> cd gmake	
> make
### Vous disposerez donc des librairies dans 
 Au choix aussi : 
> sudo make install

### Attention vous devez faire appel à ces fichiers dans vos programmes : (ils se trouvent dans le dossier src)
- btBulletCollisionCommon.h
- btBulletDynamicsCommon.h

## Makefile
	INCLUDE = -I ./CHEMIN/bullet3/src/
	
	LIBS1 = -L ./CHEMIN/bullet3/gmake/src/BulletDynamics -lBulletDynamics
	LIBS2 = -L ./CHEMIN/bullet3/gmake/src/BulletCollision/ -lBulletCollision
	LIBS3 = -L ./CHEMIN/bullet3/gmake/src/LinearMath/ -lLinearMath
