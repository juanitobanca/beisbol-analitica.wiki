## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación de MySQL](#install-mysql)
    * [Instalación de MySQL 8.0 en Windows](#install-mysql-windows)
    * [Instalación de MySQL 8.0 en MacOS](#install-mysql-macos)
    * [Instalación de MySQL en Linux](#install-mysql-linux)
3. [Descarga de la Base de Datos](#download-dump)
4. [Instalación de la Base de Datos](#install-database)
    * [Instalación de la Base de Datos en Windows](#install-database-windows)
    * [Instalación de la Base de Datos en MacOS/Linux](#install-database-macos-linux)
5. [Conexión a la Base de Datos](#database-connection)
    * [MySQL Workbench](#database-connection-workbench)
    * [SQL Developer](#database-connection-sqlDeveloper)

## <a id="intro"></a>Introducción
El presente documento describe los pasos que se deben seguir para instalar la Base de Datos que proporciona el equipo de Béisbol Analítica; esta base de datos es pública, libre de costos y de código libre.

## <a id="install-mysql"></a>Instalación de MySQL

**MySQL** es un sistema de administración o motor de bases de datos relacional (*RDMBS* - Relational Database Management System), es decir, gestiona una colección de elementos de datos organizados en una conjunto de tablas formadas por filas (registros) y columnas (campos). Está desarrollado bajo una licencia dual, donde una de ellas es de carácter comercial, gestionada por la compañía Oracle, y la otra es de código abierto, la cual permite que su utilización sea gratuita e incluso se pueda modificar con total libertad, a partir de su código fuente, lo que a hecho que MySQL sea una de las herramientas más utilizadas por los programadores orientados a Internet y Bases de Datos.

MySQL puede ser instalado y gestionado en diferentes plataformas, incluyendo Windows, macOS y varios sabores de Unix/Linux, tanto de manera local (en la máquina host) o en un servidor remoto (físico o virtualizado).

La Base de Datos de Béisbol Analítica es gestionada con **MySQL, versión 8.0** (la versión más reciente al momento de escribir este documento), utilizar una versión anterior a ésta puede ocasionar errores durante el proceso de importación/instalación de la misma.

A continuación se listan los recursos donde se describe la instalación de este motor de base de datos para tres de los sistemas operativos más usados: Windows, macOS y Linux. Siga las instrucciones en el apartado de tu Sistema Operativo para llevar acabo la instalación.

### <a id="install-mysql-windows"></a>Instalación de MySQL 8.0 en Windows
Para realizar la instalación de [MySQL 8.0 en Windows](https://dev.mysql.com/doc/refman/8.0/en/windows-installation.html), sigue los pasos que se explican en el siguiente video realizado por [Felipe Ramirez](https://www.youtube.com/watch?v=g3UXnJUtnnA):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/g3UXnJUtnnA/0.jpg "Cómo instalar MySQL versión 8")](https://www.youtube.com/watch?v=g3UXnJUtnnA)

### <a id="install-mysql-macos"></a>Instalación de MySQL 8.0 en MacOS.
Para realizar la instalación de [MySQL 8.0 en MacOS](https://dev.mysql.com/doc/mysql-osx-excerpt/8.0/en/osx-installation.html), sigue los pasos que se explican en el siguiente video realizado por [Andrės Cruz](https://www.youtube.com/watch?v=MapTLPBiP-M): 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/MapTLPBiP-M/0.jpg "Instalar y configurar MySQL en MacOS")](https://www.youtube.com/watch?v=MapTLPBiP-M)

### <a id="install-mysql-linux"></a>Instalación de MySQL Linux.
Para realizar la instalación de [MySQL 8.0 en Linux](https://dev.mysql.com/doc/refman/8.0/en/linux-installation.html), se debe tener en cuenta la distribución y el administrador de paquetes de la misma. Las distribuciones anteriores a 20.04 cuentan en su repositorio con la versión 5.7, por lo que se recomienda agregar el repositorio de MySQL que ya tiene la versión 8.0 a la lista de fuentes del sistema antes de instalar. Para una distribución basada en Debian (como Ubuntu), los pasos se pueden consultar [aquí](https://ubunlog.com/mysql-8-base-datos-ubuntu/).

En el video realizado por [Walter Rosero](https://www.youtube.com/watch?v=pKtEcgtwf_o) se explican los pasos para la instalación de MySQL 5.7 en Ubuntu 18.04 (Bionic Beaver), que es la versión por defecto que tiene el repositorio en esa distribución. Este video puede servir como guía durante el proceso de instalación una vez que se haya actualizado el repositorio o si está utilizando una versión igual o posterior a 20.04.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/pKtEcgtwf_o/0.jpg "MySQL Server y MySQL Workbench en Ubutnu")](https://www.youtube.com/watch?v=pKtEcgtwf_o)


En caso que ya se tenga instalada una versión anterior a 8.0 es necesario hacer un [upgrade](https://dev.mysql.com/doc/refman/8.0/en/upgrading.html). Se recomienda hacer el upgrade de versión en versión, es decir, si se tiene instalada la versión 5.6 primero hacer el upgrade a 5.7 antes de pasar a la 8.0. 

### <a id="upgrade-mysql"></a>Upgrade a MySQL 8.0 en RHEL.
Los pasos para hacer el upgrade, desde **5.7 a 8.0 en RHEL7** (Red Hat Enterprise Linux Server release 7 (Maipo)), son:
1. Revisar la versión instalada:
 ```
 $ mysql --version
 mysql Ver 14.14 Distrib 5.7.32, for Linux (x86_64) using EditLine wrapper
```
2. Revisar los sub-repositorios disponibles para MySQL.
 ```
 $ yum repolist all | grep mysql
```
3. Desabilitar el sub-repositorio actual y habilitar el deseado para el upgrade
 ```
 $ sudo yum-config-manager --disable mysql57-community
 $ sudo yum-config-manager --enable mysql80-community
```
La información de los sub-repositorios se puede verificar en el archivo /etc/yum.repos.d/mysql-community.repo
4. Verificar que el repositorio deseado ha sido correctamente habilitado.
 ```
 $ yum repolist enabled | grep mysql
```
5. **Únicamente** para RHEL8 y Oracle Linux 8 es necesario deshabilitar el módulo de MySQL
```
 $ sudo yum module disable mysql
```
6. Upgrade MySQL
```
 $ sudo yum update mysql-server
```
MySQL se reinicia automáticamente después del update con YUM.

7. Verificar la versión instalada
```
 $ mysql --version
 mysql Ver 8.0.22 for Linux on x86_64 (MySQL Community Server - GPL)
```

## <a id="download-dump"></a>Descarga de la Base de Datos.

Los Archivos de Bases de Datos( `major_league_baseball.sql` y `winter_and_mexican.sql` ) contienes dos partes: Instrucciones y Datos. Los Datos son toda la información que el equipo de Béisbol Analítica ha recaudado para las ligas. Las instrucciones son secuencias de comandos que MySQL puede comprender a fin de organizar los datos. Para descargar los ficheros `major_league_baseball.sql` y `winter_and_mexican.sql` da click en los siguientes enlaces:
*  [Ligas Invernales y Mexicanas](https://drive.google.com/file/d/1RuUoSC9a6xhjHMKmuz_ti3NnXM4VkLMD/view?usp=sharing).
*  [Liga Major de Baseball](https://drive.google.com/file/d/1XE7HNT5oXOBWH0yW4ArUnu8NEodceoUy/view?usp=sharing)

## <a id="install-database"></a>Instalación de la Base de Datos.

Una vez que hayas instalado el gestor de bases de datos de MySQL y descargado el fichero de base de datos que desees( `major_league_baseball.sql` o `winter_and_mexican.sql` o ambas ) estás listo para instalar la Base de Datos. Sigue las instrucciones en el apartado de tu Sistema Operativo para llevar acabo la instalación:
* [Instalación de la Base de Datos en Windows.](#install-database-windows)
* [Instalación de la Base de Datos en MacOS / Linux.](#install-database-macos-linux)

### <a id="install-database-windows"></a>Instalación de la Base de Datos en Windows.

1. Abre una [Terminal](https://www.youtube.com/watch?v=3Bo99Q-AMDo). 

2. Inicializa el Gestor de Base de Datos MySQL con el usuario `root`:
```
mysql.exe -uroot -pTuPassword
```
3. Crea al usuario `juanito` en MySQL:
```
CREATE USER 'juanito'@'localhost' IDENTIFIED BY 'banca';
```
4. Otorga privilegios al usuario `juanito`:
```
GRANT ALL PRIVILEGES ON *.* TO 'juanito'@'localhost';
```
5. Cierra tu sesión de MySQL:
```
exit;
```
6. Entra a MySQL con el nuevo usuario que acabas de crear:
```
mysql.exe -ujuanito -pbanca
```
7. Crea la Base de Datos `baseball`:
```
CREATE DATABASE baseball;
```
8. Utiliza la Base de Datos `baseball`:
```
USE baseball;
```
9. Ejecuta el archivo `major_league_baseball.sql` o `winter_and_mexican.sql`. Recuerda que al hacerlo debes especificar la dirección dónde se encuentra el archivo:
```
source direccionDelArchivo/major_league_baseball.sql;
```
10. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
```
SELECT majorLeague, Count(1)
FROM games
GROUP BY 1;
```

### <a id="install-database-macos-linux"></a>Instalación de la Base de Datos en MacOS/Linux.

1. Abre una [Terminal](https://www.youtube.com/watch?v=iVTGhoCjGTI). 

2. Inicializa el Gestor de Base de Datos MySQL con el usuario `root`:
```
mysql -u root -p TuPassword
```
3. Crea al usuario `juanito` en MySQL:
```
CREATE USER 'juanito'@'localhost' IDENTIFIED BY 'banca';
```
4. Otorga privilegios al usuario `juanito`:
```
GRANT ALL PRIVILEGES ON *.* TO 'juanito'@'localhost';
```
5. Cierra tu sesión de MySQL:
```
exit;
```
6. Entra a MySQL con el nuevo usuario que acabas de crear:
```
mysql -ujuanito -pbanca
```
7. Crea la Base de Datos `baseball`:
```
CREATE DATABASE baseball;
```
8. Utiliza la Base de Datos `baseball`:
```
USE baseball;
```
9. Ejecuta el archivo `major_league_baseball.sql` o `winter_and_mexican.sql`. Recuerda que al hacerlo debes especificar la dirección dónde se encuentra el archivo:
```
source direccionDelArchivo/winter_and_mexican.sql;
```
10. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
```
SELECT majorLeague, Count(1)
FROM games
GROUP BY 1;
```

## <a id="#database-connection"></a>Conexión a la Base de Datos
Existen varias interfaces visuales para conectarse con el motor de Base de Datos que ofrecen herramientas para facilitar su administración, entre las más conocidas están MySQL Workbench, PhpMyAdmin, Sequel Pro, Heidi SQL, DBeaver. Otra herramienta, también conocida y ampliamente usada, es sqlDeveloper.

### <a id="database-connection-workbench"></a>MySQL Workbench
[**MySQL Workbench**](https://www.mysql.com/products/workbench/) es una herramienta visual de diseño de bases de datos gratuita que integra desarrollo en SQL, administración, diseño, creación y mantenimiento en un ambiente de desarrollo integrado (IDE). Por defecto, es la herramienta usada con el motor de MySQL, actualmente se encuentra en la versión 8 y cuenta con soporte multi-plataforma.

### <a id="database-connection-sqlDeveloper"></a>SQL Developer
[**SQL Developer**](https://www.oracle.com/mx/tools/technologies/whatis-sql-developer.html) es otra interfaz gráfica de usuario gratuita multi-plataforma que ofrece herramientas similares a MySQL Workbench. Principalmente se utiliza para conectarse a la base de datos de Oracle, pero mediante un controlador JDBC es posible conectarse con otras bases de datos. Los pasos para utilizar sqlDeveloper con MySQL se puede seguir [aquí](https://logic.edchen.org/how-sql-developer-connect-mysql/).