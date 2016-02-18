**Pre-requisitos:**

- Tener nodejs y npm instalados para añadir módulos

**sudo apt-get install nodejs**

**sudo apt-get install npm**


- tener cordova, ionic, bower y gulp instalados globalmente:

**sudo npm install -g cordova**

**sudo npm install -g ionic@'17.1.1'**

**sudo npm install -g bower**

**sudo npm install -g gulp**



**Para instalar y ejecutar la aplicación en modo desarrollo en un pc:**

- clonar este repositorio en la ubicación deseada
- luego, parado en la raíz del directorio del repositorio clonado:

**npm install (en caso de problema de permisos ejecutar con sudo)**

**bower install**

**gulp --build**

**ionic serve**


Para crear una versión para android:

**cordova platform add android@4.1.1**

**cordova plugin add cordova-plugin-whitelist**

**cordova plugin add cordova-plugin-geolocation**

**cordova plugin add cordova-plugin-camera**

**cordova plugin add cordova-plugin-crosswalk-webview@1.2.0**

**ionic build android**