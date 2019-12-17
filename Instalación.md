**Para instalar y ejecutar la aplicación en modo desarrollo en un pc:**

- clonar este repositorio en la ubicación deseada
- luego, parado en la raíz del directorio del repositorio clonado:
*Verificar paquetes necesarios (dependencias)*
**Ubuntu 16.04**
sudo apt-get install node-gyp

*Instalación común*
**npm install** (en caso de problema de permisos ejecutar con **sudo**)

**bower install**

Agregados luego (no incluídos en el .bower)

**bower install pouchdb**

**bower install pouchdb-collate**

**bower install ionic-cache-src**

Usamos gulp

**gulp --build**

Corremos ionic local para probarlo

**ionic serve**
