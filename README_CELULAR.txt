COMPILAR IMPRESUM APK USANDO SOLO EL CELULAR (GitHub Actions)

Este proyecto incluye .github/workflows/build-apk.yml para compilar el APK en la nube.

PASOS:
1. En el celular abre https://github.com/ y crea una cuenta o inicia sesión.
2. Crea un repositorio nuevo llamado IMPRESUM-Android. Puedes dejarlo privado.
3. Descomprime este ZIP en el celular.
4. Sube TODOS los archivos y carpetas que están DENTRO de IMPRESUM_Android al repositorio, conservando la estructura. Es importante que .github/workflows/build-apk.yml quede en la raíz del repositorio, al mismo nivel que app/, build.gradle y settings.gradle.
5. Abre la pestaña Actions del repositorio. Si GitHub pide habilitar Actions, acepta.
6. Selecciona “Build IMPRESUM APK” y pulsa “Run workflow”. Si se inicia automáticamente al subir los archivos, espera a que termine y no necesitas repetirlo.
7. Cuando aparezca una ejecución verde, ábrela. En Artifacts descarga “IMPRESUM-APK”.
8. Descomprime el archivo de artifact descargado; dentro estará app-debug.apk.
9. Toca app-debug.apk para instalarlo. Si Android lo solicita, permite instalar aplicaciones desde Chrome o Archivos.

NOTAS:
- El APK debug sirve para instalar manualmente y probar en Android.
- El HTML y los datos locales quedan dentro de la aplicación. Los datos no se sincronizan entre celulares.
- Antes de instalar en el segundo teléfono, exporta una copia JSON desde el primero si necesitas trasladar registros. La sincronización en nube requiere backend y autenticación aparte.
