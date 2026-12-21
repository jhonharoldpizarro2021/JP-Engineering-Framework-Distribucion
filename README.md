# JP Engineering Framework · Distribución

**RC12 cifrada, Windows x64.** Este ejecutable arranca el mismo menú de
la RC12 de JPEF. Requiere Git for Windows y Docker Desktop con contenedores Linux.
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
originales de la RC12, incluida su licencia, se conservan dentro del paquete.
El binario de prueba no tiene firma Authenticode.

Pruebas realizadas: licencia válida, vencida, ausente y alterada; contenido
cifrado alterado y menú con Docker simulado. La validación real en Windows con
Docker Desktop sigue pendiente.

### RC12

Los sitios nuevos de WordPress y WooCommerce exponen su código editable en la carpeta app/ de cada entorno. La base y la caché siguen en Docker. Incluye los validadores HTTP requeridos por los instaladores. Los proyectos ya creados no se convierten ni se borran.

Fuente: revisión privada `0c8a3acac411c7fa5654459dcd6f17b814a8477d`.
