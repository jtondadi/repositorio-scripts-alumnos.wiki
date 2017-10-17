Documentación del repositorio-scripts-alumnos wiki! (jtd octubre 2017)
Extraído del texto de shell_comandos_unix (en formato PDF); INCLUIDO JUNTO CON LOS REPOSITORIOS. 
Aquí se pueden ir anotando "keywords" y estructuras para posteriores consultas.


ANOTACIONES IMPORTANTES
** ejemplo de SELECT **
echo "Vas a eliminar el identificador: " $dni " Nombre: " $nombre
   sed $x datos.txt > agendanueva.txt
   read -p "Pulsa una tecla para continuar " pausa
   OPCIONES="Si No"
    select opt in $OPCIONES
     do 
      if [[ $opt = "Si" ]]
       then
        rm datos.txt 
        mv agendanueva.txt datos.txt 
        break
       elif [[ $opt = "No" ]]
        then
         #echo "no se procederá a borrar"
         break
      fi
     done
****
PARAMETROS SUSTITUIBLES
-----------------------
$1 ... $9 ------> shift (para ir cambiando el parametro)
$0 nombre de fichero
echo $1 ...
$* suma de todos los valores
$# número de parametros (no tiene en cuenta $0)
$? valor de ejecución de un comando: 0 - ejecución ok; 1 – error; 2 - error de dispositivo
$@ la lista de todos los parametros pasados (for {VAR} in $@)
