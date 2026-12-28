---
title: En Windows se instala primero la virtualización, después WSL 2 y al final Docker, con un solo reinicio
date: 2026-12-28
replaces: 2026-12-28-ambiente-go-docker-windows.md
touches:
  - docs/PLAN.md
---

Cómo preparar otra PC con Windows 11 (x64) después de clonar el repositorio. Reemplaza al learning anterior, donde WSL y Docker figuraban sin probar.

## Decided

- Usar Go 1.27.5 y Docker Desktop 4.103.0. Ninguno publica versiones LTS: se toma la última estable y se fija en el comando, para que todas las PC queden iguales.
- Instalar con `winget`, porque descarga del sitio oficial y verifica el hash.
- Reiniciar una sola vez, después de Docker: su instalador terminó bien con el reinicio de WSL todavía pendiente.
- Para los contenedores, PostgreSQL 18.7 y Redis 8.2.13, con soporte hasta 2030. Todavía no se descargaron ni probaron.

## Pasos

### 1. Go (probado: compila y ejecuta)

```powershell
winget install --id GoLang.Go -e --version 1.27.5 --source winget
```

En una terminal nueva, `go version` debe responder `go version go1.27.5 windows/amd64`.

### 2. Virtualización (probado en AMD e Intel)

```powershell
(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled
```

Si responde `False`, comprobar si ya hay un hipervisor activo:

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

Si responde `True`, seguir con el paso 3: en una PC con Intel (i5-1135G7) el primer comando dio `False` y no hizo falta tocar la BIOS. Si los dos responden `False`, activarla en la BIOS: SVM Mode en AMD, VT-x en Intel.

### 3. WSL 2 (probado)

En una terminal de administrador:

```powershell
wsl --install --no-distribution
```

`wsl --version` debe responder; se instaló la 3.0.5. No hace falta una distribución de Linux.

### 4. Docker Desktop (probado)

```powershell
winget install --id Docker.DockerDesktop -e --version 4.103.0 --source winget
```

Instala Docker Engine 29.10.2 y Compose 5.8.1.

### 5. Reiniciar y comprobar (probado en Intel)

Reiniciar, abrir Docker Desktop, aceptar los términos y esperar a que el motor esté en marcha. Después:

```powershell
docker run --rm hello-world
```

## Tried and ruled out

- Dejar un instalador sin nadie frente a la PC: el primer intento con Go terminó con el código 1602, «You cancelled the installation», a los 2 minutos. Lo más probable es que venciera el permiso de Windows. Al reintentar y aceptarlo, funcionó.
- Instalar Docker antes de activar la virtualización: Docker Desktop necesita WSL 2, y WSL 2 no arranca sin ella.
- Usar Docker sin reiniciar: `wsl --status` informa que WSL 2 no puede arrancar porque la virtualización no está activada, aunque ya lo esté en la BIOS. No hay que volver a la BIOS: falta el reinicio que activa «Virtual Machine Platform».

## Watch out

- El permiso de Docker aparece recién al terminar la descarga, que tardó unos 4 minutos. Hay que estar atento a ese momento.
- No abrir un segundo instalador si parece detenido: revisar antes si el proceso «Docker Desktop Installer» sigue activo.
- Si `docker` responde «failed to connect to the docker API», Docker Desktop está cerrado: abrirlo y esperar al motor, que tardó unos 25 segundos.
- Las terminales abiertas antes de instalar no encuentran `go` ni `docker` en el PATH.
- Docker Desktop requiere suscripción paga en empresas grandes: revisar la licencia antes de aceptarla.
