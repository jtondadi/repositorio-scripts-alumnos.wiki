Welcome to the repositorio-scripts-alumnos wiki! (jtd octubre 2017)

EL SHELL(trabajando con órdenes para automatizar procesos)
PROGRAMACION SHELL

Ejecución: $_ ./------.sh ....
Invocar $ _ sh fichero_comandos.sh
Permisos de ejecución $ _ chmod u+x fichero_comandos
Comentarios: - se utiliza el carácter #
comandos)
Textos (redireccionamiento) << cadena
<< - cadena
visualizar hasta encontrar la cadena
DEPURACION Llamadas de procesos
chmod u+x fichero_comandos (permiso de ejecución)
sh fichero_comandos (ejecución de script)
sh -v , línea a línea
sh -x , línea a línea para corrección de errores
Ojo: #!bin/bash (interprete de
Variables de entorno
HOME directorio home del usuario.
PATH directorios de búsqueda, separados por ":".
PS1 prompt PRIMARIO
PS2 prompt SECUNDARIO
MAIL path del buzón de correo
MAILPATH similar a MAIL, pero contiene más de un fichero.
MAILCHECK número de chequeos entre MAIL y MAILPATH
(tamaño de ficheros)
IFS separador de campos
LOGNAME nombre de usuario
SHELL tipo de shell invocado
CDPATH comando CD (path)
TERM tipo de terminal de trabajo
EXINIT set por defecto del vi
Parámetros sustituibles
$1 ... $9 ------> shift (para ir cambiando el parametro)
$0 nombre de fichero
echo $1 ...
$* suma de todos los valores
$# número de parametros (no tiene en cuenta $0)
$? valor de ejecución de un comando: 0 - ejecución ok; 1 – error; 2 - error de dispositivo
$@ la lista de todos los parametros pasados (for {VAR} in $@)
Secuencias de Escape
\c impide saltar una línea
\n retorno de carro
\t tabulación
\f salto de página