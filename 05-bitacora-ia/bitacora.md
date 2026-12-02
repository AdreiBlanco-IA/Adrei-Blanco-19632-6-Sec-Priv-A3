# Bitácora de uso de inteligencia artificial

NOVA, A.C.

Este registro es obligatorio. No es para vigilar, es para poder explicar mi propio proceso, y para
que si algo sale mal sepa de dónde salió.

## Cómo se llena

Un renglón por cada vez que usé IA para algo que terminó en un entregable. Si la usé solo para
entender algo y no lo entregué, no lo anoto.

| Fecha | Qué herramienta | Para qué la usé | Qué me dio | Qué hice con eso |
|---|---|---|---|---|
| 23 sep | Asistente de la materia | Entender el documento de operaciones maliciosas y pruebas de seguridad, para saber qué pedía cada entregable | Un resumen de los cuatro tipos de prueba y las tres distinciones entre ellas | Lo usé para decidir qué tipo de prueba le convenía a NOVA, pero escribí la justificación con la información real del colegio, no con el resumen |
| 23 sep | Asistente de la materia | Redactar la ficha de decisión sobre NOVA | Un borrador con un objetivo de negocio, el tipo de prueba elegido y quién debía autorizarla | El primer borrador inventó un objetivo que no estaba en ningún documento, un portal para que los papás vieran calificaciones. Lo rechacé y pedí que usara solo lo que sí dice el documento de NOVA, que es el asistente pedagógico de inteligencia artificial que ya está contratado |
| 23 sep | Asistente de la materia | Resolver y documentar los veinticuatro ejercicios de la práctica de shell | Los comandos y las respuestas de las cuatro preguntas de la investigación | Antes de dejar cualquier respuesta, se corrió cada comando en la terminal para comprobar que el resultado fuera real y no inventado |
| 23 sep | Asistente de la materia | Escribir la carta de organización de NOVA | Un borrador basado en el documento de la organización que ya tenía | Lo comparé línea por línea contra el documento original, para que no agregara nada que no estuviera ahí |
| 8 oct | Asistente de IA | Tareas de redacción e interpretación del análisis de malware de la sesión 16 | — | — |
| 3 nov | Claude (Claude Code con acceso a Chrome) | Redactar el inventario de activos, a partir de la ficha de NOVA y del ejemplo de Taller Reforma |  la nota de ponderación de A-02 y la nota de lo que no se pudo inventariar | Lo subió a 00-organizacion/activos.md a petición mía. 
| 3 nov | Claude (Claude Code con acceso a Chrome) | Revisar y ajustar el registro de riesgos, sobre el inventario, el análisis de malware y el caso php2shell | Nueve riesgos con P, I, tratamiento y residual, los dos riesgos aceptados y tres recomendaciones del caso php2shell | Lo escribió y lo subió a 01-riesgos/registro-riesgos.md a petición mía. No incluye la verificación de la línea de tiempo contra fuentes primarias. Pendiente: revisar las calificaciones de P e I y anotar aquí qué cambié o rechacé |
| 3 nov | Claude (Claude Code con acceso a Chrome) | Reestructurar el perfil NIST CSF 2.0 | Diez renglones con identificadores revisados contra frameworks/CSF-2.0-vigente.csv y la nota de que RESPOND y RECOVER quedaron vacías | Lo ajusto y lo subió a 01-riesgos/perfil-nist-csf.md a petición mía. Pendiente: comprobar cada identificador en el Excel y anotar aquí qué cambié o rechacé |
| 3 nov | Claude (Claude Code con acceso a Chrome) | Completar la sección de lo que no detecta mi regla de Wazuh | Cinco límites de la regla y cómo cambiarla para detectar el comportamiento | Lo agregó a 04-detecciones/regla-wazuh.md a petición mía. La salida del logtest y mi resumen no los tocó: los tengo que poner yo |
| 26 nov | Claude (Claude Code) | Revisar y corregir paso a paso la práctica de CVE y CWE sobre NOVA | Se reviso la tabla de los seis CVE con sus CWE revisados en el NVD, cve.org y cwe.mitre.org, la comparación de Log4Shell, la ficha de `CVE-2024-38063` para `A-06`, las dos subcategorías NIST  | Lo subió a 04-detecciones/cve-cwe.md a petición mía, y quitó datos que había puesto de fuera (versiones de Bash y OpenSSL, fecha de un parche y el detalle de IPv6). Pendiente: revisar cada CVE en el NVD con la finalidad de que no haya nada faltante |
| 26 nov | Claude (Claude Code) | Revisar y ajustar la práctica de CVSS siguiendo el ejemplo de Taller Reforma | Las tres tablas de Apache, BlueKeep y Heartbleed, la prueba de qué métrica pesa más, | Lo subió a 04-detecciones/cvss.md a petición mía. En su prueba con la calculadora la métrica que más pesa en BlueKeep salió `AC:L`, no `PR:N` como dice el ejemplo. Pendiente: comprobar y darle una doble validacion |
| 26 nov | Claude (Claude Code) | Armar el inventario de datos personales a partir de mi inventario de activos y de la ficha de NOVA | La tabla con datos, titulares, dónde viven, plazos, CWE y si hay que informar, la sección de quién puede consentir y  las notas de sensibles dudoso. | Lo subió a 03-privacidad/inventario-datos-personales.md a petición mía. Donde la ficha no dice algo, dejó «no se sabe» en lugar de inventarlo. Pendiente: revisar lo que no se supo con certeza|
| 1 dic | Claude (Claude Code) | Hacer la práctica de controles con evidencia, siguiendo `proyecto/actividades-del-proyecto.md` y el ejemplo de Taller Reforma | Levantó un Ubuntu 24.04 en mi Mac (`nova-servidor`), armó ahí el servidor de archivos como lo describe la ficha de NOVA, implementó C-01 (permisos de los reportes psicopedagógicos, R-01) y C-02 (respaldo semanal en disco que se desconecta con restauración probada, R-03), y guardó la salida real de la terminal de antes, después y la prueba, con su hash | Lo escribió en 02-controles/controles.md y 02-controles/evidencias/ a petición mía. No inventó evidencia: todo salió de comandos que sí se corrieron. Dejó escrito que no tengo acceso al laboratorio y que no hay control en Windows. Pendiente: repetirlo en mi máquina del laboratorio si me da tiempo |
| 1 dic | Claude (Claude Code) | Completar la tabla de comandos de la práctica de shell, que la retroalimentación marcó con solo 8 | Un renglón por cada comando de los veinticuatro ejercicios, y la evidencia `evidencia-ip-atacante.txt` con su `.sha256` y la copia de `auth.log` | Corrió otra vez cada ejercicio en mi `~/practica` para que cada ejemplo fuera real y lo agregó a 04-detecciones/comandos.md a petición mía |
| 1 dic | Claude (Claude Code) | Corregir el resumen de la regla de Wazuh, que la retroalimentación marcó porque cerraba en general | Dos frases sobre qué significa la regla para NOVA en concreto | Las agregó al final de mi resumen en 04-detecciones/regla-wazuh.md a petición mía. Mi texto original no lo cambió |


## Lo que aprendí de usarla

Sirve para no quedarme en blanco y para no perder tiempo armando la estructura de cada documento.

Inventa con seguridad. En la ficha de decisión propuso un objetivo de negocio que sonaba real pero no
estaba en ningún documento que le di. Sonaba igual de convencido que cuando sí tenía la información
correcta.

No sabe nada de mi organización si no se lo doy. Todo lo que aparece sobre NOVA en estos documentos
viene del documento de la organización que ya existía, no de algo que la IA se haya inventado.

Lo que sí tengo que hacer es poder explicar por qué cada decisión es la que tomé, no la IA, porque
eso es lo que se revisa en la defensa, no el documento.

Declarar el uso de IA no baja la calificación. No declararlo sí.

## Resumen con mis propias palabras

Llevar la bitácora me obliga a separar lo que hice yo de lo que hizo la IA. En este parcial la usé mucho para el inventario, el registro de riesgos, el perfil y revisar mis avances. Lo que aprendí es que la IA puede escribir algo que suena bien para NOVA, pero cada dato tiene que poder rastrearse a la ficha o a los documentos de la materia, y eso lo tengo que revisar yo antes de defenderlo.

### Dudas que me quedaron

- ¿Como puedo usar wazuh para mi futura empresa y como acceder de forma remota?
