# Notas de aprendizaje — Fase 1: Dominar Linux (Arch en VirtualBox)

## Por qué este archivo se crea hasta ahora

Estas notas se empiezan a pasar a Markdown (`.md`) usando `nano` en este punto porque apenas acabo de aprender a usar `pacman` (el gestor de paquetes de Arch) y a trabajar con archivos de texto en la terminal. Antes no tenía sentido exigir un historial en GitHub si todavía no conocía las herramientas básicas del sistema.

El objetivo de llevar `notas.md` por cada fase y un `README.md` al cerrarla es construir un historial real de aprendizaje y documentación en GitHub, ya que en el mercado laboral pesan más los laboratorios y portafolios demostrables que acumular certificaciones desde el inicio.

## Nota rápida sobre los ejemplos

Cuando en estos apuntes aparece `nombre_usuario`, `nombre_carpeta`, `nombre_archivo` o `lugar_pegar`, también aplica a rutas/direcciones completas de archivos o carpetas (por ejemplo, `/home/usuario/carpeta`), pero los dejé escritos así de forma corta para no reescribir cada caso.

## 1. Terminales, TTY y conceptos base

* En Linux, las terminales o consolas que permiten comunicarse con el sistema por medio de órdenes o comandos se conocen como **prompts**.

* `@`significa "en" (por ejemplo, `usuario@host`).

* Las terminales o pantallas de texto donde se trabaja en Linux se llaman **TTY**.

* A las carpetas o lo que en Windows se ve en el explorador de archivos se les llama **directorios dentro de Linux**.

* `home`: directorio donde viven los usuarios.

* `bash`: intérprete de los comandos dentro de las TTY.

* `sudo`: *super user do* (ejecutar un comando con permisos de administrador).

### Cambiar entre TTY

También aprendí a crear e intercambiar TTY dentro de la ejecución del sistema:

* `Alt + F1`: TTY1

* `Alt + F2`: TTY2 (y así sucesivamente con las demás teclas `F`).

## 2. Moverme en el sistema

Directorios principales del sistema:

* `/home`: directorio donde viven todos los usuarios.

* `/etc`: archivos de configuración del sistema.

* `/usr`: donde vive la mayoría de los programas.

* `/tmp`: archivos temporales.

* `/root`: carpeta personal del administrador (`root`).

Comandos para navegar y listar:

* `ls nombre_carpeta`: muestra lo que contiene cada carpeta.

* `cd direccion_carpeta`: mueve/permite entrar a la carpeta indicada.

* `cd` : te lleva de vuelta a la carpeta personal si noes aocmpañado.

* `ls /`: lista las carpetas principales del sistema.

* `ls -R`: lista los directorios que tiene un directorio junto con todo lo que contienen adentro.

* `ls -a`: lista completa de donde estás ubicado, incluyendo archivos ocultos.

## 3. Crear carpetas y archivos

* `mkdir nombre_carpeta`: crea un directorio con el nombre indicado.

* `touch nombre_archivo.formato`: crea un archivo vacío si no existe, con el formato indicado.

* `mkdir -p /ruta/subcarpeta/final`: crea la última carpeta y, si las que la tendrían que contener no existen; las crea automáticamente.

## 4. Copiar y mover

* `cp nombre_archivo lugar_pegar`: copia un archivo o directorio.

* `cp -r nombre_archivo lugar_pegar`: el `-r` es obligatorio para copiar carpetas, porque hay que copiar todo lo que contienen adentro.

* `mv nombre_archivo lugar_pegar`: mueve o renombra archivos o directorios.

* `-i`: opción muy recomendable en estos comandos porque hace que Linux pregunte si estamos seguros antes de sobrescribir o ejecutar.

* Aprendí que el nombre técnico de `-i`, `-r` y demás modificadores es **flag** u **opción**.

## 5. Borrar

* `rm nombre_archivo`: borra archivos y carpetas (para carpetas necesita `-r`).

* `rmdir nombre_directorio`: borra únicamente directorios vacíos.

## 6. Editor `nano` y `pacman`

* `nano`: editor de texto que corre directamente dentro de la TTY y muestra sus atajos/comandos en la parte inferior de la pantalla.

* `pacman`: gestor/instalador de paquetes en Arch Linux.

* `-S`: equivale a instalar un paquete.

## 7. Alias y el archivo `.bashrc`

* **Alias**: es un apodo que sirve para abreviar comandos en la TTY; también se le pueden incluir opciones/flags.

* `source archivo` (en mis apuntes lo anoté como `resource`): recarga ese archivo para que los cambios apliquen efecto sin cerrar sesión.

## 8. Usuarios y permisos

* `ls -l archivo`: muestra los permisos que tienen los diferentes tipos de usuarios sobre los archivos. Si empieza con `-` es un archivo normal y si empieza con `d` es un directorio.

* Permisos básicos:

  * `r`: *read* (leer).

  * `w`: *write* (escribir).

  * `x`: *execute* (ejecutar).

* `chmod`: sirve para cambiar permisos a los diferentes usuarios.

  * Forma simbólica: `chmod quien operador permiso archivo`

  * Quién: `u` = dueño/propietario del archivo (En mis notas originales puse `root`, pero es el dueño, que puede ser tu usuario o `root`), `g` = grupo, `o` = otros, `a` = todos.

  * Operador: `+` (agregar), `-` (quitar), `=` (asignar exacto).

  * Permiso: `r`, `w`, `x`.

  * `chmod` solo funciona si el archivo te pertenece (o usas `sudo`); si es tuyo, te permite limitar qué pueden hacer los demás.

  * Forma numérica: `r = 4`, `w = 2`, `x = 1`. La suma total de los persmisos individuales da los permisos que van a tener los diferentes tipos de usuarios que existen: la primera suma es para el dueño, el segundo para el grupo y el tercero para otros.

* `chown`: cambia el dueño o el grupo de un archivo o carpeta; necesita `sudo`.

## 9. Crear usuarios

* `sudo useradd -m -s /bin/bash nombre_usuario`:

  * `-m`: *make home*, crea su carpeta personal.

  * `-s /bin/bash`: asigna `bash` como su shell.

* `sudo passwd nombre_usuario`: crea o cambia la contraseña de cualquier usuario.

* `cat`: muestra el contenido completo de un archivo.

* `su - nombre_usuario`: cambia al usuario indicado.

* `exit`: cierra la sesión actual y regresa al usuario anterior (o cierra la sesión si no había otro).

* `id nombre_usuario`: muestra los datos (UID, GID y grupos) del usuario.

## 10. Grupos de usuarios en Linux

La idea de un grupo es darle el permiso una sola vez al grupo y luego agregar o quitar usuarios de esa lista para que se les apliquen esos permisos sin repetir el trabajo usuario por usuario.

* `sudo groupadd nombre_grupo`: crea un grupo nuevo.

* `getent group nombre_grupo`: consulta bases de datos del sistema (`getent`), en este caso `group`, y muestra los datos del grupo.

* `sudo usermod -aG nombre_grupo nombre_usuario`: modifica un usuario existente; `-a` (*append*) agrega sin borrar los grupos que ya tenía y `-G` indica la lista de grupos. Aprendí que si no se agrega la a, el usuario se va a salir de todos los grupos al que pertenecía y solo va a conservar su membresía del ultimo grupo al que se le agrego. Por eso es importante poner siempre -a.

## 11. Eliminación de usuarios y grupos

* `sudo gpasswd -d nombre_usuario nombre_grupo`: administra los grupos y con `-d` (*delete*) saca a un usuario de ese grupo.

* `passwd` (`/etc/passwd`): base de datos de los usuarios del sistema.

* `sudo userdel -r nombre_usuario`: elimina al usuario y su carpeta personal.

* `sudo groupdel nombre_grupo`: elimina el grupo.

## 12. Permisos en directorios

* `chmod permisos nombre_carpeta`

* `ls -ld nombre_carpeta`: variante de `ls` específica para ver los permisos de la carpeta en sí y no de lo que tiene adentro.

* Qué significa cada permiso en un directorio:

  * `r`: permite leer qué archivos hay adentro (listar con `ls`).

  * `w`: permite crear, eliminar o renombrar archivos dentro del directorio.

  * `x`: permite entrar a la carpeta y acceder al contenido.

* Los permisos de la carpeta tienen prioridad sobre los permisos de los archivos para acciones como crear, borrar o renombrar dentro de ella.

## 13. Texto y logs

A los registros del sistema se les conoce como **logs**.

* `less`: programa que abre un archivo en un visor; permite avanzar, retroceder y buscar sin modificar el archivo.

* `sudo pacman -Syu less`:

  * `-S`: instala.

  * `-y`: actualiza la lista de paquetes.

  * `-u`: actualiza el sistema.

* `cat -n`: muestra un archivo con las líneas numeradas.

* `less -N`: abre el archivo en `less` mostrando números de línea.

* Regla práctica: **archivos cortos = `cat` | archivos largos = `less`**.

### Teclas dentro de `less`

* `Espacio`: avanza una pantalla.

* `b`: retrocede una pantalla.

* Flechas de movimiento: mueve línea por línea.

* `g`: va al inicio del archivo.

* `G`: va al final del archivo.

* `/palabra_buscar`: busca de arriba hacia abajo.

  * `n`: siguiente coincidencia.

  * `N`: coincidencia anterior.

* `q`: salir de `less`.

## 14. `head`, `tail` y redirección básica con `echo`

* `head`: muestra el principio de un archivo.

  * `head -n numero archivo`: muestra el número de filas indicado desde el principio.

* `tail`: muestra el final de un archivo.

  * `tail -n numero archivo`: muestra el número de filas indicado desde el final.

  * `tail -f archivo`: se queda mostrando en vivo lo último/nuevo que llegue al archivo (se sale con `Ctrl + C`).

* `echo`: repite un mensaje en pantalla sin guardarlo.

* `echo "mensaje" >> ubicacion_archivo`: el operador `>>` guarda el mensaje al final del archivo indicado.

## 15. `grep` y `find`

* `grep`: busca un texto dentro de un archivo y muestra las líneas que lo contienen.
  
  * `grep flags "lo que buscás" dirección_archivo`.

### Flags dentro de `grep`:

* `-i`: ignora las mayúsculas y minúsculas.

* `-n`: muestra el número de cada línea.

* `-v`: muestra todas las líneas que no contienen lo buscado en el texto.

* `-c`: solo dice cuántas líneas coinciden con lo esperado.

---

### `find`

* `find`: busca archivos y carpetas, siendo capaz de entrar en todas las subcarpetas hasta encontrar lo esperado.
  
  * `find ubicación_comienzo flags texto`.

**Dentro del texto se puede utilizar un comodín que es el `*`.**

* `*texto`: sirve para indicarle al comando que solamente busque los elementos que terminen con nuestro texto.

* `texto*`: sirve para indicarle al comando que solamente busque los elementos que inicien con nuestro texto.

* `*texto*`: sirve para indicarle al comando que solamente busque los elementos que contengan nuestro texto.

### Flags dentro de `find`:

* `-name`: busca por nombre exacto.

* `-iname`: busca por nombre exacto, ignorando mayúsculas y minúsculas.

* `-type f`: especifica el tipo a buscar, siendo solo archivos.

* `-type d`: especifica el tipo a buscar, siendo solo directorios.

---

**Nota importante:** luego de poner la flag del tipo a buscar, se le debe acompañar por la flag `-name`/`-iname`.

## 16. `wc`, `sort`, `uniq` y tuberías

* `wc`: cuenta.

### Flags del comando `wc`:

* `-l`: cuenta todas las líneas que contiene el archivo.

* `-w`: cuenta todas las palabras que contiene el archivo.

* `sort`: ordena todas las líneas de texto que contiene un archivo y las imprime, sin modificar el archivo.

### Flags del comando `sort`:

* `-r`: muestra todas las líneas de texto en reversa.

* `-u`: muestra todas las líneas de texto sin que se repitan.

* `-n`: muestra todas las líneas de texto ordenadas por número.

---

### `uniq`

* `uniq`: necesita que el archivo esté ordenado, luego quita líneas de texto repetidas y las imprime.
  
  * `-c`: muestra cuántas veces se repite cada línea.

* aprendí qué `>`: borra el contenido que se tenía y deja solo el resultado nuevo. Mientras que `>>`: Agrega el resultado nuevo con lo que ya se tenía.

---

### Tuberías

* `tuberías`: pasa el resultado de un comando como entrada del siguiente; por medio del símbolo: `|`
  
  * `comando1 | comando2`.

---

## 17. **Expresiones regulares básicas**

* Es un patrón, donde se describe que forma tiene. Mayormente se usa en el texto/parametros de grep.

### Expresiones:

* `^`: la línea empieza con...

  * `"^ca": casa ó carro`

* `$`: la línea termina con...

  * `"sa$": casa.`
    
* `[..]`: uno de lo que esta adentro del corchete.

  * `"c[oa]sa": casa ó cosa`

* `.`: un caracter cualquiera.

  * `"c.sa: casa ó cosa`

* `[0-9]`: un número cualquiera.

* `.*`: cualquier cosa de cualquier longitud.

---

## 18. **`Pacman`**

* Es el instalador de paquetes de linux.
  
### CONCEPTOS CLAVE:

* `Paquete`: un programa empaquetado; con sus archivos y datos.

* `Repositorio`: almacén oficial de los paquetes.

  * `core`: lo esencial.

  * `extra`: casi todo lo demás.
 
* `Dependencia`: son paquetes que necesitan otros archivos/paquetes para funcionar.

* `Base de datos`: pacman tiene dos listas disponibles en los repositorios.

  * disponible en los repositorios.
  * instalado en la mauqina

* `Rolling Release`: actualización continua.

---

### Flags Principales de `pacman`

* `-S`: sincronización con repositorios.

* `-Q`: consulta con lo instalado.

* `-R`: elimina.

* `-U`: actualiza lo instalado.

* `-F`: que paquete trae un archivo.

---

### Buscar y Consultar con pacman

* `pacman -Ss ...`: busca que repositorios hay disponibles sobre...
* `pacman -Si ...`: nos muestra la información completa de un paquete antes de instalar.

* `pacman -Qs ...`: busca la versión del paquete instalado.
* `pacman -Qi ...`: nos muestra la información completa de un paquete instalado.
* `pacman -Ql ...`: nos muestra los archivos/directorios que ha dejado un paquete en nuestro sistema.
* `pacman -Qe`: nos muestra la lista de paquetes que nosotros como usuarios hemos instalado.
* `pacman -Qdtq`: nos muestra únicamente los nombres de las dependencias que ya nadie usa; conocidos como huerfanos.
* `pacman -Qo`: nos muestra los archivos que pertenecen a un paquete.

---

### Quitar con `pacman`:

* `sudo pacman -Rs ...`: elimina el paquete y todas las dependencias que requirió y que tras este no se utilizan.
* `sudo pacman -Rns ...`: elimina el paquete, todas las dependencias que requirió; que tras este no se utilizan y su configuración en el sistema.

---

### Quitar huérfanos y eliminar cache del sistema:

* **huérfanos:**

  * `sudo pacman -Rns $(pacman -Qdtq)`

* **cache:**

  * necesita de pacman-contrib
 
    * `sudo paccache -r`

---

### Diferencias entre `$(...)` y las `tuberías`:

* `Tuberías -> |`: el resultado de un comando se lo pasa como un texto; como párrafos al siguiente comando.

* `$(...)`: el resultado del comando escrito dentro del paréntesis es pasado de forma literal al comando de afuera; solo como una línea unicamente.

---

## 19. SSH y Práctica con Bandit

* **SSH** sirve para usar la terminal/TTY de otra computadora a través de la red.

* Sintaxis básica: `ssh nombre_usuario@direccion_servidor -p puerto`.

* Aprendí que con `sudo pacman -Syu --needed ...` no se vuelve a instalar lo que ya tenés al día.

* Luego descubrí **Bandit**, un juego de práctica de OverTheWire que cuenta con diversos niveles para poner a prueba tus conocimientos en la TTY. Entrás a un servidor de ellos buscando la contraseña para ingresar al siguiente nivel, y salís con `exit`.

### Trucos nuevos aprendidos (Bandit 1–5)

1. **`./` = "en esta carpeta"**: si un archivo empieza con `-`, el comando lo confunde con una opción.
   ```bash
   cat ./-notas

2. Nombres con espacios: van entre comillas.

   `cat ./"mi archivo"`

3. file: dice qué tipo de contenido tiene un archivo. ASCII text significa texto que podés leer.

   `file ./*`
   
 * (Aquí * significa "todos los archivos de esta carpeta").

4. find por tamaño y permisos:

* find . -type f -size 50c ! -executable

  `. = carpeta actual`

* `-size numero_bytesc`: c = bytes

* ! -executable = que no se puedan ejecutar.

---
