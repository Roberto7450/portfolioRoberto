# Tomcat en contenedores (Docker)

## 1. Descargar la imagen oficial de Tomcat

Docker permite ejecutar Tomcat dentro de un contenedor, sin necesidad de instalarlo directamente en el sistema operativo.

Se descarga la imagen oficial de Tomcat desde Docker Hub:

```bash
sudo docker pull tomcat:latest
```

Se comprueba que la imagen se ha descargado correctamente:

```bash
sudo docker images
```

![Captura 1](capturas/1.png)

## 2. Ejecutar Tomcat en un contenedor

Se crea un contenedor utilizando la imagen descargada:

```bash
sudo docker run -d \
  --name tomcat-docker \
  -p 8081:8080 \
  tomcat:latest
```

Parámetros utilizados:

- `-d`: ejecuta el contenedor en segundo plano.
- `--name`: asigna un nombre al contenedor.
- `-p 8081:8080`: conecta el puerto 8081 del equipo con el puerto 8080 del contenedor.

Se comprueba que está funcionando:

```bash
sudo docker ps
```

Se accede desde el navegador mediante:

`http://localhost:8081/holamundo/`

![Captura 2](capturas/2.png)

## 3. Desplegar una aplicación web

Para desplegar la aplicación `holamundo` se utiliza el archivo WAR creado en una práctica anterior.

Se comprueba que existe:

```bash
ls -l ~/holamundo.war
```

Se detiene y elimina el contenedor anterior para crearlo de nuevo con la aplicación montada:

```bash
sudo docker rm -f tomcat-docker
```

Se ejecuta Tomcat montando el archivo WAR en el directorio de aplicaciones del contenedor:

```bash
sudo docker run -d \
  --name tomcat-docker \
  -p 8081:8080 \
  -v "$HOME/holamundo.war:/usr/local/tomcat/webapps/holamundo.war:ro" \
  tomcat:latest
```

El parámetro `-v` permite compartir el archivo WAR del equipo con el contenedor. Tomcat detecta el archivo y despliega automáticamente la aplicación.

Se comprueba el despliegue:

```bash
sudo docker logs tomcat-docker
```

Se accede a la aplicación desde el navegador:

`http://localhost:8081/holamundo/`

![Captura 3](capturas/3.png)

## 4. Diferencias entre Tomcat nativo y Tomcat en Docker

| Característica | Tomcat nativo | Tomcat en Docker |
|---|---|---|
| Instalación | Se instala directamente en Ubuntu. | Se descarga una imagen de Docker. |
| Configuración | Se modifica en los archivos del sistema. | Se configura dentro del contenedor. |
| Directorios | Utiliza rutas como `/etc/tomcat10`. | Utiliza rutas como `/usr/local/tomcat`. |
| Aislamiento | Comparte el entorno del sistema operativo. | Ejecuta el servidor en un contenedor aislado. |
| Portabilidad | Depende de la configuración del equipo. | Se puede ejecutar en otros equipos con Docker. |
| Administración | Se gestiona mediante servicios de Ubuntu. | Se gestiona mediante comandos Docker. |

Docker facilita la instalación, el traslado y la reproducción de entornos, mientras que la instalación nativa permite administrar Tomcat directamente desde el sistema operativo.