# CONFIGURADOR DE ARMARIOS LEROY

Guía de instalación y uso del configurador de armarios de leroy de Arjomy

## ÍNDICE

- [Ubicaciones del código](#ubicaciones-del-código)
  - ***[Ubicaciones de desarrollo - GitHub](#ubicaciones-de-desarrollo---github)***
  - ***[Ubicaciones de desarrollo - Raiola Networks](#ubicaciones-de-desarrollo---raiola-networks)***
  - ***[Ubicaciones de copia de seguridad - Copia en servidor](#ubicaciones-de-copia-de-seguridad---copia-en-servidor)***
- [Instalación y puesta en marcha](#instalación-y-puesta-en-marcha)
- [Composición del proyecto](#composición-del-proyecto)
- [Base de datos](#base-de-datos)
  - ***[Los armarios](#los-armarios)***
  - ***[Los frentes](#los-frentes)***
  - ***[Los interiores](#los-interiores)***
  - ***[Los extras](#los-extras)***
  - ***[Otros](#otros)***

## Ubicaciones del código

El código se encuentra en 3 ubicaciones distinas, de las cuales 2 son para el desarrollo del proyecto y 1 como copia de seguridad:

### Ubicaciones de desarrollo - GitHub

En esta ubicación se encuentra el código del proyecto, siendo preferible para el desarrollo trabajar principalmente sobre este repositorio, una vez que los cambios estén terminados y subidos, el proyecto se sube a las otras ubicaciones, el repositorio se encuentra en el GitHub de **desarrolloit@a3com.es** con el nombre de **configurador-leroy**

### Ubicaciones de desarrollo - Raiola Networks

En esta ubicación se encuentra el configurador para pruebas, este es exclusivo para AAG a la hora de probar producción antes de subir cualquier cambio al dominio original, la url es la siguiente [https://leroy.a3comunicacion.com/](https://leroy.a3comunicacion.com/).

### Ubicaciones de copia de seguridad - Copia en servidor

ESta última ubicación sirve de copia de seguridad para cualquier error grave del configurador, se encuentra en el servidor de A3COM, su ruta es la siguiente: `\\A3-di-0001\a3com\06_PROYECTOS\00_CLIENTES\1014_ARJOMY\04_WEB\27522 - Configurador y web\COPIA SEGURIDAD`

Cada vez que se realice una actualización, se suba a producción y quede validada por Jose de Arjomy, se debe de subir una copia con todos los cambios apuntando la fecha actual de la copia a este servidor como medida de seguridad y control de versiones, el nombre de la copia debe de ser configurador-leroy-dd-mm-yyyy.zip dónde `dd = día` - `m = mes` - `yyyy = año`

## Instalación y puesta en marcha

Para poder trabajar con el proyecto se requieren las siguientes tecnologías:

- Laragon con una versión de **PHP 7.x.x** siendo el motor que renderiza la web y ejecuta las tareas de servidor del configurador.
- MySQL 8.0.x siendo la base de datos y corazón del configurador.
- Git siendo la comunicación directa con GitHub para descargar y subir el proyecto.
- VSCode siendo el editor de programación dónde se controlará el versionado de los archivos y edición de código.

Para bajarse el proyecto en una terminal y habiendose autenticado con Git, se ejecuta lo siguiente:

```cmd
git clone https://github.com/DesarrolloIT-A3com/configurador-leroy.git
```

Esto trae el proyecto de GitHub, solo la parte del código, para traerse las imágenes, ubicadas en `www/img/` hay que ubicarse en el servidor de Raiola o de Producción, bajarse un .zip de las imágenes y ubicarlas en la carpeta mencionada.

La base de datos hayq ue traerla desde Raiola Networks (servidor de priuebas) o desde Hostalia (servidor de proeucción), se recomienda Raiola Networks, se encuentra en **a3comunicacion.com** siendo que la base de datos tiene el nombre de **qxvzozyw_arjomy_leroy** PhpMyAdmin permite realizar un export completo de la base de datos, pudiendo importarlo a un PhpMyADmin local, o ejecutando una serie de comandos en una terminal de MySQL Command Line:

```sql
CREATE DATABASE qxvzozyw_arjomy_leroy;
USE qxvzozyw_arjomy_leroy;
SOURCE <ruta_absoluta_archivo.sql>
```

Por último se configura la conexión a la base de datos, siendo que en el archivo `/etc/conf.php` hay que colocar los sighuientes parámetros:

```php
define("SERVER","localhost");
define("USER","<usuario_bbdd>");
define("PASS","<pass_bbdd>");
define("DB","qxvzozyw_arjomy_leroy");
```

Por último Laragon permite definir un dominio .test local que se asocia a 127.0.0.1, por lo que en Windows hay que editar el archivo `C:\Windows\System32\drivers\etc\hosts` estableciendo que `127.0.0.1   <nombre_carpeta.test>`, esto hace que al acceder al dominio local establecido, el configurador cargue correctamente por Laragon.

*Todo lo que va dentro de los signos <> son variables que el usuario debe de colocar según su sistema*

## Composición del proyecto

El proyecto se compone de un super archivo .js llamado `general.js` ubicado en `www/js`, el cual se encarga de toda la lógica web y comunicación ajax con el servidor .php, este archivo es muy importante para poder actualizar los estados de los precios y materiales esogidos, siendo que las actualizaciones que estén fuera de consultas a base de datos o cambios de valores dinámicos pertenecen a este archivo.

El resto de archivos son pequeños scripts de PHP en los que se definen funciones del configurador, los más importantes se encuentran en `/include/secciones/nuevo_proyecto` los cuales se encargan de la configuración de productos.

Por último existe una carpeta ubicada en `/includer/proyectos` llamada **functions** la cual se encarga de la generación de PDF al visualizar un proyecto.

Esta composición permite identificar correctamente los archivos .php que participan en uno o más procesos de configuración, ya que, este configurador es grande y una modificación del código puede desempeñar errores en otra parte del código. Siendo que cada proceso tiene uno o más archivos .php asociados los cuales se encargan de comunicarse con la base de datos y cálculo de precio. Cómo estos archivos son estáticos, se comunican mediante funciones ajax en `general.js` los cuales arrastran variables como precios, materiales, colores, que los ficheros .php no recuerdan, por lo que es muy importante comprobar la comunicación .php-.js y viceversa a la hora de corregir un error.

## Base de datos

La base de datos se compone de 61 tablas de las cuales existen muy pocas relaciones.

Esta base de datos es compleja, por lo que hay que entender cuales son las tablas más importantes y su composición para poder atacarla en caso de que sea necesario.

### Los armarios

Los armarios se componen de una Serie-Acabado-Color, cada uno tiene su tabla correspondiente, siendo que los 3 se relacioan entre sí a partir de sus id (sin clave foranea), siendo que la única tabla con relaciones entre ambas es **colores_tipo** el cual es sumamente importante para identificar que acabado y colores participan en cada serie.

### Los frentes

Los frentes hacen referencia a las puertas de los armarios, estos se filtran por medidas, acabados y serie escogidos, su tabla principal es disenos, siendo que se encuentran los frentes disponibles, los frentes contienen diseños y terminaciones, los cuales hacen referencia a subtipos de frentes, por ejemplo, está el frente japonés, con su terminación todo tablón, el cual contiene 5 diseños, todo esto se almacena en una tabla compleja llamada `series_acabados_disenos_terminaciones` esta tabla guarda todas las combinaciones de frentes sin que se mezclen entre ellos.

Cada combinación tiene zonas, las cuales pueden mezclar acabados y colores, estas combinaciones se mezclan con la tabla `puertas_zonas` la cual contiene el id del diseño escogido, la zona afectada y el acabado + color que se selecciona.

Por último para seleccionar el precio se utiliza precios_c1, el cual contiene el id de `series_acabados_disenos_terminaciones` las medidas aproximadas del frente y el precio a escoger.

### Los interiores

Los interiores comprenden el interior del armario, el cual puede venir sin interior, solo el interior del armario, o combinado con el frente, estos se guardan en interiores, y de manera parecida a los frentes, el precio de los interiores se calcula con `interiores_c1`, en los que solo se recoje la serie y la medida del interior seleccionada.

A diferencia de los frentes, los interiores pueden tener cajoneras y accesorios, que se seleccionan según el interior escogido, lo más importante son las cajoneras, siendo que el número de cajones varía según la medida seleccionada, y lo más importante, se dividen en dos gamas, basic y premium, esto se puede consultar en `interiores_cajoneras`, la variable que decide si la gama es premium o basic es a través del campo `con_freno`.

### Los extras

Los extras son seleccionables que permiten recalcular el precio y añadir complementos o servicios al armari, estos extras se reparten en varias tablas, siendo la principal `extras`, el resto de tablas hacen referencia a complementos especiales o servicios, siendo las tablas `fijos`,`costados`, `albanileria` y `desmontajes_`, todo son precios en base de datos por lo que para actualizarlos solo hay que tocar estas tablas.

### Otros

La configuración puede activar ciertas tablas, entre ellas destacan los montajes, los cuales dependiendo del número de frentes e interiores se escoge un valor u otro, además, existen acabados y colores que activan ciertos pluses, entre ellos están el `Crean Stone`, `Grey Stone` y `Blanco RAL 9010` estos extras estçan hardcodeados en el código afectando a general.js y varios archivos .php siendo el calculo de frentes, interiores y recalcular precio.