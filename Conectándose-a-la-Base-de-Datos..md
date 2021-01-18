## Tabla de Contenido
1. [Introducción.](#intro)
2. [Instalación de MySQL Workbench.](#install-mysql)
    * [Instalación de MySQL Workbench en Windows.](#install-mysql-windows)
    * [Instalación de MySQL Workbench en MacOS.](#install-mysql-macos)
    * [Instalación de MySQL Workbench en Linux.](#install-mysql-linux)
3. [Conectándose a la Base de Datos.](#connecting-mysql)

## <a id="intro"></a>Introducción.
Este documento describe la serie de pasos que un usuario debe seguir a fin de conectarse la Base de Datos pública previamente instalada. Si aun no realizas la instalación, dirígete a [Instalación de Base de Datos](https://github.com/andres-alvarado/beisbol-analitica/wiki/Instalaci%C3%B3n-de-la-Base-de-Datos).

## <a id="install-mysql"></a>Instalación de MySQL Workbench.

MySQL Workbench es una herramienta de desarrollo que permite diseñar visualmente, modelar, generar y administrar bases de datos. Incluye todo lo que necesita un desarrollador de Base de Datos para realizar consultas de información, crear modelos complejos de Entidad-Relación y también ofrece características clave para realizar tareas difíciles de gestión de cambios y documentación que normalmente requieren de mucho tiempo y esfuerzo. Sigue las instrucciones en el apartado de tu Sistema Operativo para llevar acabo la instalación.

### <a id="install-mysql-windows"></a>Instalación de MySQL Workbench en Windows.

Para realizar la instalación de MySQL 8 en Windows, sigue los pasos que se explican en el siguiente video realizado por [Walter Rosero](https://www.youtube.com/watch?v=Sv2vBT3dtvQ). Considera que a aunque en el video se realiza la instalación de varias herramientas de MySQL( minuto 4:47), en este momento únicamente necesitas instalar MySQL Workbench:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/Sv2vBT3dtvQ/0.jpg)](https://www.youtube.com/watch?v=Sv2vBT3dtvQ)

### <a id="install-mysql-macos"></a>Instalación de MySQL Workbench en MacOS.

Para realizar la instalación de MySQL 8 en Windows, sigue los pasos que se explican en el siguiente video realizado por [Cristian Bladimir](https://www.youtube.com/watch?v=lmOqnwS7N2c):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/lmOqnwS7N2c/0.jpg)](https://www.youtube.com/watch?v=lmOqnwS7N2c)

### <a id="install-mysql-linux"></a>Instalación de MySQL Workbench en Linux.

Para realizar la instalación de MySQL 8 en Windows, sigue los pasos que se explican en el siguiente video realizado por [omarDevs](https://www.youtube.com/watch?v=KQON0anCs3Q):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/KQON0anCs3Q/0.jpg)](https://www.youtube.com/watch?v=KQON0anCs3Q)


## <a id="connecting-mysql"></a>Conectándose a la Base de Datos
Una vez instalado MySQL Workbench, sigue los siguientes pasos:
1. Ejecuta MySQL Workbench.  
2. Da click en agregar conexión ( el pequeño símbolo *+* a un lado de **MySQL Connections** y llena la siguiente información:
    1. **Connection Name:** beisbol-analitica
    2. **Connection Method:** Standard ( TCP/IP )
    3. **Hostname:** 127.0.0.1
    4. **Port:** 3306
    5. **Username:** juanito
    6. **Password:** banca
    7. **Default Schema:** baseball
3. Da click en **Test Connection**, una ventana de conexión exitosa debe mostrarse. Si no es el caso, has hecho algo mal.
4. Da click en **Ok**. To conexión se ha guardado correctamente.
5. Da doble click en la conexión recién creada. Esto te conectará a la Base de Datos. Estas list@ para realizar consultas.

