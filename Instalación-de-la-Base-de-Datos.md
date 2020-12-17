## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación de MySQL.](#install-mysql)
    * [Instalación de MySQL en Windows.](#install-mysql-windows)
    * [Instalación de MySQL en MacOS.](#install-mysql-macos)
    * [Instalación de MySQL en Linux.](#install-mysql-linux)
3. [Descarga de `dump.sql`.](#download-dump)
4. [Instalación de la Base de Datos.](#install-database)
    * [Instalación de la Base de Datos en Windows.](#install-database-windows)
    * [Instalación de la Base de Datos en MacOS/Linux.](#install-database-macos-linux)
5. [Conectándose a la Base de Datos.](#connecting-database)

## <a id="intro"></a>Introducción.
El presente documente describe la serie de pasos que un usuario debe seguir a fin de instalar la Base de Datos pública, libre de costos y de código libre que proporciona el equipo de Béisbol Analítica. 

## <a id="install-mysql"></a>Instalación de MySQL 8.

MySQL es un sistema o aplicación de administración de bases de datos. La condición de código abierto de MySQL, que hace que su utilización sea gratuita e incluso se pueda modificar con total libertad, pudiendo descargar su código fuente. Esto ha convertido a MySQL una de las herramientas más utilizadas por los programadores orientados a Internet y Bases de Datos.

Para instalar la Bases de Datos Pública es necesario descargar e instalar la version 8 de MySQL. Sigue las instrucciones en el apartado de tu Sistema Operativo para llevar acabo la instalación:

### <a id="install-mysql-windows"></a>Instalación de MySQL 8 en Windows.

Para realizar la instalación de MySQL 8 en Windows, sigue los pasos que se explican en el siguiente video realizado por [Felipe Ramirez](https://www.youtube.com/channel/UC_5nEYW10TwzuQk_Vg75wbw):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/g3UXnJUtnnA/0.jpg)](https://www.youtube.com/watch?v=g3UXnJUtnnA)

### <a id="install-mysql-macos"></a>Instalación de MySQL 8 en MacOS.

Para realizar la instalación de MySQL 8 en MacOS, sigue los pasos que se explican en el siguiente video realizado por [Andrės Cruz](https://www.youtube.com/channel/UCx2k2IT5x9j5MRXhMrlL96A):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/MapTLPBiP-M/0.jpg)](https://www.youtube.com/watch?v=MapTLPBiP-M)

### <a id="install-mysql-linux"></a>Instalación de MySQL 8 Linux.
Para realizar la instalación de MySQL 8 en MacOS, sigue los pasos que se explican en el siguiente video realizado por [Walter Rosero](https://www.youtube.com/channel/UCaiMLX61arZ9DshxTeitRgg):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/pKtEcgtwf_o/0.jpg)](https://www.youtube.com/watch?v=pKtEcgtwf_o)


## <a id="download-dump"></a>Descarga de `dump.sql`.

El archivo `dump.sql` contiene dos cosas: Instrucciones y Datos. Los Datos son toda la información que el equipo de Béisbol Analítica ha recaudado para las Ligas Invernales y Mexicanas. Las instrucciones son básicamente secuencias de comandos que MySQL puede comprender a fin de organizar los datos. Para descargar el fichero `dump.sql` simplemente da click [aquí](https://drive.google.com/file/d/1JVlT-JqOpyf2zxhSZWvOEVNKHXyF58Wk/view?usp=sharing).

## <a id="install-database"></a>Instalación de la Base de Datos.

Una vez que hayas instalado MySQL y descargado el fichero `dump.sql` estas listo para instalar la Base de Datos. Sigue las instrucciones en el apartado de tu Sistema Operativo para llevar acabo la instalación:
* [Instalación de la Base de Datos en Windows.](#install-database-windows)
* [Instalación de la Base de Datos en MacOS / Linux.](#install-database-macos-linux)

### <a id="install-database-windows"></a>Instalación de la Base de Datos en Windows.


1. Abre una [Terminal](https://www.youtube.com/watch?v=3Bo99Q-AMDo). 

2. Identifica el directorio donde hayas descargado el fichero `dump.sql` y en la Terminal dirígete a dicho directorio:
```
cd directorioDondeSeEncuentraDump.sql
```

3. Inicializa el Gestor de Base de Datos MySQL con el usuario `root`:
```
mysql.exe -uroot -pTuPassword
```
4. Crea un nuevo usuario en MySQL:
```
CREATE USER 'juanito'@'localhost' IDENTIFIED BY 'banca';
```
5. Cierra tu sesión de MySQL:
```
exit;
```
6. Entra a MySQL con el nuevo usuario que acabas de crear:
```
mysql.exe -u juanito -pbanca
```
7. Crea la Base de Datos `baseball`:
```
CREATE DATABASE baseball;
```
8. Ejecuta el archivo `dump.sql`:
```
source dump.sql;
```
9. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
```
SELECT majorLeague, Count(1)
FROM games
GROUP BY 1;
```

### <a id="install-database-macos-linux"></a>Instalación de la Base de Datos en MacOS/Linux.

1. Abre una [Terminal](https://www.youtube.com/watch?v=iVTGhoCjGTI). 

2. Identifica el directorio donde hayas descargado el fichero `dump.sql` y en la Terminal dirígete a dicho directorio:
```
cd directorioDondeSeEncuentraDump.sql
```
3. Inicializa el Gestor de Base de Datos MySQL con el usuario `root`:
```
mysql -uroot -pTuPassword
```
4. Crea un nuevo usuario en MySQL:
```
CREATE USER 'juanito'@'localhost' IDENTIFIED BY 'banca';
```
5. Cierra tu sesión de MySQL:
```
exit;
```
6. Entra a MySQL con el nuevo usuario que acabas de crear:
```
mysql -u juanito -pbanca
```
7. Crea la Base de Datos `baseball`:
```
CREATE DATABASE baseball;
```
8. Ejecuta el archivo `dump.sql`:
```
source dump.sql;
```
9. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
```
SELECT majorLeague, Count(1)
FROM games
GROUP BY 1;
```

## <a id="connecting-database"></a>Conectándose a la Base de Datos.




