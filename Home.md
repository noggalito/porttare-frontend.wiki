#Porttare-frontend

##Build apk in android platform

* Instalar java y configurar el path de $JAVA_HOME.
* Instalar android-sdk y configurar el path de $ANDROID_HOME apuntando a los directorios de platform-tools, tools y build-tools.
* Instalar tools, extras y apis a través del Android SDK Manager.
* Ubicarse dentro del directorio del proyecto y agregar la plataforma de android con el comando `grunt platform:add:android`
* Configurar el environment: cambiar `ngconstant:development` a `ngconstant:staging` en la tarea init del archivo Gruntfile.js
* Agregar el plugin [cordova-plugin-whitelist] (https://www.npmjs.com/package/cordova-plugin-whitelist) manualmente: en el archivo package.json dentro de cordovaPlugins se debe agregar:
`{
       "locator": "https://github.com/apache/cordova-plugin-whitelist.git",
       "id": "cordova-plugin-whitelist"
  }`
* Configurar [la lista blanca de contenido externo a la aplicación](https://www.npmjs.com/package/cordova-plugin-whitelist): dentro del archivo config-xml agregar `<access origin="*" />
    <allow-navigation href="*" /> <allow-intent href="*" />`
* Ejecutar `npm install`
* Ejecutar `grunt build:android`

