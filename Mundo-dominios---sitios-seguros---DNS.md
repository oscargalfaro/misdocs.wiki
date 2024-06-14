**Procedimientos deploy sitios seguros**

**La experiencia en Cloudflare:**
***

https://dash.cloudflare.com/login

**Cloudflare** ayuda a los clientes con despliegues en la nube, haciendo que sus propiedades de Internet sean más rápidas, seguras y fiables. 
Cloudflare hace de proxy inverso* que se coloca delante de cualquier tipo de infraestructura en la nube

**¿Qué es un Proxy inverso?** Un proxy inverso es un servidor que se sitúa delante de los servidores web y reenvía las solicitudes del cliente (por ejemplo, el navegador web) a esos servidores web. Los proxies inversos suelen implementarse para ayudar a aumentar la seguridad, el rendimiento y la fiabilidad.

1) sacar cuenta en cloudflare para tener permiso dni , certificado digital , proxi , cache
e incluso cdn (content distribution network) sitio mas cercano para servir.
2) Enter your domain
  This will be the name of the space where you apply Cloudflare configurations and monitor impact on your website or application.
(colocar el sitio web) ejemplo: soemm.com.ar (continue)
3) Elección free
4)Se agrega sitio de dejamos que clouflare investigue todos los destinos finales que tiene actualmente el dominio. Dejamos los actuales registros A, cuestión de interceptar y enviar
a contabo cuando estemos listos
5) Agregamos también un registro A hacia sitio.soemm.com.ar que apunte a CONTABO	. Para poder trabajar lo antes posible. (sirviendo a modo de demo landing etc )
6) Copiamos los dns que ofrece clouflare y los trato de poner en NIC o que el titular los delgue