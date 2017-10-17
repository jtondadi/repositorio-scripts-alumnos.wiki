Welcome to the repositorio-scripts-alumnos wiki! (jtd octubre 2017)

EL SHELL(trabajando con órdenes para automatizar procesos)
PROGRAMACION SHELL

Comentarios: - se utiliza el carácter #
Redireccionamiento: << 

Variables de entorno
HOME directorio home del usuario.
PATH directorios de búsqueda, separados por ":".
PS1 prompt PRIMARIO
PS2 prompt SECUNDARIO
MAIL path del buzón de correo
MAILPATH similar a MAIL, pero contiene más de un fichero.
MAILCHECK número de chequeos entre MAIL y MAILPATH (tamaño de ficheros)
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

Variables SHELL
$ variable=valor
- El valor de dicha variable se recuperará anteponiendo el símbolo '$' delante del nombre de la variable.
$ echo $variable
- Los caracteres {variable} sirven para identificar a una variable de un literal.
$ ped=`${variable} tipeado`
- Dichas variables SHELL servirán para invocar MACROS, en las cuales se podrán introducir ordenes.
$ busca=`find . -name`

Estructuras de órdenes
Bucle FOR
for variable [in lista]
do
ordenes
done
- En lista se pueden utilizar comodines "* y ?"
IF-THEN-ELSE-ELIF-FI
- If existe condición ENTONCES ...
if orden_cond
 then
  ordenes
fi
- If existe condición ENTONCES ... SINO ...
if orden_cond
 then
  ordenes
 else
  ordenes
fi
- If ENCADENADO
posibilidad 1
if orden_cond
 then
  ordenes
elif orden_cond
  then
   ordenes
  [else
   ordenes]
 fi

posibilidad 2
if orden_cond
 then
   ordenes
  else if orden_cond
    then
     ordenes
[else
  ordenes]
 fi
fi