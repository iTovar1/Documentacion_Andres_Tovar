# Documentación técnica: redes informáticas

**Alumno:** Andrés Tovar Gómez  
**Curso:** 2.º SMIR  
**Tema:** Redes informáticas

## Introducción

Una **red informática** es un conjunto de dispositivos conectados entre sí para intercambiar información y compartir recursos. Estos dispositivos pueden ser ordenadores, teléfonos, impresoras, servidores y otros equipos.

Las redes están presentes en muchos lugares, como hogares, centros educativos y empresas. Gracias a ellas, podemos acceder a Internet, compartir archivos y utilizar servicios comunes. En esta documentación se explican sus elementos principales y algunos conceptos básicos.

## 1. Elementos principales de una red

Para que una red funcione, necesita dispositivos y medios de conexión que permitan enviar y recibir información.

- **Router:** conecta redes diferentes y dirige los datos entre ellas. Por ejemplo, puede conectar la red de una casa con Internet.
- **Switch:** conecta varios dispositivos dentro de una red local y envía las tramas hacia el puerto correspondiente cuando conoce su destino.
- **Punto de acceso:** permite que dispositivos inalámbricos, como portátiles y móviles, se conecten a la red mediante Wi-Fi.
- **Cable Ethernet:** es un medio físico que conecta equipos de red y permite transmitir datos por cable.

## 2. Tipos de redes

Las redes se pueden clasificar según el espacio geográfico que abarcan. Dos de los tipos más conocidos son la *LAN* y la *WAN*.

| Tipo de red | Significado | Ejemplo de uso |
| --- | --- | --- |
| LAN | Red de área local | La red de ordenadores de un aula o una casa. |
| WLAN | Red local inalámbrica | La conexión Wi-Fi de una vivienda. |
| WAN | Red de área amplia | Una red que conecta sedes situadas en distintas ciudades. |

Una **LAN** conecta dispositivos en un área limitada. Una **WLAN** es una red local que utiliza conexión inalámbrica. Por su parte, una **WAN** puede conectar redes que se encuentran a grandes distancias.

## 3. Pasos básicos para comprobar una conexión

1. **Revisar el cable o el Wi-Fi:** comprobar que el cable esté conectado o que el equipo esté unido a la red inalámbrica correcta.
2. **Comprobar la dirección IP:** verificar que el dispositivo haya recibido una dirección de red adecuada.
3. **Probar la puerta de enlace:** enviar una prueba de conexión al router o puerta de enlace de la red local.
4. **Probar una dirección externa:** comprobar si el equipo puede comunicarse con un dispositivo o servicio fuera de la red local.

### Ejemplo de comandos en Windows

En la consola de Windows se puede usar el siguiente comando para consultar la configuración de red:

```bash
ipconfig
```

También se puede usar `ping` para comprobar si un dispositivo responde. Por ejemplo:

```bash
ping 192.168.1.1
```

La dirección `192.168.1.1` es solo un ejemplo: la puerta de enlace real puede ser diferente. Para conocerla, se puede consultar el campo **Puerta de enlace predeterminada** en el resultado de `ipconfig`. Que un equipo no responda a `ping` tampoco significa siempre que esté desconectado, porque puede tener bloqueadas esas respuestas.

## 4. Imágenes explicativas

### Ejemplo de red local

El siguiente esquema representa una red sencilla con un router, un switch y dos ordenadores.

![Esquema de una red local con router, switch y dos ordenadores](imagenes/red-local.svg)

### Ejemplo de tipos de redes

El siguiente esquema muestra la relación entre una red local y una red de área amplia.

![Esquema de redes LAN y WAN](imagenes/lan-wan.svg)

## 5. Enlaces de interés

- [Cisco: qué es una red informática](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html).
- [Cisco: diferencias entre un switch y un router](https://www.cisco.com/site/us/en/learn/topics/small-business/network-switch-vs-router.html).

## 6. Recomendación de seguridad

Para proteger una red doméstica o de una pequeña empresa, es recomendable utilizar una contraseña Wi-Fi segura, mantener actualizado el router y revisar qué dispositivos están conectados.

## Conclusión

Las redes informáticas son esenciales para comunicar dispositivos y compartir información. Conocer la función de equipos como el router y el switch ayuda a comprender cómo se conectan los dispositivos y a identificar posibles problemas.

En mi opinión, aprender redes es importante porque se utilizan tanto en casa como en entornos profesionales. Además, saber realizar comprobaciones básicas puede ayudar a localizar fallos de conexión de forma más ordenada.