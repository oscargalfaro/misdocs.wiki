**Primer procedimiento:**

**Actualización de Sistema Linux Ubuntu**

**lsb_release -a**  Este comando mostrará información detallada sobre la versión de Ubuntu instalada, incluyendo el número de versión y el nombre en código.

**apt list --upgradable** Este comando mostrará una lista de paquetes que están disponibles para ser actualizados

**uname -a** Este comando mostrará información sobre el kernel en uso, incluyendo la versión y la arquitectura.

**sudo apt update** Este comando actualizará la lista de paquetes disponibles para su instalación y te mostrará si hay actualizaciones pendientes.

**sudo apt upgrade** Este comando actualizará todos los paquetes instalados en tu sistema a las versiones más recientes disponibles en los repositorios. Antes de realizar la actualización, es posible que desee ejecutar sudo apt update para asegurarse de que tiene la información de paquetes más reciente.

sudo apt-get dist-upgrade es un comando válido para actualizar los paquetes en Ubuntu, incluyendo el kernel y otros paquetes del sistema operativo. Este comando realiza actualizaciones más extensas que sudo apt upgrade.

**Actualización del Kernel:**
   **apt-get dist-upgrade**

**Consulta a ChatGPT:**
https://chatgpt.com
**Aquí tienes una breve explicación de la diferencia entre apt upgrade y apt-get dist-upgrade:**

**apt upgrade**: Este comando actualiza los paquetes instalados en el sistema a sus versiones más recientes, pero no instala paquetes nuevos o elimina paquetes existentes si eso requiere cambiar la lista de paquetes a instalar. En otras palabras, solo actualiza los paquetes existentes.

**apt-get dist-upgrade**: Este comando también actualiza los paquetes instalados, pero tiene la capacidad de instalar o eliminar paquetes nuevos si es necesario para resolver dependencias. Es útil para realizar actualizaciones de distribución completas, lo que incluye actualizar a nuevas versiones de paquetes y, a veces, incluso a nuevas versiones de Ubuntu.

Si estás buscando actualizar todos los paquetes, incluido el kernel, y estás dispuesto a permitir cambios en la lista de paquetes, sudo apt-get dist-upgrade es una buena opción. Sin embargo, ten en cuenta que puede haber casos en los que necesites revisar cuidadosamente los cambios propuestos antes de confirmar la actualización, especialmente si hay paquetes importantes que se están agregando o eliminando.

nota: se debe reiniciar el servicio / VPS / SEVIDOR: 
**sudo reboot**


Después de las actualizaciones realizar copia del sistema operativo
Snapshot 
de archivos ZFS, o btrfs subvolume snapshot para sistemas de archivos Btrfs. Aquí tienes ejemplos para cada uno:
### TODO: SE DEBE INGRESAR PROCEDIMIENTO DE SNAPSHOT

**ACTUALIZACIÓN DE VERSIÓN SISTEMA OPERATIVO UBUNTU:**

**sudo do-release-upgrade** El comando sudo do-release-upgrade en Ubuntu se utiliza para actualizar el sistema a una nueva versión de Ubuntu. Este comando es específicamente diseñado para facilitar la actualización entre versiones principales de Ubuntu, como de una versión LTS a otra LTS o de una versión no LTS a la siguiente versión no LTS.

Cuando ejecutas sudo do-release-upgrade, el sistema comprueba si hay una nueva versión de Ubuntu disponible. Si hay una nueva versión disponible y cumples con los requisitos necesarios (por ejemplo, tener suficiente espacio en disco y una conexión a internet estable), el comando guiará el proceso de actualización, descargará los paquetes necesarios, realizará cambios en la configuración del sistema según sea necesario y, finalmente, te preguntará si deseas proceder con la actualización.

Durante el proceso de actualización, se pueden hacer preguntas al usuario para confirmar ciertas acciones, como la eliminación de paquetes obsoletos o la aceptación de cambios en archivos de configuración. Es importante revisar estas preguntas cuidadosamente antes de confirmar la actualización.

Es recomendable realizar una copia de seguridad completa del sistema antes de ejecutar sudo do-release-upgrade para evitar la pérdida de datos en caso de cualquier problema durante la actualización.




