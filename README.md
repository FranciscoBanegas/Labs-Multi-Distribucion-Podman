# Laboratorio Ligero Multi-distribución con Podman 🚀

Este repositorio contiene una plantilla base para desplegar rápidamente
un entorno de pruebas con contenedores ligeros de **Debian**, **Ubuntu**
y **Rocky Linux**.

Es una alternativa a las máquinas virtuales pesadas cuando necesitas
realizar:

-   Pruebas de scripts
-   Laboratorios de red
-   Despliegues con Ansible
-   Validación de configuraciones en distintas distribuciones

Todo con bajo consumo de recursos.

------------------------------------------------------------------------

# 📋 Requisitos Previos

Antes de comenzar asegúrate de tener:

-   Podman instalado
-   Podman Compose instalado
-   Manejo básico de la terminal
-   Conocimiento básico sobre claves SSH

------------------------------------------------------------------------

# 🎯 Objetivos del Proyecto

## Despliegue Multi-distribución

Contenedores listos para pruebas en:

-   Debian
-   Ubuntu
-   Rocky Linux

## Red Aislada con IP Fija

Los contenedores se conectan a una red interna:

10.10.10.0/24

## Acceso Seguro SSH

Conexión mediante **claves SSH**, sin contraseñas.

## Automatización

Todo el laboratorio se levanta con un solo comando:

podman-compose up -d

------------------------------------------------------------------------

# 🚀 Guía de Despliegue Paso a Paso

## 1. Preparación del Entorno

Trabaja en un directorio limpio.

mkdir lab-podman cd lab-podman

Genera una clave SSH para el laboratorio:

ssh-keygen -t rsa -f ./lab

Esto generará:

lab lab.pub

Copia las claves a tu carpeta SSH:

cp lab lab.pub \~/.ssh/

------------------------------------------------------------------------

# 2. Creación de la Red Aislada

Crear la red donde vivirán los contenedores:

podman network create --subnet 10.10.10.0/24 lab

Verificar la configuración:

podman network inspect lab

------------------------------------------------------------------------

# 3. Construcción de las Imágenes (Containerfile)

Ejemplo para Debian:

podman build -t debian-lab -f Containerfile.debian .

Para Ubuntu:

podman build -t ubuntu-lab -f Containerfile.ubuntu .

Para Rocky Linux:

podman build -t rocky-lab -f Containerfile.rocky .

Estos Containerfiles normalmente:

-   Instalan OpenSSH
-   Crean el usuario lab
-   Copian la clave pública SSH
-   Configuran permisos correctos

------------------------------------------------------------------------

# 4. Despliegue con Podman Compose

Una vez construidas las imágenes:

podman-compose up -d

Esto:

-   Crea contenedores
-   Conecta la red
-   Asigna IPs fijas
-   Mapea puertos SSH

Ejemplo:

  Sistema   Puerto
  --------- --------
  Debian    2222
  Ubuntu    2223
  Rocky     2224

------------------------------------------------------------------------

# 🔐 Configuración SSH

Editar:

\~/.ssh/config

Agregar:

Host local.debian HostName 127.0.0.1 User lab Port 2222 IdentityFile
\~/.ssh/lab

Host local.ubuntu HostName 127.0.0.1 User lab Port 2223 IdentityFile
\~/.ssh/lab

Host local.rocky HostName 127.0.0.1 User lab Port 2224 IdentityFile
\~/.ssh/lab

------------------------------------------------------------------------

# ✅ Verificación

Probar conexiones:

ssh local.debian ssh local.ubuntu ssh local.rocky

------------------------------------------------------------------------

# 📦 Resultado

Laboratorio con tres nodos:

-   Debian
-   Ubuntu
-   Rocky Linux

Listos para:

-   Pruebas de scripts
-   Automatización con Ansible
-   Simulación de entornos Linux

------------------------------------------------------------------------

# 🧹 Apagar el laboratorio

podman-compose down

Para limpiar recursos:

podman system prune

