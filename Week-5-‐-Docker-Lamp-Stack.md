# The LAMP Stack docker-copose.yml 


Build your 




After your done building the blocks, put it up with `docker compose up -d`

Check if it is good and running with `docker compose ps`

<img width="1647" height="222" alt="image" src="https://github.com/user-attachments/assets/bd717737-661e-4a00-9b00-914cd154bd8d" />


Curl it with your local host, and it should return as up and running.


Continue to turn it off with `docker compose down`

# Making the files

## docker-compose.yml

A LAMP stack, similarly to Linux, Apache, MySQL, and PHP is a classic web application stack. A docker compose lets you define all three services in a single YAML file. 

Configuration:

```
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
    volumes:
      - db_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - lamp-network
  web:
    build:
      context: ./php
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./php/src:/var/www/html
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_USER: appuser
      DB_PASSWORD: apppassword
      DB_NAME: myapp
    networks:
      - lamp-network
volumes:
  db_data:
networks:
  lamp-network:
EOF

cat > db/init.sql <<'EOF'
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100)
);
INSERT INTO users (name) VALUES ('Alice'), ('Bob');
EOF

cat > php/Dockerfile <<'EOF'
FROM php:8.2-apache
RUN docker-php-ext-install pdo_mysql mysqli
COPY src/ /var/www/html/
RUN chown -R www-data:www-data /var/www/html
EOF

cat > php/src/index.php <<'EOF'
<?php
$host = getenv('DB_HOST');
$user = getenv('DB_USER');
$pass = getenv('DB_PASSWORD');
$db   = getenv('DB_NAME');
try {
    $pdo = new PDO("mysql:host=$host;dbname=$db", $user, $pass);
    echo "Connected to MySQL successfully!<br>";
    $stmt = $pdo->query("SELECT NOW() as db_time");
    $row = $stmt->fetch();
    echo "Current DB time: " . $row['db_time'];
} catch (PDOException $e) {
    die("Connection failed: " . $e->getMessage());
}
?>
EOF

find . -type f
```




## maintf

```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_network" "lamp_network" {
  name   = "${var.student_name}-lamp-network"
  driver = "bridge"
}

resource "docker_volume" "db_data" {
  name = "${var.student_name}-db-data"
}

resource "docker_image" "mysql" {
  name = "mysql:8.0"
}

resource "docker_image" "web" {
  name = "${var.student_name}-lamp-web:latest"
  build {
    context    = abspath("${path.module}/php")
    dockerfile = "Dockerfile"
  }
}

resource "docker_container" "db" {
  name  = "${var.student_name}-db"
  image = docker_image.mysql.image_id
  env = [
    "MYSQL_ROOT_PASSWORD=${var.mysql_root_password}",
    "MYSQL_DATABASE=${var.mysql_database}",
    "MYSQL_USER=${var.mysql_user}",
    "MYSQL_PASSWORD=${var.mysql_password}",
  ]
  volumes {
    volume_name    = docker_volume.db_data.name
    container_path = "/var/lib/mysql"
  }
  volumes {
    host_path      = abspath("${path.module}/db/init.sql")
    container_path = "/docker-entrypoint-initdb.d/init.sql"
  }
  networks_advanced {
    name = docker_network.lamp_network.name
  }
}

resource "docker_container" "web" {
  name  = "${var.student_name}-web"
  image = docker_image.web.image_id
  ports {
    internal = 80
    external = var.web_port
  }
  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }
  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]
  networks_advanced {
    name = docker_network.lamp_network.name
  }
  depends_on = [docker_container.db]
}
```

## variables.tf

```
variable "student_name" {
  type        = string
  description = "Your student identifier"
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "web_port" {
  description = "Host port for the web server"
  type        = number
  default     = 8080
}

variable "mysql_root_password" {
  type      = string
  default   = "rootpassword"
  sensitive = true
}

variable "mysql_database" {
  type    = string
  default = "myapp"
}

variable "mysql_user" {
  type    = string
  default = "appuser"
}

variable "mysql_password" {
  type      = string
  default   = "apppassword"
  sensitive = true
}
```

## terraform.tfvars

```
student_name = "victoria"
web_port     = 8083
```


After this, just check if everything is in its proper directory.

<img width="777" height="46" alt="image" src="https://github.com/user-attachments/assets/2a939c6f-b20f-4ba0-81d2-62fa3f3400a6" />


After this, run `terraform init` along with `terraform plan`


Once all is successful, under the init command, you should see this.

<img width="1071" height="453" alt="image" src="https://github.com/user-attachments/assets/622f3f8f-d45e-4133-8c46-aa3483e36b83" />


Continue with `terraform plan`


You should see all the plans, which should be 6 things to plan. Continue with `terraform apply`


<img width="780" height="568" alt="image" src="https://github.com/user-attachments/assets/b7ff622f-1664-440c-83be-7404459319b9" />


It will prompt you if you want to proceed, and you should say "yes".


If successful, it should say apply complete as so:

<img width="617" height="70" alt="image" src="https://github.com/user-attachments/assets/015a3e82-6948-447b-bfb6-9cab8966a5cf" />


Check with `docker ps ``filter "name=victoria"` to filter out your configurations and such.

Continue with `curl http:/localhost:8083` , but it should be with whatever port you are using. This is to check if  MySQL was connected successfully.

<img width="1289" height="124" alt="image" src="https://github.com/user-attachments/assets/5d1d29de-cb39-4708-afdb-beb0f4b1d6fe" />

# Scaling to 10 containers


With scaling, you need to make 3 changes. You need to add a web_count variable, and also update the web container in `main.tf`


## Add the web_count variable.

```variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```

## Set web_count in terraform.tfvars

```student_name = "victoria"
web_port     = 8083
web_count    = 1
```





After these steps, check if the containers are up after applying with ` docker ps --filter "name-victoria-web-"
<img width="1297" height="420" alt="image" src="https://github.com/user-attachments/assets/0b7f1470-4fa4-4143-8933-0bf4c49cc095" />


You can also check with, `for port in $(seq 8083 8092); do curl 0s htttp://localhost` to see if they all connected to MySQL.

<img width="955" height="210" alt="image" src="https://github.com/user-attachments/assets/089501bb-b068-4aae-ad39-5390eb2c92c3" />


# Scale back to 1 



The command to scale it back to 1 is

``sed -i 's/web_count    = 10/web_count    = 1/' terraform.tfvars``

After running this nothing will return, but check with cat on the terraform.tfvars to confirm the web_count is down to 1.

<img width="606" height="72" alt="image" src="https://github.com/user-attachments/assets/99b39999-b782-4a67-8c0c-ac697ba95209" />


Run `terraform plan` for as usual, and then check to see what will be destroyed and changes in general. It should say what is going to be changed and such, and then once you have it confirmed- run terraform apply.

<img width="1108" height="564" alt="image" src="https://github.com/user-attachments/assets/0692d725-6340-4d3a-bcdb-8795864def9e" />


Check with ``docker ps --filter -name=victoria-web-`` to see there is only one now

# Teardown

Run `terraform destroy` to clean up.


Continue to check after the destroy for the cleanup 


<img width="1135" height="241" alt="image" src="https://github.com/user-attachments/assets/d82e383f-fe02-48a3-a75b-f7f136741802" />




