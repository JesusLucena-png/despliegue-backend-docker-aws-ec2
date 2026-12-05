# Evidencia de despliegue de backend dockerizado en AWS EC2

## 1. Información del proyecto

  Dato                     Información
  ------------------------ ---------------------------------------
  Nombre del proyecto      `[Nombre del proyecto]`
  Repositorio de GitHub    `[URL del repositorio público]`
  Tecnología del backend   `[Java Spring Boot / Node.js / otra]`
  Instancia EC2            `backend-[tu-nombre]`
  Tipo de instancia        `[t3.micro / t3.small]`
  Región de AWS            `[Región utilizada]`
  Dirección IPv4 pública   `[IP pública actual]`
  Puerto de la API         `[Puerto]`
  Ruta de prueba           `[Ruta, por ejemplo /api/health]`

## 2. Despliegue de la instancia EC2

Se creó una instancia EC2 desde la consola web de AWS utilizando Amazon
ubuntu. Se configuró el grupo de seguridad para permitir el acceso
SSH desde la IP propia y el tráfico hacia el puerto de la API.

**Captura 1. Instancia EC2 en ejecución**

![Instancia EC2 en ejecución](./imagenes/Captura%20de%20pantalla%202026-12-02%20200822.png)

## 3. Instalación y configuración de Docker

Se instaló Docker, Git, nano, Docker Compose y Buildx en la instancia.
Posteriormente, se verificó la instalación y se desplegó el proyecto
desde el repositorio público de GitHub.

Comando utilizado para levantar el proyecto:

``` bash
docker compose up -d --build
```

**Captura 2. Contenedores en ejecución**

![Contenedores Docker en ejecución](./imagenes/Captura%20de%20pantalla%202026-12-03%20142821.png)

## 4. Configuración del grupo de seguridad

Se configuraron las reglas de entrada necesarias para permitir:

-   SSH por el puerto `22`, limitado a la IP propia.
-   Acceso público al puerto `[PUERTO_API]` de la API, mediante TCP.

**Captura 3. Reglas de entrada del grupo de seguridad**

![Reglas de entrada](./imagenes/Captura%20de%20pantalla%202026-12-02%20200957.png)
## 5. Prueba de funcionamiento de la API

Se comprobó el acceso al backend desde un equipo externo a la instancia,
utilizando la dirección IPv4 pública, el puerto configurado y la ruta de
prueba.

**URL utilizada:**

``` text
http://18.191.123.128:8080/api/auth
```

**Resultado obtenido:**

![Respuesta de la API](./imagenes/Captura%20de%20pantalla%202026-12-03%20142642.png)

## 6. Administración de la instancia

Durante la actividad se detuvo y se inició nuevamente la instancia EC2
para comprobar el comportamiento de la dirección IP pública y del
backend.

**Pregunta: Al detener la instancia, encenderla de nuevo y comparar la
IP pública, ¿cambió? ¿La API respondió por sí sola?**

**Respuesta:**

![Respuesta de la API](./imagenes/Captura%20de%20pantalla%202026-12-02%20201137.png)
![Respuesta de la API](./imagenes/Captura%20de%20pantalla%202026-12-02%20202812.png)



> Ten en cuenta que una IPv4 pública asignada automáticamente puede
> cambiar al detener e iniciar una instancia. Además, para que los
> contenedores se inicien automáticamente después de reiniciar el
> sistema, los servicios deben tener configurado
> `restart: unless-stopped` en el `docker-compose.yml`.

## 7. Conclusión

Con esta actividad se logró desplegar un backend dockerizado en una instancia EC2 de AWS y comprobar su funcionamiento mediante el acceso a la API desde una dirección IP pública. Durante el proceso se trabajó con la configuración de la instancia, la instalación de Docker, la ejecución de los contenedores y la definición de las reglas del grupo de seguridad.
