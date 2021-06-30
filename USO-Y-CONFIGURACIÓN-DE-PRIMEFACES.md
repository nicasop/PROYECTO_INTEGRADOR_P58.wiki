# * Editing USO Y CONFIGURACIÓN DE PRIMEFACES
1. Descargar la librería Primefaces del sitio oficial primefaces.org. Buscar la pestaña Download. Seleccionar la versión de Primefaces que se encuentra en Community Downloads

![1](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/1.png)

2. En Eclipse crear un proyecto web dinámico, seleccionamos como servidor web Wildfly y creamos el archivo
de configuración web.xml. Añadimos al proyecto los facet



3. Colocar el archivo primefaces-8.0 en la carpeta WebContent/WEB-INF/lib, desde el explorador de Windows.

![2](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/2.png)

4. Para configurar el proyecto de tal manera que use la librería de Primefaces, se debe primero añadir la librería. Para esto es necesario dar clic derecho en el proyecto luego dirigirse a Build Path/ Configure Build Path.

![3](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/3.png)


5. Escoger en Java Build Path la pestaña Libraries y luego Add External JARs. Buscar la ubicación de la librería que se encuentra en el proyecto actual/WebContent/WEB-INF/lib. Seleccionar la librería de Primefaces.

![4](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/4.png)

6. Luego es necesario configurar Deployment Assembly, de forma que el proyecto usé la librería cada vez que el proyecto se despliegue en el servidor web.
     Sobre el proyecto se da clic derecho y se escoge Properties/Deployment Assembly/ Add. Se escoge Java Build Path Entries, en la siguiente pantalla se selecciona la librería de Primefaces.

![5](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/7.png)

![6](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/8.png)

7.  Al finalizar la configuración el proyecto debe mostrar la librería añadida.

![7](https://github.com/nicasop/PROYECTO_INTEGRADOR_P58/blob/main/documentacion/Sistemas%20de%20Informaci%C3%B3n/Primefaces/9.png)

8. Para usar primefaces se debe incluir el espacio de nombre. Este código se debe colocar en todas las páginas JSF que van a usar Primefaces