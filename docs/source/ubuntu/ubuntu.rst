ubuntu
======

**Instalacíon de Ubuntu 26.04.1 (Resolute Raccoon) en una PC de escritorio**.

**PASO 1:** Bajar la imagen del sistema operativo de la dirrección:

https://releases.ubuntu.com/resolute/

**PASO 2:** Crear un USB booteable con la imagen. 

Para crear una USB booteable con la imagen ISO de Ubuntu, necesitas una memoria USB (de preferencia de 8 GB o 16 GB; todo su contenido se 
borrará) y una herramienta para grabar la imagen, como el Creador de discos de arranque o **Rufus** ó siguiendo la Guía Oficial para Crear 
una 
Memoria USB de Arranque en **Ubuntu**.

**Desde Ubuntu (Creador de discos de arranque)**

1. Conecta la memoria USB y asegúrate de tener descargado el archivo .iso de Ubuntu.

2. Abre Creador de discos de arranque (Startup Disk Creator) desde el menú de aplicaciones.

3. Selecciona tu archivo .iso y elige la unidad USB correcta en el panel de dispositivos.

4. Haz clic en Crear disco de arranque, confirma la operación e ingresa tu contraseña si te lo pide.


**Desde Windows (con el sofware Rufus)**

1. Descarga el archivo .iso de Ubuntu y abre Rufus.

2. En Dispositivo, selecciona tu memoria USB.

3. En Elección de arranque, selecciona Disco o imagen ISO, haz clic en Seleccionar y elige la ISO de Ubuntu.

4. Revisa el esquema de partición (por lo general GPT para equipos modernos) y pulsa Empezar, aceptando el aviso de borrado de datos.

**PASO 3:** Instala Ubuntu desde el USB creado.

Arrancar desde la USB

1. Inserta la memoria USB en la computadora donde quieres probar o instalar Ubuntu y reiníciala.

2. Entra al menú de arranque (Boot Menu) pulsando repetidamente la tecla correspondiente según el fabricante (por ejemplo, ``F12``, ``F2``, ``F10`` o ``Esc`` al 
encender).

3. Elige tu memoria USB y presiona Enter.

4. Sigue lo que se te indica.





