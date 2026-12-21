# JP Engineering Framework · Distribución

Piloto **2.1.0-alpha.1**, Windows x64. Crea una demo navegable de PHP con Apache. No incluye los generadores de WordPress, WooCommerce, Laravel ni Bagisto.

## Primera prueba en Windows, desde Git Bash

Abre Docker Desktop con contenedores Linux. Para un clon nuevo en la estación de pruebas, pega esta línea desde cualquier carpeta. El destino será `D:\Road_to_Software_Architect_2030\JP-Engineering-Framework-Distribucion`, **al lado de** `JPEF-pruebas`, no dentro:

```bash
cd /d/Road_to_Software_Architect_2030 && git clone https://github.com/jhonharoldpizarro2021/JP-Engineering-Framework-Distribucion.git JP-Engineering-Framework-Distribucion && cd JP-Engineering-Framework-Distribucion && ./jpef.exe
```

En otro computador, reemplaza únicamente `/d/Road_to_Software_Architect_2030` por la ruta de una carpeta de trabajo que ya exista y que no esté dentro de otro repo.

Abre la URL que imprime la consola. Verifica **Inicio**, **Datos demo** y **Guía**. Los entornos quedan en `entornos/`, dentro del clon.

## Si el clon quedó dentro de JPEF-pruebas

**Solo si todavía no ejecutaste el piloto** y no existe una copia al lado de `JPEF-pruebas`, mueve el clon sin descargarlo otra vez y arranca:

```bash
cd /d/Road_to_Software_Architect_2030 && test ! -e JP-Engineering-Framework-Distribucion && mv JPEF-pruebas/JP-Engineering-Framework-Distribucion . && cd JP-Engineering-Framework-Distribucion && ./jpef.exe
```

Si ya ejecutaste el piloto en la ubicación original, no muevas esa carpeta: Docker puede depender de esa ruta. Para probar desde la ubicación correcta sin tocar la anterior, usa el comando de clon nuevo de la sección anterior.

## Si el clon ya está en la ruta correcta

Pega esta línea para crear un entorno nuevo sin sobreescribir el primero. Si la versión oficial no cambió, el generador debe indicar que reutilizó la base:

```bash
cd /d/Road_to_Software_Architect_2030/JP-Engineering-Framework-Distribucion && ./jpef.exe -proyecto "demo-php-$(date +%Y%m%d-%H%M%S)"
```

El repositorio incluye el binario y la licencia de prueba. No requiere ZIP, compilador, GitHub CLI ni credenciales de GitHub. La licencia de prueba vence el **28 de diciembre de 2026 a las 15:08 de Colombia (20:08:17 UTC)**. No es una licencia de producción.

© 2026 Jhon Harold Pizarro. Se autoriza ejecutar este binario para evaluar la demo. La distribución binaria de este módulo Go se ofrece bajo términos separados de la GPL del framework original. No contiene el código fuente ni la clave privada de firma. El binario piloto no tiene firma Authenticode.
