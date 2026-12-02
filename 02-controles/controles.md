# Controles implementados

**NOVA, A.C.**

Dos controles implementados en mi Ubuntu, con evidencia de antes, de después y de la prueba que hice
para comprobar que funcionan. Cada uno responde a un riesgo de mi `01-riesgos/registro-riesgos.md` y a
una subcategoría de mi `01-riesgos/perfil-nist-csf.md`. El criterio para calificar el riesgo es el de mi
registro: probabilidad por impacto, de 1 a 5 cada uno.

## Dónde se implementaron

En NOVA los expedientes, las fotografías y los reportes psicopedagógicos están en el servidor de archivos
(`A-07`, un Ubuntu Server 20.04). En el laboratorio ese servidor no se instancia, y mi equipo de trabajo es
el Ubuntu que me toca endurecer. Por eso los dos controles se hicieron ahí.

Hoy no tengo acceso a mi máquina del laboratorio, así que levanté un **Ubuntu 24.04.5 LTS** en mi propia
computadora, con el nombre `nova-servidor`. Ahí armé primero el servidor de archivos **como lo describe la
ficha de NOVA**: catorce maestras titulares, dos psicopedagogas, una carpeta de reportes que abren todas, y
ningún respaldo. Los archivos son de prueba y no tienen datos reales: 30 reportes, 240 expedientes y 40
fotografías. Cómo lo armé está en `evidencias/00-preparacion.txt`.

Cada evidencia es la salida tal cual de la terminal, con el comando que se corrió arriba de cada
resultado, la fecha y el nombre del equipo. Los siete archivos están sellados con su hash en
`evidencias/evidencias.sha256`. Para comprobar que nadie los cambió, parado en `evidencias/`:

```bash
shasum -a 256 -c evidencias.sha256      # en Linux: sha256sum -c evidencias.sha256
```

---

## C-01 · Los reportes psicopedagógicos solo los abren las dos psicopedagogas

| | |
|---|---|
| **Responde a** | R-01 |
| **Subcategoría** | PR.AA-05 · Que los permisos de acceso estén definidos, se revisen y sigan el principio de mínimo privilegio |
| **Dónde se implementó** | `nova-servidor`, en la carpeta `/srv/nova/archivos/reportes-psicopedagogicos` |
| **Qué se hizo** | Se creó el grupo `psicopedagogia` solo con las dos psicopedagogas. La carpeta pasó a ser de ese grupo y se le quitó todo permiso a quien no esté en él: la carpeta quedó en `2770` y los reportes en `660`. Las catorce maestras titulares siguen en su grupo `maestras`, que ya no tiene nada que ver con esta carpeta. |

**Evidencia antes:** `evidencias/C-01-antes.txt` · la carpeta es del grupo `maestras`, donde están las
catorce maestras titulares y las dos psicopedagogas. La `maestra07`, que no es psicopedagoga, abre el
reporte del alumno 12 y lo copia a su carpeta personal sin ningún problema.

**Evidencia después:** `evidencias/C-01-despues.txt` · el grupo `psicopedagogia` solo tiene a
`psicopedagoga1` y `psicopedagoga2`. La carpeta queda `drwxrws---` y los reportes `-rw-rw----`.

**Cómo comprobé que funciona:** `evidencias/C-01-prueba.txt`. Hice como `maestra07` lo mismo que antes sí
podía hacer:

| Qué intenté | Qué pasó |
|---|---|
| Abrir el mismo reporte del alumno 12 | `Permission denied` |
| Ver qué reportes hay en la carpeta | `Permission denied` |
| Copiar el reporte a su carpeta personal | `Permission denied` |
| Dejar un archivo dentro de la carpeta | `Permission denied` |
| Lo mismo con otra maestra, la `maestra13`, para que no fuera un caso suelto | `Permission denied` |
| Que las psicopedagogas sigan trabajando: abrir un reporte y escribir uno nuevo | Las dos pudieron. El reporte nuevo quedó del grupo `psicopedagogia` sin hacer nada más |

**Qué cambió en el riesgo:** de **20 Alto** a **5 Bajo**. La probabilidad baja de 4 a 1: una maestra
titular ya no puede abrir un reporte que no es de su grupo, solo puede pasar si alguien le cambia los
permisos o le presta su cuenta una psicopedagoga. El impacto se queda en 5, porque si un reporte se filtra
el daño para el niño es el mismo.

**Lo que este control no resuelve:**
- La copia que la `maestra07` sacó antes del control **sigue en su carpeta**. Lo muestra el último paso de la
  prueba. Lo que ya salió de la carpeta no se recupera cambiando permisos.
- El administrador del servidor todavía puede abrir todo. En NOVA no hay nadie de sistemas, así que hoy esa
  persona sería quien tenga la contraseña del servidor, o el proveedor.
- Si una psicopedagoga sube un reporte al asistente de IA (`A-12`), el reporte sale del servidor. Eso es
  R-02, y no se arregla con permisos.

---

## C-02 · Respaldo semanal en un disco que se desconecta, con restauración probada

| | |
|---|---|
| **Responde a** | R-03 |
| **Subcategoría** | PR.DS-11 · Que los respaldos se creen, se protejan, se mantengan y se prueben |
| **Dónde se implementó** | `nova-servidor`, sobre toda la carpeta `/srv/nova/archivos`: expedientes, fotografías y reportes psicopedagógicos |
| **Qué se hizo** | Un disco aparte solo para respaldos, que **se conecta para copiar y se desconecta al terminar**. Un programa (`/usr/local/sbin/respaldo-nova`) que conecta el disco, guarda la huella `sha256` de cada archivo, copia todo en un `.tar.gz`, le saca su propio hash, anota el respaldo en `/var/log/respaldo-nova.log` y desconecta el disco. Una tarea programada que lo corre **cada viernes a las 15:00**. Y **una restauración de prueba**, completa, comparada archivo por archivo. |

**Evidencia antes:** `evidencias/C-02-antes.txt` · no hay ninguna tarea programada de respaldo, ningún
archivo de respaldo en todo el disco y ningún disco de respaldo. Hay 311 archivos y no existe copia de
ninguno.

**Evidencia después:** `evidencias/C-02-despues.txt` · el programa, la tarea programada activa con su
próxima ejecución (viernes 4 de diciembre a las 15:00) y el primer respaldo: **311 archivos**. Al terminar,
el disco de respaldo **no está conectado** y en `/mnt/respaldo` no se ve nada.

**Cómo comprobé que funciona:** `evidencias/C-02-prueba.txt`. Simulé lo que hace el ransomware stop de mi
análisis de malware y luego intenté recuperar todo:

| Qué intenté | Qué pasó |
|---|---|
| Simular el ataque: sobrescribir los 311 archivos con basura, ponerles la extensión `.cifrado` y dejar una nota de rescate `_readme.txt` | El expediente del alumno 118 ya no se puede abrir |
| Buscar el respaldo, como lo haría el ransomware | El disco no está conectado. No hay nada que cifrar |
| Conectar el disco y revisar que el respaldo no cambió | `respaldo-20261201-202248.tar.gz: OK` |
| Restaurar en una carpeta aparte y comparar cada archivo contra la huella que se guardó el día del respaldo | **311 de 311 archivos `OK`.** Ninguno distinto al original |
| Abrir el expediente del alumno 118 restaurado | Se lee igual que antes del ataque |
| Regresar lo restaurado a su lugar y desconectar el disco | 311 archivos de vuelta. Los permisos de C-01 también se recuperaron: la `maestra07` sigue sin poder abrir los reportes |

**Qué cambió en el riesgo:** de **15 Alto** a **6 Bajo**. La probabilidad se queda en 3, porque una
administrativa puede seguir abriendo un adjunto con stop: este control no evita el ataque. Lo que baja es el
impacto, de 5 a 2. Antes se perdía todo para siempre. Ahora se pierde, como mucho, lo que se haya cambiado
desde el último viernes.

**Lo que este control no resuelve:**
- En mi Ubuntu el «disco» es un archivo de disco dentro del mismo equipo, que se conecta y se desconecta.
  En NOVA tiene que ser un **disco externo de verdad**, guardado fuera del rincón de la dirección. Si se
  quema o se roba el servidor con el disco junto, se pierden los dos.
- Alguien con la contraseña de administrador del servidor sí puede conectar el disco. Que el disco esté
  desconectado protege del ransomware que llega por la computadora de una administrativa, no de alguien que
  ya controla el servidor.
- La prueba de restauración la hice yo una vez. Mi registro pide **una cada bimestre**, y en NOVA no hay
  nadie a cargo de hacerla. Eso depende de GV.RR-02, que alguien tenga ese rol.
- El respaldo no está cifrado. Si alguien se lleva el disco, se lleva los reportes psicopedagógicos.

---

## Lo que no se pudo implementar, y por qué

| Riesgo | Por qué no |
|---|---|
| R-02 · Reportes en el asistente de IA | **No es técnico.** El tratamiento es dejar de subir reportes y pedir un acuerdo de tratamiento de datos (GV.SC-05). No hay nada que configurar: es una decisión de la directora y un contrato con el proveedor. |
| R-04 · Servidor de control escolar | **NOVA no lo administra.** La plataforma es de un proveedor (en el laboratorio es Juice Shop). El tratamiento es transferir: exigirle por escrito que avise de fallas y parche en un plazo. Se argumenta, no se configura. |
| R-05 · Cuenta compartida del asistente | El asistente corre en la nube del proveedor. Crear una cuenta por persona depende del plan que se contrate, y no hay nada en mi Ubuntu donde demostrarlo. |
| R-06 · Grupos de WhatsApp | Están en los celulares personales de las maestras. No se instancian en el laboratorio. |
| R-07 · Respaldo de las calificaciones | La plataforma corre en el Windows Server 2016 (`A-06`), que es del proveedor. El mismo control de C-02 aplicaría, pero lo tiene que hacer el proveedor o hay que exigírselo. |
| R-08 y R-09 | **Se aceptaron** en mi registro. No hay control que implementar, solo las condiciones que ya están escritas ahí. |
| Ningún control en Windows | No tengo acceso a la máquina Windows del laboratorio. El control que haría ahí es el registro de inicios de sesión remotos, para que el acceso del proveedor (`A-11`, R-08) por lo menos **se pueda ver**: DE.CM-06 de mi perfil. Queda pendiente y no lo puedo demostrar. |

---

## Resumen con mis propias palabras

Con esta práctica entendí que un control no es lo que recomiendo, sino lo que dejo hecho y puedo probar.
La parte más importante fue la prueba: no basta con mostrar que cambié los permisos, hay que intentar lo
que antes se podía y ver que ya no se puede. Con el respaldo pasa igual: un respaldo que nunca se ha
restaurado no se sabe si sirve.

También vi la diferencia entre bajar la probabilidad y bajar el impacto. C-01 hace que una maestra ya no
pueda abrir los reportes, así que baja la probabilidad. C-02 no evita que stop entre, pero hace que el
colegio pueda recuperar todo, así que baja el impacto.

Para NOVA esto significa que los dos riesgos más altos del servidor de archivos se pueden bajar sin comprar
nada: un grupo, unos permisos, un disco externo y un viernes a las 15:00. Lo que el colegio no tiene es a
alguien que lo haga y lo revise cada bimestre. Los reportes de los treinta alumnos dejan de estar abiertos a
catorce personas y los expedientes de los 240 alumnos dejan de depender de que nadie abra el adjunto
equivocado.

### Dudas que me quedaron

- No sé si en NOVA las maestras entran a la carpeta desde Windows con una carpeta compartida. Si es así,
  habría que revisar que la carpeta compartida también respete estos permisos.
- No sé quién en el colegio debería guardar el disco externo, si la directora o el maestro de cómputo.
