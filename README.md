terraform

docker ps-command promt

create a folder names "Terraform"
open in vs code
create main.tf
paste this in it


terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "npipe:////./pipe/docker_engine"
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "webserver" {
  name  = "terraform-nginx"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8000
  }
}

new terminal- terraform init
terraform fmt

terraform validate
terraform plan
terraform apply

http://localhost:8000- check here

next change 8000 to 8080
 ports {
    internal = 80
    external = 8081
  }
here

terraform apply

open docker and check containers

terraform destroy
that's all!!
