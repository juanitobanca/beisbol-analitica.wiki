## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación de MySQL](#install-mysql)
    * [Instalación de MySQL 8.0 en Windows](#install-mysql-windows)
    * [Instalación de MySQL 8.0 en MacOS](#install-mysql-macos)
    * [Instalación de MySQL 8.0 en Linux](#install-mysql-linux)
3. [Descarga de `dump.sql`](#download-dump)
4. [Instalación de la Base de Datos](#install-database)
    * [Instalación de la Base de Datos en Windows](#install-database-windows)
    * [Instalación de la Base de Datos en MacOS/Linux](#install-database-macos-linux)
5. [Conexión a la Base de Datos](#database-connection)
    * [MySQL Workbench](##database-connection-workbench)
    * [sqlDeveloper](##database-connection-sqlDeveloper)

## <a id="intro"></a>Introducción
El presente documento describe los pasos que se deben seguir para instalar la Base de Datos que proporciona el equipo de Béisbol Analítica; esta base de datos es pública, libre de costos y de código libre.

## <a id="install-mysql"></a>Instalación de MySQL

**MySQL** es un sistema de administración o motor de bases de datos relacional (*RDMBS* - Relational Database Management System), es decir, gestiona una colección de elementos de datos organizados en una conjunto de tablas formadas por filas (registros) y columnas (campos). Está desarrollado bajo una licencia dual, donde una de ellas es de carácter comercial, gestionada por la compañía Oracle; la otra licencia es de código abierto, permitiendo que su utilización sea gratuita e incluso se pueda modificar con total libertad, a partir de su código fuente, lo que a hecho que MySQL sea una de las herramientas más utilizadas por los programadores orientados a Internet y Bases de Datos.

MySQL puede ser instalado y gestionado en diferentes plataformas, incluyendo Windows, macOS y varios sabores de Unix/Linux, tanto de manera local (en la máquina host) o en un servidor remoto (físico o virtualizado).

La Base de Datos de Béisbol Analítica es gestionada con **MySQL, versión 8.0** (la versión más reciente al momento de escribir este documento). 

A continuación se listan los recursos donde se describe la instalación de esta base de datos, en tres de los sistemas operativos más usados: Windows, macOS y Linux. Sigue las instrucciones en el apartado de tu Sistema Operativo para llevar acabo la instalación.

### <a id="install-mysql-windows"></a>Instalación de MySQL 8.0 en Windows
Para realizar la instalación de [MySQL 8.0 en Windows](https://dev.mysql.com/doc/refman/8.0/en/windows-installation.html), sigue los pasos que se explican en el siguiente video realizado por [Felipe Ramirez](https://www.youtube.com/watch?v=g3UXnJUtnnA):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/g3UXnJUtnnA/0.jpg)](https://www.youtube.com/watch?v=g3UXnJUtnnA)

### <a id="install-mysql-macos"></a>Instalación de MySQL 8.0 en MacOS.
Para realizar la instalación de [MySQL 8.0 en MacOS](https://dev.mysql.com/doc/mysql-osx-excerpt/8.0/en/osx-installation.html), sigue los pasos que se explican en el siguiente video realizado por [Andrės Cruz](https://www.youtube.com/watch?v=MapTLPBiP-M): 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/MapTLPBiP-M/0.jpg)](https://www.youtube.com/watch?v=MapTLPBiP-M)

### <a id="install-mysql-linux"></a>Instalación de MySQL 8 Linux.

Para realizar la instalación de [MySQL 8.0 en Linux](https://dev.mysql.com/doc/refman/8.0/en/linux-installation.html), se debe tener en cuenta la distribución y el administrador de paquetes de la misma. El video realizado por [Walter Rosero](https://www.youtube.com/watch?v=pKtEcgtwf_o) explica los pasos para la instalación de MySQL 5.7 en Ubuntu 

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
8. Utiliza la Base de Datos `baseball`:
```
USE baseball;
```
9. Ejecuta el archivo `dump.sql`:
```
source dump.sql;
```
10. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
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
8. Utiliza la Base de Datos `baseball`:
```
USE baseball;
```
9. Ejecuta el archivo `dump.sql`:
```
source dump.sql;
```
10. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
```
SELECT majorLeague, Count(1)
FROM games
GROUP BY 1;
```

## <a id="#database-connection"></a>Conexión a la Base de Datos
TODO

### <a id="database-connection-workbench"></a>MySQL Workbench
TODO

### <a id="database-connection-sqlDeveloper"></a>sqlDeveloper
TODO