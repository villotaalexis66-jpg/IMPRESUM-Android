IMPRESUM PARA ANDROID - PROYECTO FUENTE

Este paquete es un proyecto Android Studio que integra el archivo IMPRESUM_CELULAR.html en una aplicación WebView.

COMO GENERAR EL APK:
1. Instala Android Studio en una computadora.
2. Descomprime IMPRESUM_Android.zip.
3. En Android Studio selecciona Open y abre la carpeta IMPRESUM_Android.
4. Espera a que Gradle termine la sincronización. Se requiere conexión a Internet para descargar dependencias.
5. Selecciona Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio generará el APK en app/build/outputs/apk/debug/app-debug.apk.
7. Copia ese APK al teléfono Android e instálalo. Si Android lo solicita, autoriza instalar aplicaciones desde esa fuente.

FUNCIONES Y LIMITACIONES:
- Se integra el HTML actual de IMPRESUM, incluyendo almacenamiento local, carga de inventario y restauración/exportación JSON.
- La selección de archivos se abre desde Android.
- Las órdenes abiertas en ventana nueva se muestran en un panel con botón de impresión.
- La librería XLSX del HTML se carga desde jsDelivr, por lo que la importación de Excel requiere Internet.
- Los datos se guardan localmente en cada teléfono. Este paquete NO incluye sincronización en la nube ni usuarios/contraseñas compartidos. Para sincronizar los dos teléfonos hace falta implementar y configurar un backend y autenticación.
- No incluye firma digital ni publicación en Google Play.

Identificador Android: com.impresum.app
Versión: 1.0
Android mínimo: 7.0 (API 24)
