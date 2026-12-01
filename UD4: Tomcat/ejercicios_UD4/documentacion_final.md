# Tomcat: documentación final

## Índice

1. [Arquitectura básica de Tomcat](#1-arquitectura-básica-de-tomcat)
2. [Configuración del servidor](#2-configuración-del-servidor)
3. [Integración con servidor web](#3-integración-con-servidor-web)
4. [Seguridad aplicada](#4-seguridad-aplicada)
5. [Pruebas de rendimiento](#5-pruebas-de-rendimiento)
6. [Recomendaciones de administración](#6-recomendaciones-de-administración)
7. [Despliegue en contenedores](#7-despliegue-en-contenedores)

---

## 1. Arquitectura básica de Tomcat

**Apache Tomcat** es un contenedor de servlets y JSP. Se ha instalado con el paquete `tomcat10` de Ubuntu, por lo que sus componentes se reparten en varios directorios del sistema.

### 1.1 Componentes principales

| Componente | Función | Ubicación |
|---|---|---|
| **Catalina** | Núcleo de Tomcat. Gestiona los contenedores (Engine, Host y Context) y despliega las aplicaciones. | `catalina.jar`, en `/usr/share/tomcat10/lib` |
| **Coyote** | Conector que recibe las peticiones HTTP (puerto 8080) y las pasa a Catalina. | Se configura en `/etc/tomcat10/server.xml` |
| **Jasper** | Motor JSP. Compila cada página a un servlet. | Resultado en `/var/lib/tomcat10/work` |
| **Manager** y **Host Manager** | Aplicaciones web para administrar aplicaciones y hosts virtuales. | `/usr/share/tomcat10-admin` |

### 1.2 Directorios

| Directorio | Contenido | Ruta en Ubuntu |
|---|---|---|
| `bin` | Scripts | `/usr/share/tomcat10` |
| `lib` | Librerías | `/usr/share/tomcat10` |
| `conf` | Configuración | `/etc/tomcat10` |
| `webapps` | Aplicaciones | `/var/lib/tomcat10` |
| `logs` | Registros | `/var/log/tomcat10` |

### 1.3 Recorrido de una petición

1. La petición entra por **Coyote**.
2. **Catalina** la dirige por la jerarquía **Engine → Host → Context → Servlet**.
3. La respuesta sale de nuevo por **Coyote** hacia el cliente.

---

## 2. Configuración del servidor

La configuración de Tomcat reside en cuatro archivos de `/etc/tomcat10` (la carpeta `conf` de la instancia, `/var/lib/tomcat10/conf`, apunta a esa misma ubicación).

### 2.1 `server.xml`: configuración principal

Define la estructura de Tomcat: puertos, conectores, motor, hosts virtuales y autenticación. Es lo primero que lee Tomcat al arrancar y los cambios solo se aplican reiniciando el servicio.

| Elemento | Qué configura |
|---|---|
| `Server` | Elemento raíz. Puerto de parada (8005) y comando de cierre. |
| `Listener` | Reacciona a eventos del ciclo de vida (versiones, seguridad, fugas de memoria). |
| `GlobalNamingResources` | Recursos globales, como `UserDatabase`, que apunta a `tomcat-users.xml`. |
| `Service` | Agrupa conectores con un motor. |
| `Connector` | Es Coyote: puerto, protocolo, `connectionTimeout`, `redirectPort`. Permite activar HTTPS o AJP. |
| `Executor` | Grupo de hilos compartido (opcional). |
| `Engine` | Es Catalina: `name="Catalina"` y `defaultHost="localhost"`. |
| `Realm` | Sistema de autenticación (`UserDatabaseRealm`). |
| `Host` | Host virtual: `name`, `appBase="webapps"`, `unpackWARs`, `autoDeploy`. |
| `Valve` | Procesa las peticiones en cadena, como `AccessLogValve`. |

### 2.2 `web.xml`: descriptor de despliegue global

Contiene los valores por defecto de **todas** las aplicaciones. Cada aplicación puede tener su propio `WEB-INF/web.xml`, que amplía o sustituye al global.

| Elemento | Qué configura |
|---|---|
| `servlet` / `servlet-mapping` | Servlets y URL que atienden. Destacan `default` (ficheros estáticos) y `jsp` (Jasper, para `*.jsp` y `*.jspx`). |
| `filter` / `filter-mapping` | Filtros aplicados a las peticiones. |
| `listener` | Clases que reaccionan a eventos de la aplicación. |
| `session-config` | Duración de las sesiones (30 minutos por defecto) y cookies. |
| `mime-mapping` | Extensiones y tipos MIME. |
| `welcome-file-list` | Ficheros mostrados al pedir un directorio. |
| `error-page` | Páginas de error por código HTTP o excepción. |
| `security-constraint`, `login-config`, `security-role` | Protección de recursos con autenticación y roles. |

### 2.3 `tomcat-users.xml`: usuarios y roles

Base de datos de usuarios, contraseñas y roles (`UserDatabase`) que usa el `Realm` de `server.xml`. Por defecto no hay ningún usuario activo.

| Elemento | Qué configura |
|---|---|
| `role` | Declara un rol. |
| `user` | Usuario, contraseña y roles. |
| `group` | Agrupa roles (opcional). |

Roles de las aplicaciones de administración: `manager-gui`, `manager-script`, `manager-jmx`, `manager-status` (Manager) y `admin-gui`, `admin-script` (Host Manager).

### 2.4 `context.xml`: configuración de contexto por defecto

Configuración por defecto de cada aplicación web. Una aplicación puede definir la suya en `META-INF/context.xml` o en `conf/Catalina/localhost/<aplicación>.xml`.

| Elemento | Qué configura |
|---|---|
| `Context` | Elemento raíz (`reloadable`, `crossContext`). |
| `WatchedResource` | Ficheros cuya modificación recarga la aplicación. |
| `Resource` | Recursos JNDI, como un *DataSource*. |
| `Manager` | Gestión y persistencia de sesiones. |
| `Valve` | Filtros de petición, como `RemoteCIDRValve`. |
| `Environment` y `Parameter` | Variables y parámetros para las aplicaciones. |

### 2.5 Relación entre los archivos

1. Al arrancar, Tomcat lee `server.xml`.
2. `server.xml` declara `UserDatabase` (`conf/tomcat-users.xml`) y un `Realm` que lo usa, por lo que depende de `tomcat-users.xml` para autenticar.
3. El `Host` (`appBase="webapps"`) despliega las aplicaciones de `webapps/`.
4. `context.xml` se aplica a todos los contextos y cada aplicación puede ampliarlo o sustituirlo.
5. `web.xml` da los valores por defecto a todas las aplicaciones; los roles que exige una aplicación (`auth-constraint`) se comprueban contra `tomcat-users.xml`.
6. `WatchedResource` en `context.xml` apunta a los `web.xml`: si cambian, la aplicación se recarga.

### 2.6 Despliegue de una aplicación

Se creó una aplicación JSP sencilla, `holamundo`, y se empaquetó como `holamundo.war`. Al copiarlo en `webapps`, Tomcat lo detecta, lo descomprime en una carpeta con el mismo nombre, crea el contexto y lo deja listo para recibir peticiones. La aplicación es accesible en `http://localhost:8080/holamundo` y muestra «¡Hola Mundo!».

---

## 3. Integración con servidor web

Se ha integrado Tomcat con Apache mediante un proxy inverso. Apache ya estaba instalado y configurado de una práctica anterior; se detuvo Nginx para evitar conflictos con el puerto 80.

### 3.1 Configuración

1. Se habilitaron los módulos `proxy` y `proxy_http` de Apache.
2. En el VirtualHost HTTPS de `gci.example.com` se añadieron las directivas `ProxyPass` y `ProxyPassReverse` para reenviar las peticiones de `/holamundo/` a Tomcat (puerto 8080).

```apache
ProxyPass        /holamundo/ http://localhost:8080/holamundo/
ProxyPassReverse /holamundo/ http://localhost:8080/holamundo/
```

### 3.2 Verificación

Se comprobó con `curl` que la respuesta contenía el HTML de la aplicación y, desde el navegador, que `https://gci.example.com/holamundo/` mostraba correctamente el mensaje de bienvenida.

### 3.3 Funcionamiento interno

1. El navegador envía una petición HTTPS a Apache.
2. Apache la recibe en el puerto 443.
3. Los módulos `proxy` y `proxy_http` la reenvían a Tomcat.
4. Tomcat la recibe en el puerto 8080 y procesa la aplicación.
5. Tomcat devuelve la respuesta a Apache.
6. Apache entrega el contenido al navegador mediante HTTPS.

### 3.4 Ventajas de esta arquitectura

- Apache gestiona HTTPS en el puerto estándar, de modo que Tomcat no necesita exponerse directamente.
- Un único punto de entrada puede servir varias aplicaciones o backends.

---

## 4. Seguridad aplicada

### 4.1 Usuarios y roles

En `tomcat-users.xml` se definieron los roles y el usuario `admin`:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>

<user username="admin"
      password="contraseña"
      roles="manager-gui,admin-gui"/>
```

Tras reiniciar Tomcat, el acceso a `http://localhost:8080/manager/html` solicita usuario y contraseña, y con las credenciales configuradas se accede al panel.

### 4.2 Restricción de acceso por IP

En `/etc/tomcat10/Catalina/localhost/manager.xml` se añadió una restricción con `RemoteAddrValve`: se permite el acceso desde la propia máquina y se bloquean las conexiones desde otras direcciones IP.

### 4.3 HTTPS en Tomcat

1. Se generó un almacén de claves (*keystore*) en formato **PKCS12**.
2. En `server.xml` se configuró un conector SSL en el puerto **8443**, que permite conexiones HTTPS directamente a Tomcat.
3. Se verificó el acceso a `https://localhost:8443/manager/html`: conexión cifrada y solicitud de credenciales.

### 4.4 Resumen de medidas

| Medida | Dónde se aplica | Efecto |
|---|---|---|
| Autenticación con roles | `tomcat-users.xml` | Solo usuarios autorizados acceden a Manager y Host Manager. |
| Restricción por IP | `manager.xml` (`RemoteAddrValve`) | Solo se accede desde la propia máquina. |
| Cifrado HTTPS | `server.xml` (puerto 8443) y Apache (443) | Las comunicaciones viajan cifradas. |

---

## 5. Pruebas de rendimiento

Se usó **ApacheBench** (`ab`), que simula peticiones simultáneas y mide el rendimiento.

```bash
sudo apt install apache2-utils -y
ab -V
```

### 5.1 Metodología

Se hizo una prueba antes y otra después de modificar la configuración, con los mismos parámetros para poder compararlas:

```bash
ab -n 1000 -c 20 -k http://localhost:8080/holamundo/ > antes.txt
ab -n 1000 -c 20 -k http://localhost:8080/holamundo/ > despues.txt
```

- `-n 1000`: número total de peticiones.
- `-c 20`: peticiones simultáneas.
- `-k`: mantiene las conexiones abiertas (Keep-Alive).

Métricas principales: *Requests per second*, *Time per request*, *Transfer rate* y *Failed requests*.

### 5.2 Ajuste del conector

Se modificó el conector del puerto 8080 en `/etc/tomcat10/server.xml`:

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="15000"
           maxThreads="250"
           maxConnections="10000"
           acceptCount="150"
           redirectPort="8443" />
```

| Parámetro | Función |
|---|---|
| `maxThreads` | Máximo de hilos que atienden peticiones simultáneamente. |
| `maxConnections` | Máximo de conexiones que acepta el conector. |
| `acceptCount` | Máximo de conexiones pendientes de ser atendidas. |
| `connectionTimeout` | Tiempo máximo de espera de datos (ms). |

Tras `sudo systemctl restart tomcat10` y comprobar el servicio con `systemctl status`, se repitió la prueba.

### 5.3 Comparación de resultados

| Métrica | Antes | Después |
|---|---|---|
| Requests per second | 1682.52 #/sec | 2089.58 #/sec |
| Time per request (media por petición) | 11.887 ms | 9.571 ms |
| Time per request (entre todas las peticiones concurrentes) | 0.594 ms | 0.479 ms |
| Transfer rate | 691.74 KB/s | 859.04 KB/s |
| Time taken for tests | 0.594 s | 0.479 s |
| Failed requests | 0 | 0 |
| Petición más lenta | 152 ms | 116 ms |

**Sobre las dos mediciones de *Time per request*:** la primera es el tiempo medio que tarda cada petición desde el punto de vista del cliente (con 20 conexiones simultáneas equivale a 20 × el segundo valor). La segunda es el tiempo medio contando todas las conexiones a la vez y es el inverso de *Requests per second*.

---

## 6. Recomendaciones de administración

**Seguridad**

- Usar contraseñas robustas, no las de ejemplo. Las contraseñas de `tomcat-users.xml` están en texto plano salvo que se configure un `CredentialHandler` con cifrado.
- Asignar a cada usuario solo los roles necesarios.
- Restringir Manager y Host Manager por IP y accederlos preferentemente por HTTPS.
- Usar certificados válidos en producción (el del keystore de la práctica es solo de pruebas).
- Mantener Tomcat y Java actualizados.

**Configuración**

- Hacer copia de los ficheros de `/etc/tomcat10` antes de modificarlos.
- Recordar que los cambios en `server.xml` requieren reiniciar el servicio.
- Ajustar `maxThreads`, `maxConnections` y `acceptCount` según la carga real, midiendo antes y después con ApacheBench.

**Operación**

- Gestionar el servicio con `systemctl` (`restart`, `status`) y comprobar el estado tras cada cambio.
- Revisar los registros en `/var/log/tomcat10` y el `AccessLogValve`.
- Usar Manager para desplegar, recargar, parar, arrancar y replegar aplicaciones sin acceder al servidor.
- Usar Host Manager para crear y administrar hosts virtuales.
- Poner Apache (u otro servidor web) como proxy inverso delante de Tomcat.

### 6.1 Herramientas de administración

**Manager** (`http://localhost:8080/manager/html`, rol `manager-gui`):

| Función | Descripción |
|---|---|
| Desplegar | Despliega aplicaciones mediante archivos WAR. |
| Recargar | Reinicializa una aplicación. |
| Parar | Detiene una aplicación sin eliminarla. |
| Arrancar | Inicia una aplicación detenida. |
| Replegar | Elimina una aplicación del servidor. |

**Host Manager** (`http://localhost:8080/host-manager/html`, rol `admin-gui`) permite crear, consultar, iniciar, detener y eliminar hosts virtuales. Como prueba se creó un host con estos valores:

| Parámetro | Valor |
|---|---|
| Name | `web.example.com` |
| Aliases | `www.web.example.com` |
| App Base | `webapps2` |
| Auto Deploy | `true` |
| Deploy on Startup | `true` |
| Unpack WARs | `true` |

---

## 7. Despliegue en contenedores

Docker permite ejecutar Tomcat sin instalarlo en el sistema operativo.

### 7.1 Imagen y contenedor

```bash
sudo docker pull tomcat:latest
sudo docker images

sudo docker run -d \
  --name tomcat-docker \
  -p 8081:8080 \
  tomcat:latest

sudo docker ps
```

- `-d`: ejecuta el contenedor en segundo plano.
- `--name`: nombre del contenedor.
- `-p 8081:8080`: conecta el puerto 8081 del equipo con el 8080 del contenedor.

### 7.2 Despliegue de la aplicación

Se recreó el contenedor montando el WAR en el directorio de aplicaciones:

```bash
sudo docker rm -f tomcat-docker

sudo docker run -d \
  --name tomcat-docker \
  -p 8081:8080 \
  -v "$HOME/holamundo.war:/usr/local/tomcat/webapps/holamundo.war:ro" \
  tomcat:latest

sudo docker logs tomcat-docker
```

El parámetro `-v` comparte el WAR del equipo con el contenedor y Tomcat lo despliega automáticamente. La aplicación queda accesible en `http://localhost:8081/holamundo/`.

### 7.3 Tomcat nativo frente a Tomcat en Docker

| Característica | Tomcat nativo | Tomcat en Docker |
|---|---|---|
| Instalación | Directamente en Ubuntu. | Se descarga una imagen. |
| Configuración | Archivos del sistema. | Dentro del contenedor. |
| Directorios | `/etc/tomcat10`, etc. | `/usr/local/tomcat`. |
| Aislamiento | Comparte el entorno del sistema. | Contenedor aislado. |
| Portabilidad | Depende de la configuración del equipo. | Se ejecuta en otros equipos con Docker. |
| Administración | Servicios de Ubuntu (`systemctl`). | Comandos Docker. |

Docker facilita la instalación, el traslado y la reproducción de entornos, mientras que la instalación nativa permite administrar Tomcat directamente desde el sistema operativo.