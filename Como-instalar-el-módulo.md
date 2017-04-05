### Instalación mediante FTP

En tu FTP abre el proyecto donde quieres instalar el módulo y sigue los siguientes pasos:

1.- En la ruta de tu proyecto **app/code/local** copia la carpeta del módulo llamada **Lrg** que se encuentra en la misma ruta en el módulo.

2.- En la ruta de tu proyecto **app/design/frontend/base/default/template** copia la carpeta del módulo llamada **customerreviews** que se encuentra en la misma ruta en el módulo.

3.- En la ruta de tu proyecto **app/design/frontend/base/default/layout** copia el fichero XML del módulo llamado **customerreviews.xml** que se encuentra en la misma ruta en el módulo.

4.- En la ruta de tu proyecto **app/design/adminhtml/default/default/template** copia la carpeta del módulo llamada **customerreviews** que se encuentra en la misma ruta en el módulo.

5.- En la ruta de tu proyecto **app/design/adminhtml/default/default/layout** copia el fichero XML del módulo llamado **customerreviews.xml** que se encuentra en la misma ruta en el módulo.

6.- En la ruta de tu proyecto **app/etc/modules** copia el fichero XML del módulo llamado **Lrg_Customerreviews.xml** que se encuentra en la misma ruta en el módulo.

7.- En la ruta de tu proyecto **app/locale/en_US/template/email** copia el fichero html del módulo llamado **lrg_reminderreview.html** que se encuentra en la misma ruta en el módulo.

8.- En la ruta de tu proyecto **skin/frontend/base/default/css/** copia la carpeta del módulo llamada **lrg** que se encuentra en la misma ruta en el módulo.

### Instalación mediante modgit

1.- En la ruta root del proyecto ejecutamos **modgit add customerreviews https://github.com/lrivasg/Customer-Reviews.git**

### Limpiar Caché

Es muy importante que después de instalarlo limpies la caché de tu sitio para que el módulo funcione, para ello sigue estos pasos:

1.- Desde el admin de tu sitio en el menú superior ve a **System > Cache Management**

2.- Una vez dentro presiona el botón **"Flush Magento Cache"**
