#Porttare-frontend

##Build apk in android platform

* Instalar java 
* [Configurar el path de $JAVA_HOME] (http://es.wikihow.com/configurar-tu-ruta-Java_Home-en-Ubuntu) :
    * Agregar al final del archivo .bashrc del directorio home las siguientes líneas:
`JAVA_HOME=/usr/lib/jvm/dir_java/bin`
`export JAVA_HOME`
`PATH=$PATH:$JAVA_HOME`
`export PATH`
    * Comprobar que la configuración es correcta: al ejecutar en el terminal el comando `echo $JAVA_HOME`, deberá aparecer la ruta que se configuro en el paso anterior.
* Instalar android-sdk: 
    * Descargar la última version de android wget http://dl.google.com/android/android-sdk_r24.2-linux.tgz 
    * Descomprimir el archivo tar -xvf android-sdk_r24.2-linux.tgz
* [Configurar el path de $ANDROID_HOME] (http://spring.io/guides/gs/android/):
    * Agregar al final del archivo .bashrc del directorio home las siguientes líneas:
`export ANDROID_HOME=/<installation location>/android-sdk-linux`
`export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools`
    * Comprobar que la configuración es correcta: escribir en el terminal el comando `echo $ANDROID_HOME`, deberá aparecer la ruta que se configuro en el paso anterior y abrir el Android Sdk Manager al ejecutar el comando`android` .
* [Configurar Android Sdk Manager] (http://spring.io/guides/gs/android/)
    * Abrir el Android Sdk Manager al ingresar el comando `android` en la consola.
    * Seleccionar las opciones tools, extras y los último apis dentro del Android SDK Manager y dar clic en Install packages.
* Ubicarse dentro del directorio del proyecto y agregar la plataforma de android con el comando `grunt platform:add:android`
* Configurar el environment: cambiar `ngconstant:development` a `ngconstant:staging` en la tarea init del archivo Gruntfile.js
* Ejecutar `npm install`
* Ejecutar `grunt build:android`

