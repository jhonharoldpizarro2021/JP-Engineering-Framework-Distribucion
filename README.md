# JP Engineering Framework · Distribución

**RC13 cifrada, Windows x64.** Este ejecutable arranca el mismo menú de
la RC13 de JPEF. Requiere Git for Windows y Docker Desktop con contenedores Linux.
No hace falta Go, GitHub CLI, un servidor de licencias ni un ZIP.

## Prueba desde cero

En Git Bash, desde la carpeta de trabajo elegida, con Docker Desktop abierto:

```bash
git clone https://github.com/jhonharoldpizarro2021/JP-Engineering-Framework-Distribucion.git JP-Engineering-Framework && cd JP-Engineering-Framework && ./jpef.exe
```

Para la estación de pruebas de Jhon, con carpeta nueva en cada intento:

```bash
cd /d/Road_to_Software_Architect_2030 && destino="JP-Engineering-Framework-Distribucion-CEO-$(date +%Y%m%d-%H%M%S)" && git clone https://github.com/jhonharoldpizarro2021/JP-Engineering-Framework-Distribucion.git "$destino" && cd "$destino" && ./jpef.exe
```

El ejecutable usa automáticamente `jpef.lic` junto a él. La licencia de
evaluación dura **20 minutos desde que se emite**, no desde la clonación. Si ya
venció, se necesita una licencia vigente del propietario. Crea un entorno con un
nombre nuevo para evitar reutilizar recursos Docker de pruebas anteriores.

## Alcance

Este repo no contiene las llaves del propietario, el emisor ni archivos de código
en claro. El paquete cifrado está dentro del ejecutable; una licencia habilita su
apertura local. El vencimiento no elimina copias efectuadas antes. Los avisos
originales de la RC13, incluida su licencia, se conservan dentro del paquete.
El binario de prueba no tiene firma Authenticode.

Pruebas realizadas: licencia válida, vencida, ausente y alterada; contenido
cifrado alterado y menú con Docker simulado. La validación real en Windows con
Docker Desktop sigue pendiente.

### RC13

Los sitios nuevos de WordPress y WooCommerce exponen su código editable en la carpeta app/ de cada entorno. MariaDB y los volúmenes de clientes siguen en Docker. Incluye los validadores HTTP requeridos por los instaladores. Los proyectos ya creados no se convierten ni se borran.

Fuente: revisión privada `ffeb2ddcb407bf3a6dfdb0ba7f9c4c04eedb97ed`; el índice unificado quedó en el siguiente commit documental privado, `6a81de5b2de96d540a6a86199c30c6d270f3dc99`.

### Descargas reutilizables
Al crear un entorno de WordPress, WooCommerce, Laravel o Bagisto, revisa la carpeta `bases/` al lado de `jpef.exe` y la ruta que imprime el registro. No borres esa carpeta entre instalaciones de prueba si quieres medir reutilización. Los archivos editables van a `03 Proyectos/generated/custom/<nombre>/app/`; las imágenes del sistema siguen en Docker. Esta candidata no cambia ni borra los entornos previos.
