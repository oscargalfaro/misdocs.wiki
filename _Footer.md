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

ACTUALIZACIÓN DE VERSIÓN SISTEMA OPERATIVO UBUNTU:
Después de las actualizaciones



