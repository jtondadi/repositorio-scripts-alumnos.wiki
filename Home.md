###### *Programación Shell Scripts - Juan Tonda*
## SHELL SCRIPT (Linux)

Estructuras de control
```
Instrucción --- SELECT ----
   PS3=" ¿Estás Seguro? " /definir el prompt de visualización
   OPCIONES="Si No"  /definir las posibles respuestas
    select opt in $OPCIONES 
     do 
      if [[ $opt = "Si" ]]     /estructura IF/
       then 
         - instrucciones - (respuesta "Si")
         break  !! salir del select 
       elif [[ $opt = "No" ]] 
       then 
          - instrucciones -  (respuesta "No")
         break  !! salir del select  
      fi 
     done
```

```
Instrucción  --- CASE ---- (combinada con While)
# tput cup (fila) (columna) - situar la visualización
# echo -e (ejecutar secuencias de escape del "echo"
# \t (tabulación); \r (retorno de carro)

opcion=0
while [ $opcion = 0 ]; do   /sacar menú mientras opción=0 ! salir=5
clear
tput cup 5 10
echo "** MENU ** (tantas opciones como deseemos) **"
tput cup 6 10
tput cup 9 5
echo -e "\t 1.-        \r"
echo -e "\t 2.-        \r"
echo -e "\t 3.-        \r"
echo -e "\t 4.-        \r"
echo -e "\t 5.-        \r\r"
read -p "     : " opcion
case $opcion in
  1) 
     - instrucciones -
    opcion=0 
    ;;
  2) 
    - instrucciones - 
    opcion=0
    
    ;; 
  3)
    - instrucciones - 
    opcion=0
    ;;
  4)
    - instrucciones -
    opcion=0
    ;;

  5) 
     - opción de salir -- (en este ejemplo)
     ;;
  *)
     - opción incorrecta -
     opcion=0;; 
esac
done 
- se pueden encadenar opciones 	c|d) --- ;; ("c" o "d")
```
 
```
Instrucción ----  UNTIL y WHILE ----
  - until (hasta que se cumpla la condición)
  - while (mientras se cumpla la condición)
  
 until condición   ó    while condición
  do 
   - instrucciones -
  done
```

```
  Instrucción: --- IF -----
    (si se cumple la condición "THEN" o no "ELSE")
   
    if condición
      then
        instrucción
    fi
    
    if condición
      then
        instrucción
      [else
        instrucción]
    fi

    if condición
      then
        instrucción
      else
        if condición_2
          then
             instrucción
          else
             instrucción
         fi
    fi
```

```
Instrucción: ---- FOR ----
for variable [in lista]
do
 instrucción
done
- En lista se pueden utilizar comodines "* y ?"
```

**Variables de entorno**

- HOME: directorio home del usuario.
- PATH: directorios de búsqueda, separados por ":".
- PS1: prompt PRIMARIO
- PS2: prompt SECUNDARIO
- PS3: prompt "SELECT"
- MAIL:  path del buzón de correo
- MAILPATH: similar a MAIL, pero contiene más de un fichero.
- MAILCHECK: número de chequeos entre MAIL y MAILPATH (tamaño de ficheros)
- IFS: separador de campos
- LOGNAME: nombre de usuario
- SHELL: tipo de shell invocado
- CDPATH: comando CD (path)
- TERM: tipo de terminal de trabajo

**Secuencias de escape**

- \c impide saltar una línea
- \n retorno de carro
- \t tabulación
- \f salto de página
- \r return
- \\ backslash
- \v vertical tab
- \b backspace
- \On ASCII (octal) carácter   (echo -e)

**Operadores lógicos**

- AND   -a && (se cumple "condición1" y "condición2")
- OR     -o   || (se cumple "condición1" o "condición2")
- NOT     !     (negación - instrucciones "while" y "until")

```
**Utilización en estructuras de control**

- exit (salida del bucle)
	exit 0 - proceso sin error; exit 1 - proceso con error

- break/continue
	break -> sale del bucle.
	continue -> vuelta al inicio del bucle 'loop'

- false/true
	Permite realizar bucles infinitos.
	while true (do while .t.)
```

```
**PARAMETROS**

- $1 ... $9 ------> shift (para ir cambiando el parametro)
- $0 nombre de fichero (guión del shell que se ejecuta)
- $- argumentos o indicadores utilizados
- $* suma de todos los valores
- $# número de parametros (no tiene en cuenta $0)
- $? valor de ejecución de un comando:
   SALIDA:  0 - ejecución ok; 1 – error; 2 - error de dispositivo
- $@ la lista de todos los parametros pasados (for {VAR} in $@)
- $$ contiene el PID
- $! contiene el PPID

```

```
**Cálculos aritméticos**

- expr
Permite ejecutar operaciones aritméticas en un proceso.
		expr op1 op2 op3 ...

- \+ suma, - resta, % resto, / división, * multiplicación
	expr $1 + $2 + $3
		var="expr $1 + ... " --->>> var=`expr $1 + $2 ... `
```

**FUNCIONES**

- Las funciones serán definidas al inicio del programa.
	
 nombre_función()
  {
   instrucción
   }

-> serán llamadas por el nombre_función, dentro del control del programa-script (sin paréntesis)


```
** Utilización de "test" para comparación de datos numéricos, archivos y/o cadenas**
|-------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------|
|NUMERICOS                  | FICHEROS                                                        | CADENAS                                                  |
|-------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------|
|test num1 <operador> num2  | test <operador> fichero                                         | test cad1 <operador1> cad2                               |
|                           | test (comparar existencia de archivos)                          | test <operador2> cad1                                    |
|                           | 0 - cierto, 1 - falso                                           | cadena -> para cadenas nula " $cadena "                  |
|-------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------|
|-eq (igual que)            |-a fichero existente                                             | Igual ............................... cadena1  = cadena2 |
|-ne (distinto)             |-b fichero bloque                                                | Distinto ............................ cadena1 != cadena2 |
|-gt (mayor que)            |-c fichero caracteres                                            | Cadena con datos o longitud > 0  .... -n cadena1         |
|-lt (menor que)            |-d fichero directorio                                            | Cadena no nula ...................... str cadena1        |
|-qe (mayor o igual que)    |-f fichero normal                                                | Cadena vacía o longitud 0 ........... -z cadena1         |
|-le (menor o igual que)    |-h vínculo símbolico                                             |                                                          |
|                           |-r permiso lectura                                               | op1                                                      |
|                           |-s fichero no vacío                                              | ==,= igual que, != distintas, <, >                       |
|                           |-w permiso escritura                                             |                                                          |
|                           |-x permiso ejecución                                             | op2                                                      |
|                           |-L enlace símbolico                                              | -z longitud 0, -n superior a 0                           |
|                           |-O propietario nosotros                                          |                                                          |
|                           |-G grupo nosotros                                                |  op3                                                     |
|                           |-ot más antiguo (ruta1 -ot ruta2)                                |  operadores lógicos                                      |
|                           |-nt cadena caracteres (longitud mayor que 0) (ruta1 -nt ruta2)?  |                                                          |
|-------------------------- |---------------------------------------------------------------  | ---------------------------------------------------------|
```


```
**METACARACTERES**
 - Interrogación "?"   un carácter ............... a? - a1, a2, az, a:, ...
 - Asterisco     "*"   uno o varios carácteres ... a* - todo lo que empiece por a
 - Corchetes     "[ ]" cualquier valor encerrado . a[1-5] .. a1,a2,..,a5
                                                   a[!xyz] . con "a", y distintos de x,y o z
**AGRUPAMIENTO DE ÓRDENES**
ord1;ord2;ord3           - ejecución sucesiva e indenpendiente
(ord1;ord2;ord3)         - en conjunto
(ord1;ord2;ord3>archivo) - redireccionamiento hacia un archivo
{ord1;ord2;ord3}         - ejecución de las 3 órdenes sin generar otros nuevos, y los cambios permanecen en el entorno.
ord1&&ord2               - ejecución de ord2, si ord1 ha tenido éxito
ord1||ord2               - ejecución de ord2, si ord1 no ha tenido éxito
ord1|ord2                - ejecución de ord1, y encauza o envía su salida como entrada de ord2   
  (cat archivo | grep "busca")

**ELIMINACIÓN DE SIGNIFICADOS ESPECIALES**
CARACTERES ESPECIALES: *, &, $
 "&" ejecución en segundo plano.
 "*" todos
 "$" parámetros

\    . inhibe la interpretación del siguiente carácter (parámetros, ...)
' '  . impide la interpretación de todo lo incluido entre comillas "simples"
"    . evita la interpretación de los carácteres incluidos salvo "$", "\", ...
` `  . provoca la ejecución de la orden incluida 
 (x=`pwd`  - guarda en la variable x el valor de pwd)
 (expr=` ... ` - realiza la operación aritmética) 