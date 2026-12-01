# Diario - UD4: Tomcat

**Alumno:** Roberto Martín · 2.º DAW

---

## Qué he aprendido

* **Archivos de configuración.** He aprendido para qué sirve cada uno de los cuatro ficheros de `/etc/tomcat10`: `server.xml` define la estructura (puertos, conectores, motor y hosts), `web.xml` da los valores por defecto a todas las aplicaciones, `tomcat-users.xml` guarda usuarios y roles y `context.xml` es la configuración por defecto de cada contexto. También que los cambios en `server.xml` solo se aplican reiniciando el servicio.
* **Despliegue y proxy inverso.** Creé una aplicación JSP sencilla (`holamundo`), la empaqueté como WAR y vi cómo Tomcat la detecta en `webapps`, la descomprime y crea el contexto solo. Después la integré con Apache: con los módulos `proxy` y `proxy_http` y las directivas `ProxyPass` y `ProxyPassReverse`, la aplicación se encuentra en `https://gci.example.com/holamundo/`, con Apache en el puerto 443 y Tomcat en el 8080.
* **Seguridad.** He aprendido a dar acceso a Manager y Host Manager con los roles `manager-gui` y `admin-gui`, a restringir el acceso por IP con `RemoteAddrValve` en `manager.xml` y a activar HTTPS directamente en Tomcat con un keystore PKCS12 y un conector SSL en el puerto 8443.

Además, he visto la arquitectura de Tomcat (Catalina, Coyote y Jasper), cómo administrar aplicaciones y hosts virtuales desde el navegador y cómo ejecutar Tomcat en Docker montando el WAR con `-v`.

## Qué no entiendo

Lo que menos entiendo es cómo se relacionan los archivos de configuración entre sí.

## Qué es lo que más me ha gustado y qué es lo que menos

**Lo que más me ha gustado:** las pruebas de rendimiento con ApacheBench. Me gustó medir el servidor antes y después de tocar el conector (`maxThreads`, `maxConnections` y `acceptCount`) y ver los cambios en números: pasó de unas 1682 a unas 2089 peticiones por segundo, y el tiempo por petición bajó de 11,9 ms a 9,6 ms, sin ninguna petición fallida. Es una forma muy clara de comprobar que un ajuste sirve de verdad.

**Lo que menos me ha gustado:** configurar roles, usuarios y restricciones de seguridad. Hay que tocar varios sitios a la vez (`tomcat-users.xml`, `manager.xml`, el keystore y `server.xml`) y cualquier detalle pequeño puede dejarte sin acceso al panel. Además, las contraseñas de `tomcat-users.xml` están en texto plano si no se configura un cifrado aparte, lo que me parece poco cómodo y poco seguro.

## Qué más me gustaría saber relacionado con la Unidad

* **Desplegar una aplicación real con base de datos:** me gustaría probar con una aplicación de verdad que se conecte a una base de datos para ver cómo se usa Tomcat en un proyecto real.
