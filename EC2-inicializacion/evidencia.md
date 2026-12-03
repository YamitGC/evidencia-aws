# Evidencia - API desplegada con Docker Compose en EC2

## Evidencia del despliegue

### 1. URL de la API

La API y su documentación se consultaron con la siguiente URL:

**http://18.226.251.102:8000/docs**

Esta dirección corresponde a la IP pública de la instancia EC2 y al puerto `8000` publicado por Docker Compose.

![Respuesta de la API en el navegador](./capturas/cap1.png)

### 2. Respuesta de la API

La respuesta de la API también fue comprobada desde la instancia mediante `curl`:

```bash
curl http://18.226.251.102:8000/docs
```

La salida confirma que el servicio respondió y entregó la página HTML de Swagger.

![Respuesta de la API con curl](./capturas/cap2.png)

### 3. Contenedores en Docker Compose

La ejecución de `docker compose ps` dentro de la instancia permite verificar que los servicios `auth-service`, `business-service`, `frontend`, `postgres` y los demás contenedores están levantados.

![Docker Compose PS](./capturas/cap3.png)

### 4. Reglas de entrada del Security Group

La evidencia del grupo de seguridad muestra las reglas configuradas:

- Puerto `22` (SSH) para acceso administrativo.
- Puerto `8000` (HTTP/API) abierto con origen `0.0.0.0/0`.

![Reglas de entrada del Security Group](./capturas/cap4.png)

---

## Parte 6 - Ciclo de vida de la instancia

### 1. ¿La IP pública cambió al detener la instancia y encenderla de nuevo?

Sí. Cuando una instancia EC2 con una IP pública dinámica se detiene y vuelve a iniciarse, AWS puede liberar la IP anterior y asignar una dirección pública nueva. Por esta razón, la URL que usaba la IP anterior deja de ser válida y debe consultarse la nueva IP pública de la instancia.

En esta práctica, la dirección utilizada fue `18.226.251.102`. Al reiniciar una instancia sin una Elastic IP, debe verificarse su IP pública actual antes de volver a probar la API.

### 2. ¿La API responde sola con la IP nueva?

No por el simple hecho de cambiar la IP: la dirección anterior debe reemplazarse por la nueva IP pública.

La API solo puede responder automáticamente después del reinicio si Docker está configurado para iniciar con el sistema y los contenedores tienen una política de reinicio adecuada o si se ejecuta `docker compose up -d`. Después de obtener la nueva IP, se debe probar:

```text
http://<nueva-ip-publica>:8000/docs
```

Por ejemplo:

```text
http://18.226.251.102:8000/docs
```

También se puede confirmar desde el servidor con:

```bash
docker compose ps
curl http://localhost:8000/docs
```

Si los contenedores no se iniciaron automáticamente, deben levantarse con:

```bash
cd <directorio-del-proyecto>
docker compose up -d
```