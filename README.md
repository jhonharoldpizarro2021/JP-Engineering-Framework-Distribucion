# JP Engineering Framework · Distribución

Piloto **2.1.0-alpha.1**, Windows x64. Crea una demo navegable de PHP con Apache. No incluye los generadores de WordPress, WooCommerce, Laravel ni Bagisto.

Con Docker Desktop abierto (contenedores Linux) y conexión a Internet, pega esta línea en Git Bash:

```bash
git clone https://github.com/jhonharoldpizarro2021/JP-Engineering-Framework-Distribucion.git && cd JP-Engineering-Framework-Distribucion && ./jpef.exe
```

Abre la dirección que imprime la consola y revisa **Inicio**, **Datos demo** y **Guía**. Para probar la reutilización sin sobreescribir el primer entorno, desde el clon ejecuta `./jpef.exe -proyecto demo-php-2`. Si la versión oficial no cambió, debe indicar que reutilizó la base. Los entornos se generan bajo `entornos/`, dentro del clon.

El repositorio incluye el binario y la licencia de prueba. No requiere ZIP, compilador, GitHub CLI ni credenciales de GitHub. La licencia de prueba vence el **28 de diciembre de 2026 a las 15:08 de Colombia (20:08:17 UTC)**. No es una licencia de producción.

© 2026 Jhon Harold Pizarro. Se autoriza ejecutar este binario para evaluar la demo. La distribución binaria de este módulo Go se ofrece bajo términos separados de la GPL del framework original. No contiene el código fuente ni la clave privada de firma. El binario piloto no tiene firma Authenticode.
