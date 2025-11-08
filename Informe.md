# LAB | Automatización de Infraestructura con Ansible
1. Requisitos previos.
Trabajo en un dev container de python con docker in docker.  
Solo es necesaria la instalación de Ansible para ello usamos pip:
```bash
pip install ansible
ansible --version
```
2. Contexto del laboratorio  
Simularemos un entorno con dos servidores (contenedores Docker):

- web01: servidor web Nginx
- db01: servidor MySQL
Usaremos Ansible para:

- Definir un inventario de hosts.
- Crear un playbook que configure los servicios.
- Usar roles para organizar las tareas.
- (Opcional) Integrar la automatización con GitHub Actions.

3. Configuración del entorno Docker
Creamos un archivo docker-compose.yml para simular dos servidores mediante contenedores:
```yaml
text
version: "3.9"

services:
  web01:
    image: ubuntu:24.04
    container_name: web01
    command: sleep infinity
    ports:
      - "8080:80"

  db01:
    image: ubuntu:24.04
    container_name: db01
    command: sleep infinity
Levantamos los contenedores: docker compose up -d
```
4. Configuración de acceso SSH

**Instalación de dependencias**
Instalamos openssh-server y python3 en ambos contenedores con contraseña root.

Por defecto, SSH no permite login como root con contraseña.  
Modificamos la configuración editando '/etc/ssh/sshd_config' para añadir `PermitRootLogin yes` y reiniciamos el servicio SSH.
```bash
's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
service ssh start
```


**Obtención de direcciones IP**
Obtenemos las IPs: docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web01

Resultado: web01: 172.19.0.3, db01: 172.19.0.2
5. Crear el inventario de Ansible
Se creo el archivo con las direcciones ip obtenidas.

6. Playbook de Ansible
Se utilizó MariaDB en lugar de MySQL debido a problemas de compatibilidad ya que MySQL falló repetidamente al no ejecutarse en un entorno con systemd.

7. Ejecutar el Playbook

Se probó la conexión y falló por falta de fringerprint. Fue necesario un primer acceso por ssh para actualizar los fingerprints de los servicios, pero al intentarlo descubrimos que no había acceso a ssh como root.
Se entro otra vez a los contenedores con `docker exec -it <container> bash` y se edito la configuración de ssh editando '/etc/ssh/sshd_config' para añadir `PermitRootLogin yes` y reiniciamos el servicio SSH.
```bash
's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
service ssh start
```
Una vez solucionado se comprobó la conexión con 

```bash
ansible all -i inventory.ini -m ping
```
Y se ejecutó el playbook:
```bash
ansible-playbook -i inventory.ini site.yml
```
8. Validar la configuración

El comando `systemctl status nginx` no funciona en contenedores sin systemd. para verificar los estados de los servicios usamos `service nginx status` en su lugar.

```bash
# Verificar Nginx
docker exec -it web01 service nginx status
curl http://localhost:8080

# Verificar MariaDB
docker exec db01 service mariadb status
docker exec db01 mariadb -e "SELECT VERSION();"
```

9. Estructurar las tareas en roles
No se ha completado el trabajo opcional. Solo se creo la estructura de carpetas. Habría que mover el contenido de sites a los .yml de las tasks y actualizar el sites como muestra la práctica.

