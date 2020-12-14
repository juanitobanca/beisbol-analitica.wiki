## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación de MySQL.](#install-mysql)
    1. Instalación de MySQL en Windows.
    2. Instalación de MySQL en MacOS.
    3. Instalación de MySQL en Linux.
3. [Descargando `dump.sql`.](#download-dump)
4. [Instalación de la Base de Datos.](#install-database)
    1. [Instalación de la Base de Datos en Windows.](#install-database-windows)
    2. [Instalación de la Base de Datos en MacOS/Linux.](#install-database-macos-linux)

## <a id="intro"></a>Introducción.

Para instalar la Base de Datos publica, es necesario contar dos cosas: MySQL y el archivo `dump.sql`. Para llevar a cabo la instalación de MySQL dirígete a la sección de [Instalación de MySQL](#install-mysql). Para hacerte del archivo `dump.sql` dirígete a la sección de [Descargando `dump.sql`](#download-dump). Una vez que hayas instalado el gestor de bases de datos y descargado el archivo `dump.sql`, dirígete a [Instalación de la Base de Datos](#install-database).

## <a id="install-mysql"></a>Instalación de MySQL.

## <a id="download-dump"></a>Descargando `dump.sql`.

El archivo `dump.sql` contiene dos cosas: Instrucciones y Datos. Los Datos son toda la información que el equipo de Béisbol Analítica ha recaudado para las Ligas Invernales y Mexicanas. Las instrucciones son básicamente secuencias de comandos que MySQL puede comprender a fin de organizar los datos. Para descargar el fichero `dump.sql` simplemente da click [aquí](https://github.com/andres-alvarado/beisbol-analitica/raw/main/data/dump/dump.sql).

## <a id="install-database"></a>Instalación de la Base de Datos.

Una vez que hayas instalado MySQL y descargado el fichero `dump.sql` estas listo para instalar la Base de Datos. Sigue las instrucciones en el apartado de su Sistema Operativo para llevar acabo la instalación:
* [Instalación de la Base de Datos en Windows.](#install-database-windows)
* [Instalación de la Base de Datos en MacOS / Linux.](#install-database-macos-linux)

### <a id="install-database-windows"></a>Instalación de la Base de Datos en Windows.

[ PENDIENTE ] @junger92 a realizar.

### <a id="install-database-macos-linux"></a>Instalación de la Base de Datos en MacOS/Linux.

1. Identifica la carpeta donde hayas descargado el fichero `dump.sql`. Abre una [Terminal](https://www.youtube.com/watch?v=iVTGhoCjGTI).
2. Inicializa el Gestor de Base de Datos MySQL con el usuario `root`:
```
mysql -uroot -pTuPassword
```
3. Crea un nuevo usuario en MySQL:
```
CREATE USER 'juanito'@'localhost' IDENTIFIED BY 'banca';
```
4. Cierra tu sesión de MySQL:
```
exit;
```
5. Entra a MySQL con el nuevo usuario que acabas de crear:
```
mysql -u juanito -pbanca
```
6. Crea la Base de Datos `baseball`:
```
CREATE DATABASE baseball;
```
7. Ejecuta el archivo `dump.sql`:
```
source dump.sql;
```
8. Confirma que en tu pantalla no se muestre ningún error y que puedes ejecutar consultas:
```
SELECT majorLeague, Count(1)
FROM games
GROUP BY 1;
```


