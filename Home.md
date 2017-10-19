- [wiki home](https://github.com/mbelanabel/repositorio-scripts-alumnos/wiki)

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
# 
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
