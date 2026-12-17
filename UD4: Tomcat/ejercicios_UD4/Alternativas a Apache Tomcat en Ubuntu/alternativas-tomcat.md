# Alternativas a Apache Tomcat en Ubuntu

**Autores:** Aarón Fuentes Casanova y Roberto Martín Martín\
**Alternativa instalada:** Eclipse Jetty 12.0.41\
**Sistema:** Ubuntu · **Java:** OpenJDK 21

------------------------------------------------------------------------

## 1. Resumen ejecutivo y cuadro comparativo

El objetivo de esta práctica es estudiar alternativas a Apache Tomcat
para ejecutar aplicaciones web Java. Se comparan Apache Tomcat, Eclipse
Jetty y WildFly como servidor empresarial Jakarta EE.

Tomcat y Jetty son contenedores web orientados a tecnologías como
Servlets, JSP y WebSocket. Tomcat destaca por su sencillez y madurez;
Jetty, por su arquitectura modular y flexible. WildFly ofrece una
plataforma empresarial más completa, con servicios adicionales de
Jakarta EE, aunque requiere más recursos y una administración más
avanzada.


| Característica | Apache Tomcat | Eclipse Jetty | WildFly |
|---|---|---|---|
| Alcance | Servlet, JSP y WebSocket | Servlet, JSP y WebSocket | Jakarta EE |
| Configuración | Archivos XML | Módulos, XML y archivos `.ini` | XML y subsistemas |
| Despliegue | WAR | WAR | WAR y EAR |
| Arquitectura | Contenedor web | Modular y ligero | Servidor empresarial |
| Ventaja principal | Sencillez y madurez | Flexibilidad y modularidad | Gran cantidad de servicios integrados |
| Cuándo no elegirlo | Si se necesitan servicios completos de Jakarta EE | Si se necesita una plataforma empresarial completa | Si solo se necesita alojar una aplicación web sencilla |
| Complejidad | Baja | Baja-media | Alta |


Para esta práctica se ha elegido **Eclipse Jetty 12.0.41**. Permite
desplegar aplicaciones WAR y activar únicamente las funcionalidades
necesarias. WildFly sería más adecuado si la aplicación necesitase una
plataforma empresarial completa.

## 2. Instalación y despliegue en Ubuntu

### 2.1. Comprobación del entorno y creación del usuario

Se comprobó la versión de Java:

``` bash
java --version
```

El entorno dispone de OpenJDK 21. Se creó un usuario de sistema
específico para ejecutar Jetty sin privilegios administrativos:

``` bash
sudo useradd --system \
  --home-dir /var/lib/jetty \
  --create-home \
  --shell /usr/sbin/nologin jetty

id jetty
```

La opción `/usr/sbin/nologin` impide iniciar una sesión interactiva,
pero permite que el servicio se ejecute bajo la identidad `jetty`. Es
una medida basada en el principio de mínimo privilegio.

### 2.2. Instalación de Jetty

Se utilizó Jetty 12.0.41. Se descargó en el directorio temporal, se
descomprimió y se movió a `/opt`:

``` bash
cd /tmp
wget https://repo.maven.apache.org/maven2/org/eclipse/jetty/jetty-home/12.0.41/jetty-home-12.0.41.tar.gz
tar -xzf jetty-home-12.0.41.tar.gz
sudo mv jetty-home-12.0.41 /opt/jetty
```

### 2.3. Preparación de JETTY_HOME y JETTY_BASE

Jetty separa la distribución de los datos propios de cada instancia:

-   **JETTY_HOME:** distribución y archivos del servidor. En esta
    instalación: `/opt/jetty`.
-   **JETTY_BASE:** configuración de la instancia, módulos habilitados y
    aplicaciones. En esta instalación: `/var/lib/jetty`.

Se preparó la base y se asignaron los permisos:

``` bash
sudo mkdir -p /var/lib/jetty
sudo chown -R jetty:jetty /var/lib/jetty
sudo chown -R root:root /opt/jetty
```

  Elemento                   Ruta
  -------------------------- ---------------------------
  JETTY_HOME                 `/opt/jetty`
  JETTY_BASE                 `/var/lib/jetty`
  Configuración de módulos   `/var/lib/jetty/start.d/`
  Aplicaciones desplegadas   `/var/lib/jetty/webapps/`
  Proyecto fuente del WAR    `/root/proyecto-jetty/`

### 2.4. Preparación de una aplicación WAR

Se creó una aplicación sencilla con un Servlet llamado `HolaJetty`, que
responde en `/hola` y muestra un mensaje de bienvenida. El Servlet
utiliza `@WebServlet("/hola")` y el descriptor `WEB-INF/web.xml` declara
la versión 6.0, compatible con Jakarta EE 10.

Se descargó la API Servlet 6.0.0 para compilar:

``` bash
cd /root/proyecto-jetty
wget https://repo.maven.apache.org/maven2/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.jar
mkdir -p WEB-INF/classes

javac -cp jakarta.servlet-api-6.0.0.jar \
  -d WEB-INF/classes \
  src/main/java/HolaJetty.java

cp src/main/webapp/WEB-INF/web.xml WEB-INF/

jar -cvf hola-jetty.war \
  -C src/main/webapp . \
  -C . WEB-INF/classes

jar -tf hola-jetty.war
```

El contenido del WAR incluía `WEB-INF/web.xml` y
`WEB-INF/classes/HolaJetty.class`.

### 2.5. Configuración de módulos y despliegue

Desde `/var/lib/jetty` se habilitaron el conector HTTP y el despliegue
de aplicaciones EE10:

``` bash
sudo -u jetty env \
  JETTY_HOME=/opt/jetty \
  JETTY_BASE=/var/lib/jetty \
  java -jar /opt/jetty/start.jar \
  --add-modules=http,ee10-deploy
```

También se habilitó el módulo de anotaciones, necesario para procesar
`@WebServlet`:

``` bash
sudo -u jetty env \
  JETTY_HOME=/opt/jetty \
  JETTY_BASE=/var/lib/jetty \
  java -jar /opt/jetty/start.jar \
  --add-modules=ee10-annotations
```

Los archivos de configuración de los módulos se generaron en
`/var/lib/jetty/start.d/`, entre ellos `http.ini`, `ee10-deploy.ini` y
`ee10-annotations.ini`.

Se copió el WAR al directorio de despliegue y se asignó al usuario
Jetty:

``` bash
sudo cp /root/proyecto-jetty/hola-jetty.war /var/lib/jetty/webapps/
sudo chown jetty:jetty /var/lib/jetty/webapps/hola-jetty.war
```

### 2.6. Arranque y comprobación

Desde `/var/lib/jetty` se inició el servidor:

``` bash
sudo -u jetty env \
  JETTY_HOME=/opt/jetty \
  JETTY_BASE=/var/lib/jetty \
  java -jar /opt/jetty/start.jar
```

El primer arranque falló porque Tomcat estaba utilizando el puerto 8080.
Se identificó y detuvo ese servicio, tras lo cual Jetty pudo iniciar
correctamente. Los mensajes de arranque confirmaron la detección de
`hola-jetty.war`, el contexto `/hola-jetty` y el conector HTTP en
`0.0.0.0:8080`.

La aplicación se verificó desde el navegador y mediante `curl`:

``` text
http://localhost:8080/hola-jetty/hola
```

``` bash
curl -i http://localhost:8080/hola-jetty/hola
```

Ambas pruebas mostraron la página «¡Hola, Eclipse Jetty!».

## 3. Equivalencias arquitectónicas y de configuración

Tomcat concentra buena parte de su configuración en `conf`
(`server.xml`, `web.xml` y `context.xml`). Jetty reparte la
configuración en dos niveles: `JETTY_HOME` (`/opt/jetty`) contiene la
distribución y los XML de referencia, mientras que `JETTY_BASE`
(`/var/lib/jetty`) contiene los módulos activados, las aplicaciones y
los registros. En lugar de editar un único XML, se activan módulos y se
ajustan sus propiedades.

### 3.1. Mapeo de archivos y conceptos

  ----------------------------------------------------------------------------------------------
  Concepto en Tomcat       Equivalente en Jetty                 Cómo se configura
  ------------------------ ------------------------------------ --------------------------------
  Conectores, puertos e    Módulos `http` y `server`, con       Puerto: `jetty.http.port`. Hilos
  hilos: `conf/server.xml` propiedades en                       máximos:
  (`Connector`,            `JETTY_BASE/start.d/*.ini`. XML de   `jetty.threadPool.maxThreads`.
  `Executor`)              referencia en `JETTY_HOME/etc/`.     Tiempo de inactividad:
                                                                `jetty.http.idleTimeout`.

  Valores por defecto:     `webdefault-ee10.xml` en             Define servlets por defecto,
  `conf/web.xml`           `JETTY_HOME/etc/` (el nombre depende tipos MIME, sesiones y archivos
                           del entorno EE).                     de bienvenida.

  Contexto:                No hay un único archivo global       Los recursos JNDI, como un
  `conf/context.xml` y     equivalente. Se puede configurar     `DataSource`, se declaran
  `META-INF/context.xml`   cada aplicación mediante             mediante configuración de
                           `webapps/<app>.xml` o                entorno y contexto.
                           `WEB-INF/jetty-web.xml`.             

  Despliegue: `webapps/`   `JETTY_BASE/webapps`, gestionada por El módulo supervisa la carpeta.
  (`autoDeploy`,           `ee10-deploy`.                       `holamundo.war` se publica bajo
  `unpackWARs`)                                                 `/holamundo` y `ROOT.war` bajo
                                                                `/`.

  Registros: `logs/` y     `JETTY_BASE/logs`, con los módulos   `requestlog` registra accesos y
  `AccessLogValve`         de registro correspondientes.        `console-capture` captura la
                                                                salida de consola. Con systemd
                                                                también se consulta
                                                                `journalctl`.

  Arranque: servicio       `java -jar $JETTY_HOME/start.jar`,   Los cambios que afectan al
  `tomcat10` y             desde `JETTY_BASE`, o servicio       servidor requieren reiniciar la
  `catalina.sh`            systemd propio.                      instancia o el servicio.
  ----------------------------------------------------------------------------------------------

Jetty no incluye aplicaciones equivalentes a Manager y Host Manager de
Tomcat. El despliegue habitual se realiza copiando el WAR a `webapps`;
los hosts virtuales se configuran mediante XML y módulos.

### 3.2. Comprobación de la estructura de la instancia

Se comprobó la organización de la instalación y los módulos activos:

``` bash
ls -l /opt/jetty | head -20
ls -l /var/lib/jetty
ls -l /var/lib/jetty/start.d
cat /var/lib/jetty/start.d/http.ini
```

La configuración efectiva (propiedades, módulos y XML cargados) se
consultó desde `JETTY_BASE`:

``` bash
cd /var/lib/jetty
sudo -u jetty java -jar /opt/jetty/start.jar --list-config
```

También se localizaron los archivos por defecto y se comprobaron las
carpetas de aplicaciones y registros:

``` bash
find /opt/jetty -name "webdefault*.xml"
ls -l /var/lib/jetty/webapps
ls -l /var/lib/jetty/logs
```

### 3.3. Cambio práctico: puerto HTTP de 8080 a 8085

En Tomcat se modifica el atributo `port` del `Connector` en
`server.xml`. En Jetty se cambia la propiedad `jetty.http.port` del
módulo HTTP.

Primero se hizo una copia de seguridad:

``` bash
cp /var/lib/jetty/start.d/http.ini ~/http.ini.bak
```

Se localizó la propiedad:

``` bash
grep -n "jetty.http.port" /var/lib/jetty/start.d/http.ini
```

Si no aparece, se puede buscar en toda la instancia:

``` bash
grep -R "jetty.http.port" /var/lib/jetty
```

Se editó el archivo:

``` bash
sudo nano /var/lib/jetty/start.d/http.ini
```

Se quitó el comentario de la propiedad, si lo tenía, y se estableció:

``` ini
jetty.http.port=8085
```

Se comprobó el valor y se reinició el servicio:

``` bash
grep -n "jetty.http.port" /var/lib/jetty/start.d/http.ini
sudo systemctl restart jetty
sudo systemctl status jetty --no-pager
```

Finalmente, se comprobó el puerto y la respuesta de la aplicación:

``` bash
sudo ss -tlnp | grep java
curl -I http://localhost:8085/holamundo/
```

La respuesta HTTP en el puerto 8085 confirmó que el cambio se había
aplicado correctamente. Como ajuste adicional, el máximo de hilos
---equivalente a `maxThreads` de Tomcat--- se puede controlar con
`jetty.threadPool.maxThreads`, definido en el archivo `.ini` del módulo
`server`.

### 3.4. Medición básica: arranque y memoria frente a Tomcat

Se comparó el tiempo aproximado de arranque y la memoria residente (RSS)
del proceso Java en reposo y tras una petición, tanto en Jetty como en
Tomcat 10. Las pruebas se realizaron en la misma máquina virtual, con
Java 21 y la misma aplicación de prueba (`holamundo`). Cada servidor se
midió con el otro detenido.

Se utilizó el siguiente script `medir.sh`, que reinicia el servicio,
mide el tiempo hasta que el puerto responde y obtiene la memoria RSS del
proceso principal:

``` bash
#!/bin/bash
# Uso: ./medir.sh <servicio> <puerto> <url>

SERVICIO=$1
PUERTO=$2
URL=$3

rss() {
  PID=$(systemctl show -p MainPID --value "$SERVICIO")
  ps -o rss= -p "$PID" | awk '{printf "%.1f MB", $1/1024}'
}

sudo systemctl restart "$SERVICIO"
INICIO=$(date +%s.%N)
until (echo > /dev/tcp/127.0.0.1/"$PUERTO") 2>/dev/null; do
  sleep 0.1
done
FIN=$(date +%s.%N)

echo "Arranque (hasta que el puerto responde): $(awk "BEGIN{printf \"%.2f\", $FIN-$INICIO}") s"

sleep 60
echo "RSS en reposo: $(rss)"

curl -s -o /dev/null "$URL"
sleep 5
echo "RSS tras una petición: $(rss)"
```

Se preparó el script:

``` bash
chmod +x medir.sh
```

Medición de Jetty, con Tomcat detenido:

``` bash
sudo systemctl stop tomcat10
~/medir.sh jetty 8085 http://localhost:8085/holamundo/
```

Medición de Tomcat, con Jetty detenido:

``` bash
sudo systemctl stop jetty
~/medir.sh tomcat10 8080 http://localhost:8080/holamundo/
```

Como referencia adicional, se consultaron los registros de arranque:

``` bash
sudo journalctl -u jetty --since "10 minutes ago" --no-pager | grep -i "started"
sudo journalctl -u tomcat10 --since "10 minutes ago" --no-pager | grep "Server startup"
```

Si los registros de Jetty no aparecen en `journalctl`, también se pueden
buscar en `/var/lib/jetty/logs`. Al terminar las mediciones, se deben
dejar los servicios en el estado en el que estaban antes de la prueba.

### 3.5. Resultados

  Métrica                         Jetty 12.0.41   Tomcat 10
  ----------------------------- --------------- -----------
  Versión de Java                            21          21
  Tiempo de arranque (script)            1,39 s      1,66 s
  RSS en reposo                        117,7 MB    223,6 MB
  RSS tras una petición                120,4 MB    225,7 MB

En este entorno de pruebas, Jetty tardó aproximadamente **1,39
segundos** en quedar disponible, frente a los **1,66 segundos** de
Tomcat. La diferencia fue de unos 0,27 segundos a favor de Jetty.

Jetty utilizó **117,7 MB en reposo** y **120,4 MB después de una
petición**. Tomcat utilizó **223,6 MB en reposo** y **225,7 MB después
de una petición**.

Por tanto, en esta prueba concreta Jetty presentó un menor tiempo de
arranque y un consumo RSS inferior. Los resultados corresponden a la
máquina virtual, versiones, configuración y aplicación utilizadas; no
son valores universales para cualquier instalación o carga de trabajo.

## 4. Criterios de decisión

La elección del servidor depende de las necesidades de la aplicación,
las tecnologías utilizadas y la complejidad que se esté dispuesto a
administrar.

### Mantener Apache Tomcat

Tomcat es una buena elección cuando:

-   La aplicación utiliza principalmente Servlets, JSP y WebSocket.
-   Se busca una solución conocida, sencilla y madura.
-   La infraestructura existente ya está preparada para Tomcat.
-   No se necesitan todos los servicios de una plataforma Jakarta EE
    empresarial.

Su sencillez y madurez lo convierten en una opción adecuada para
aplicaciones web Java tradicionales.

### Optar por Eclipse Jetty

Jetty resulta interesante cuando:

-   Se necesita un contenedor web ligero y modular.
-   Se desea activar únicamente las funcionalidades necesarias mediante
    módulos.
-   Se quiere separar la distribución de la configuración de cada
    instancia mediante `JETTY_HOME` y `JETTY_BASE`.
-   Se van a desplegar aplicaciones WAR compatibles con el entorno EE
    configurado.

En esta práctica se ha comprobado que Jetty 12.0.41 puede ejecutar una
aplicación basada en Jakarta Servlet 6.0 mediante `ee10-deploy`, junto
con el soporte de anotaciones necesario. Además, en las mediciones de
esta máquina virtual presentó un menor tiempo de arranque y consumo RSS
que Tomcat 10. Este resultado es una referencia del entorno probado, no
una garantía de rendimiento en producción.

### Escalar a un servidor Jakarta EE completo

Un servidor como WildFly es más adecuado cuando:

-   La aplicación necesita servicios y especificaciones de una
    plataforma Jakarta EE completa.
-   Se requieren más capacidades empresariales integradas que las
    ofrecidas por un contenedor web.
-   La aplicación tiene una arquitectura empresarial compleja y necesita
    servicios adicionales del servidor.

Esta mayor funcionalidad implica también una administración más avanzada
y, en general, un mayor consumo de recursos que una solución web más
ligera.

### Conclusión

No existe un servidor que sea la mejor opción para todos los proyectos.
Tomcat es una alternativa sencilla y madura; Jetty destaca por su
modularidad y flexibilidad; y WildFly está orientado a aplicaciones que
necesitan una plataforma empresarial completa.

La instalación y las pruebas realizadas demuestran que Jetty puede
desplegar correctamente aplicaciones WAR basadas en Jakarta Servlet 6.0
en Ubuntu. En el entorno medido, también presentó un menor tiempo de
arranque y consumo RSS que Tomcat 10. La decisión final debe basarse en
los requisitos funcionales, el rendimiento medido en el entorno real y
la complejidad de administración que el equipo pueda asumir.
