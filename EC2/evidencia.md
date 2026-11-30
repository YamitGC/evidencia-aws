# Evidencia — Actividad: Mi primer servidor en EC2

## Evidencia paso a paso

### Paso 12 — Reglas del Security Group (`web-yamit`)
Tras crear el security group `sg-053368a602b588671`, consultar la IP pública local y autorizar las reglas de entrada, se verifica con `aws ec2 describe-security-groups --group-ids sg-053368a602b588671 --query "SecurityGroups[].IpPermissions[].[FromPort,IpRanges[0].CidrIp]" --output table` que quedaron configuradas exactamente dos reglas:
- Puerto **80 (HTTP)** abierto a cualquier origen (`0.0.0.0/0`).
- Puerto **22 (SSH)** restringido exclusivamente a mi IP pública (`190.71.177.60/32`).

![Paso 12 - Reglas del Security Group](./capturas/paso12.png)

---

### Paso 16 — Consulta de la IP pública inicial de la instancia
Luego de lanzar la instancia `i-04bcfc3eda3e3dcee` (`t3.micro`) con la AMI de Amazon Linux 2023, el par de llaves, el security group, el perfil de instancia `ec2-lector-s3` y el script `inicio.sh`, se espera a que pase a estado `running` y se consulta su IP pública con `aws ec2 describe-instances --instance-ids i-04bcfc3eda3e3dcee --query "Reservations[0].Instances[0].PublicIpAddress" --output text`, obteniendo `3.138.158.100`.

![Paso 16 - IP pública inicial de la instancia](./capturas/paso16.png)

---

### Paso 17 — Prueba del servidor web en el navegador
Después de esperar a que finalizara la ejecución de `inicio.sh`, se accede a `http://3.138.158.100` desde el navegador, comprobando que Apache responde correctamente por el puerto 80 mostrando la página personalizada: **`Hola, soy yamit desde mi instancia EC2`**.

![Paso 17 - Página web servida desde EC2](./capturas/paso17.png)

---

### Pasos 20, 21, 22 y 23 — Prueba del rol IAM dentro de la instancia por SSH
Tras conectarse por SSH a la instancia (`ec2-user@ip-172-31-20-179`) sin ejecutar `aws configure` en ningún momento, se realizan las cuatro verificaciones en la misma sesión (adjuntas en la siguiente captura):

- **Paso 20 — Identidad de la instancia (`aws sts get-caller-identity`):** devuelve el ARN del rol asumido `arn:aws:sts::467008424989:assumed-role/ec2-lector-s3/i-04bcfc3eda3e3dcee` en lugar de un usuario IAM, confirmando que la instancia trabaja mediante el rol asociado a su perfil de instancia.
- **Paso 21 — Acción permitida (`aws s3 cp s3://reportes-yamit-1010/reporte.txt -`):** lee y muestra correctamente en pantalla el contenido del objeto `reporte.txt` (`Hola esto es un repote`), ya que la política del rol autoriza `s3:GetObject` sobre `arn:aws:s3:::reportes-yamit-1010/*`.
- **Paso 22 — Primera acción denegada (`aws s3 ls s3://reportes-yamit-1010`):** devuelve `AccessDenied` al llamar a `ListObjectsV2`, indicando que el rol asumido no tiene permiso para ejecutar `s3:ListBucket` sobre el bucket.
- **Paso 23 — Segunda acción denegada (`aws iam list-users`):** devuelve `AccessDenied`, confirmando que ninguna política basada en identidad del rol autoriza la acción `iam:ListUsers`.

![Pasos 20, 21, 22 y 23 - Verificación de identidad y permisos del rol desde la instancia](./capturas/paso21-22-23.png)

---

### Paso 27 — Comparación de la nueva IP pública tras apagar y encender
Después de detener la instancia (`stopped`) y volverla a encender (`running`), se consulta nuevamente su dirección pública con `aws ec2 describe-instances --instance-ids i-04bcfc3eda3e3dcee --query "Reservations[0].Instances[0].PublicIpAddress" --output text`, obteniendo `18.191.29.152`.

Comparando con el paso 16:
- **IP inicial (Paso 16):** `3.138.158.100`
- **IP nueva (Paso 27):** `18.191.29.152`

Se confirma que la IP pública dinámica cambió al apagar y volver a encender la instancia.

![Paso 27 - Nueva IP pública tras reiniciar la instancia](./capturas/paso27.png)

---

### Paso 31 — Verificación de eliminación y limpieza final
Tras terminar la instancia (`terminated`), eliminar el security group, borrar el par de llaves en AWS junto con el archivo `.pem` local y realizar la limpieza de los recursos de la actividad de roles (perfil de instancia, política, rol y bucket), se listan las instancias con `aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType,PublicIpAddress]" --output table`, confirmando que `i-04bcfc3eda3e3dcee` se encuentra en estado `terminated` (sin IP pública) y no queda ninguna instancia en estado `running` ni `stopped`.

![Paso 31 - Confirmación de instancia terminada](./capturas/paso31.png)

---

## Preguntas de reflexión

### 1. En el paso 20, la instancia responde con un rol y no con un usuario. ¿De dónde sacó esas credenciales si nunca corriste `aws configure`?
Las obtuvo automáticamente a través del **perfil de instancia (`ec2-lector-s3`)** que se asoció al momento de lanzar la instancia EC2. AWS expone dentro de la máquina el servicio de metadatos de la instancia (**IMDS**, en la dirección local `169.254.169.254`), al cual AWS CLI consulta de forma automática cuando no encuentra credenciales locales configuradas. Como la política de confianza del rol `ec2-lector-s3` autoriza al servicio `ec2.amazonaws.com` a asumirlo (`sts:AssumeRole`), AWS STS genera credenciales temporales que se rotan automáticamente sin necesidad de correr `aws configure` ni guardar llaves permanentes en el servidor.

### 2. ¿Por qué el puerto 80 puede estar abierto a todo internet y el 22 no?
El puerto **80 (HTTP)** atiende el tráfico del servidor web y está diseñado para que cualquier usuario desde internet pueda visualizar la página. En cambio, el puerto **22 (SSH)** da acceso remoto a la administración del sistema operativo; abrirlo a `0.0.0.0/0` expondría el servidor a bots, escaneos constantes, intentos de fuerza bruta y posibles vulnerabilidades del demonio SSH desde cualquier lugar del mundo. Limitar el puerto 22 únicamente a mi IP (`190.71.177.60/32`) reduce al mínimo la superficie de ataque.

### 3. La instancia pudo leer `reporte.txt` pero no listar el bucket. ¿Dónde se decidió eso?
Eso se decidió en la **política de permisos de IAM** adjunta al rol `ec2-lector-s3`. Esa política autoriza únicamente la acción `s3:GetObject` sobre `arn:aws:s3:::reportes-yamit-1010/*`, lo cual permite leer un objeto específico si se conoce su nombre exacto (`reporte.txt`), pero no incluye la acción `s3:ListBucket` sobre el bucket (`arn:aws:s3:::reportes-yamit-1010`) ni permisos sobre IAM (`iam:ListUsers`). Debido al principio de denegación por defecto de IAM (*implicit deny*), cualquier operación no permitida explícitamente falla con `AccessDenied`.

### 4. ¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?
Por defecto, una instancia EC2 recibe una IP pública dinámica tomada de un conjunto de direcciones de AWS. Cuando la instancia se detiene (*stopped*), AWS libera esa dirección para reutilizarla, y al volver a encenderla (*running*) le asigna otra IP disponible (en esta práctica pasó de `3.138.158.100` a `18.191.29.152`).

En un sitio web real esto causaría caídas del servicio cada vez que el servidor se apague y encienda: el dominio DNS seguiría apuntando a la IP vieja hasta actualizar el registro y esperar su propagación, y cualquier firewall o integración externa configurada con la IP anterior dejaría de conectar. Para evitarlo en producción se usan direcciones fijas (**Elastic IP**) o un balanceador de carga (**Load Balancer**) detrás de un registro DNS estable.

### 5. EC2 es infraestructura como servicio (IaaS). En esta práctica, ¿qué fue responsabilidad tuya y qué fue responsabilidad de AWS?
- **Responsabilidad de AWS (seguridad *de* la nube):** el hardware físico, los servidores, la red física, los centros de datos, el suministro eléctrico, la refrigeración, el hipervisor de virtualización y la disponibilidad de la plataforma EC2.
- **Responsabilidad mía (seguridad *en* la nube):** elegir la AMI y el tamaño de instancia, crear y proteger la llave privada `.pem`, configurar el security group (puerto 80 público y puerto 22 restringido a mi IP), instalar y administrar el software dentro del sistema operativo (`httpd` y la página web en `inicio.sh`), asociar un rol IAM con permisos mínimos (`ec2-lector-s3`) y gestionar el ciclo de vida y eliminación de todos los recursos para evitar costos innecesarios.

### 6. Para tener este mismo servidor en una oficina, sin la nube, ¿qué habrías tenido que comprar y configurar?
Habría sido necesario comprar **equipamiento físico** (un servidor o equipo dedicado, almacenamiento, una UPS para cortes de energía y un router o firewall físico), además de contratar un **plan de internet empresarial con IP pública fija** y mantener electricidad y ventilación adecuadas las 24 horas. En cuanto a configuración, habría tenido que instalar y actualizar manualmente el sistema operativo Linux, configurar la red local, el firewall y el reenvío de puertos (*port forwarding*) para exponer el puerto 80 y restringir el 22, instalar y configurar Apache (`httpd`), y asumir por cuenta propia el monitoreo, los respaldos y el reemplazo de componentes si algo fallaba.

---

## Criterios de evaluación

| Criterio | Cumple |
|---|---|
| La instancia responde por HTTP con la página propia | [x] |
| El puerto 22 solo está abierto para su IP | [x] |
| La instancia usa el rol y no tiene llaves configuradas | [x] |
| Se evidencia una acción permitida y dos denegadas desde la instancia | [x] |
| Se evidencia el cambio de IP al apagar y encender | [x] |
| La evidencia no expone el `.pem` ni ninguna clave | [x] |
| No quedaron instancias, security groups, llaves, roles ni buckets de la actividad | [x] |
| Las preguntas están respondidas con sus propias palabras | [x] |
