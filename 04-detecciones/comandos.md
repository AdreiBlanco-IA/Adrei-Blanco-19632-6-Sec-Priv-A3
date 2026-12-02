# Comandos y detecciones

Práctica de shell, veinticuatro ejercicios. Ambiente montado en ~/practica siguiendo el bloque de
configuración del ejercicio.

## Tabla de comandos

Un renglón por cada comando que usé en los veinticuatro ejercicios. Lo hice en mi Mac, por eso para el
hash uso `shasum -a 256`, que es lo que en Linux hace `sha256sum`.

| comando | para qué sirve | ejemplo que corrí |
|---|---|---|
| `pwd` | saber en qué carpeta estoy (ejercicio 1) | `pwd` |
| `whoami` | saber con qué usuario estoy trabajando (ejercicio 1) | `whoami` |
| `ls -lah` | listar todo, también lo escondido que empieza con punto, con tamaños que se entienden (ejercicio 2) | `ls -lah` |
| `cat` | mostrar lo que tiene un archivo (ejercicio 3) | `cat .oculto/premio.txt` |
| `mkdir -p` | crear varias carpetas una dentro de otra con un solo comando (ejercicio 4) | `mkdir -p evidencias/2026/sep` |
| `cd` y `cd -` | entrar a una carpeta y regresar a la carpeta donde estaba antes (ejercicio 4) | `cd evidencias/2026/sep && cd -` |
| `wc -l` | contar líneas (ejercicio 5) | `wc -l < registros/auth.log` |
| `head` | ver solo las primeras líneas de un archivo (ejercicios 6 y 14) | `head -2 registros/auth.log` |
| `tail` | ver solo las últimas líneas de un archivo (ejercicios 6 y 14) | `tail -2 registros/auth.log` |
| `tail -n +2` | mostrar desde la segunda línea, para quitar el encabezado de un CSV (ejercicio 17) | `tail -n +2 documentos/empleados.csv` |
| `grep -n` | buscar un texto y decir en qué número de línea está (ejercicio 7) | `grep -n "90" documentos/politica.txt` |
| `find -size` | buscar un archivo por su tamaño exacto sin saber cómo se llama (ejercicio 8) | `find . -type f -size 1033c` |
| `file` | ver de qué tipo es un archivo de verdad, sin fiarse de la extensión (ejercicio 9) | `file documentos/reporte.txt` |
| `find -type f` | listar solo archivos, sin carpetas, en todo el árbol (ejercicio 10) | `find . -type f -not -name .DS_Store \| wc -l` |
| `grep -c` | contar cuántas líneas contienen un texto (ejercicios 11 y 12) | `grep -c "Failed password" registros/auth.log` |
| `grep` | quedarme solo con las líneas que tienen un texto (ejercicios 21, 22 y 23) | `grep "Accepted" registros/auth.log` |
| `\|` | pasar lo que sale de un comando al siguiente, para encadenarlos (desde el ejercicio 13) | `grep "bruno" registros/auth.log \| grep "sudo"` |
| `grep -oE` | sacar solo la parte del texto que hace match con un patrón, por ejemplo un usuario o una IP (ejercicios 13, 19 y 20) | `grep "Failed password" registros/auth.log \| grep -oE "for (invalid user )?[a-z]+" \| grep -oE "[a-z]+$" \| sort -u` |
| `cut -c` | sacar un pedazo de cada línea por posición, por ejemplo la hora (ejercicios 14 y 15) | `grep "Failed password" registros/auth.log \| cut -c8-12` |
| `cut -d, -f` | sacar una columna de un archivo separado por comas (ejercicio 17) | `tail -n +2 documentos/empleados.csv \| cut -d, -f3 \| sort -u` |
| `sort -u` | ordenar y quitar los repetidos, para ver los valores distintos (ejercicios 13, 17 y 20) | `grep "Failed password" registros/auth.log \| grep -oE "[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+" \| sort -u \| wc -l` |
| `sort` y `uniq -c` | ordenar los valores y después contar cuántas veces se repite cada uno. Sin ordenar antes, `uniq -c` cuenta mal (ejercicios 15 y 19) | `grep "Failed password" registros/auth.log \| grep -oE "[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+" \| sort \| uniq -c \| sort -rn` |
| `sort -rn` | ordenar de mayor a menor por número, para que lo que más se repite quede arriba (ejercicios 15 y 19) | `grep "Failed password" registros/auth.log \| cut -c8-12 \| sort \| uniq -c \| sort -rn \| head -1` |
| `grep -rl` | buscar un texto en todos los archivos de todas las carpetas y decir solo en cuáles está (ejercicio 16) | `grep -rl "SOC" .` |
| `find -name` | buscar archivos por nombre en todo un árbol de carpetas (ejercicio 18) | `find . -name "*.log" \| wc -l` |
| `>` | guardar en un archivo lo que sale de un comando (ejercicio 24) | `grep "45.83.12.7" registros/auth.log > evidencia-ip-atacante.txt` |
| `shasum -a 256` | calcular el hash de un archivo, para poder demostrar después que nadie lo modificó (ejercicio 24) | `shasum -a 256 evidencia-ip-atacante.txt > evidencia-ip-atacante.sha256` |
| `shasum -a 256 -c` | comprobar que el archivo sigue igual que cuando le saqué el hash. Dice `OK` o `FAILED` | `shasum -a 256 -c evidencia-ip-atacante.sha256` |

La evidencia del ejercicio 24 está en esta carpeta: `evidencia-ip-atacante.txt`, con 61 líneas, y su hash
en `evidencia-ip-atacante.sha256`. También está la copia del registro completo, `auth.log`.

## Las cuatro preguntas

1. Por qué el acceso de ana no es sospechoso y el de bruno sí, si los dos dicen Accepted

Ana entró con llave pública, desde una IP interna de la red, 192.168.10.20, y esa IP nunca antes había
fallado ningún intento. Bruno entró con contraseña, y desde la misma IP que estuvo probando
contraseñas contra el usuario admin sesenta veces antes, 45.83.12.7. Que las dos líneas digan Accepted
solo dice que el inicio de sesión funcionó, no dice si la conexión es confiable. Lo que cambia todo es
de dónde viene la conexión y cómo se autenticó.

2. La política dice bloqueo tras 5 intentos, hubo 60. Qué significa eso sobre esa política

Significa que la política está escrita pero no está aplicada en ningún lado. Nadie configuró el
servidor para bloquear después de 5 intentos fallidos, porque si eso estuviera activo, la IP
45.83.12.7 no hubiera podido probar sesenta veces seguidas. Una política que nadie implementó no
protege a nadie, solo deja constancia de que sabían qué hacer y no lo hicieron.

3. Qué habrías necesitado tener puesto para enterarte esa misma mañana y no tres semanas después

Habría necesitado una alerta que avisara cuando la misma IP falla muchas veces seguidas contra el mismo
servicio, y otra alerta cuando alguien usa sudo para leer un archivo como /etc/shadow. Sin algo que lea
el log en el momento y avise, esto solo se descubre revisando el archivo después, cuando ya pasó.

4. Por qué le saqué hash al archivo de evidencia. Qué pasaría si no lo hubiera hecho y alguien edita el log mañana

Le saqué hash porque eso permite demostrar después que el archivo que guardé es exactamente el mismo
que se generó ese día, sin que nadie le haya cambiado una sola línea. Si no lo hubiera hecho y alguien
edita el log mañana, ya no tendría forma de probar que la evidencia no fue modificada, y eso le quita
valor si algún día se necesita mostrar qué pasó.

## Resumen con mis propias palabras

En la práctica de shell aprendí que con pocos comandos se puede leer un registro y encontrar lo que pasó: contar intentos fallidos, sacar las IP que más se repiten y separar un acceso normal de uno sospechoso. Que dos líneas digan Accepted no significa lo mismo; lo que importa es desde dónde entró cada quien y cómo se autenticó.

También vi que una política escrita no protege si nadie la configura, y que sacar el hash de la evidencia sirve para demostrar después que nadie la cambió. Para NOVA esto importa porque hoy no tiene ningún registro que alguien revise, así que un ataque así se descubriría semanas después o nunca.

### Dudas que me quedaron

- No sé cómo se pondría en NOVA una alerta como la que propuse en la pregunta 3, si el colegio no tiene a nadie que revise los registros.
