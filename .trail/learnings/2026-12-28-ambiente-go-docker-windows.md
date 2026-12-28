---
title: El ambiente en Windows usa las últimas versiones estables de Go y Docker, y la virtualización se activa antes que Docker
date: 2026-12-28
touches:
  - docs/PLAN.md
---

Cómo preparar otra PC con Windows 11 (x64) después de clonar el repositorio.

## Decided

- Usar Go 1.27.5 y Docker Desktop 4.103.0. Se buscaban versiones LTS, pero ninguno de los dos las publica: se toma la última estable.
- Fijar la versión en cada comando, para que todas las PC queden iguales.
- Instalar con `winget`, porque descarga del sitio oficial y verifica el hash.
- Para los contenedores, PostgreSQL 18.7 y Redis 8.2.13: tienen soporte hasta 2030. Todavía no se descargaron ni probaron.

## Pasos

### 1. Go (probado)

```powershell
winget install --id GoLang.Go -e --version 1.27.5 --source winget
```

Aceptar el permiso de administrador. Abrir una terminal nueva y comprobar:

```powershell
go version
```

Debe responder `go version go1.27.5 windows/amd64`.

### 2. Virtualización (pendiente de probar)

```powershell
systeminfo
```

Revisar el final de la salida, en Hyper-V:

- «Virtualization Enabled In Firmware: No»: activarla en la BIOS. En AMD se llama SVM Mode; en Intel, VT-x.
- «Yes», o el aviso de que se detectó un hipervisor: seguir con el paso 3.

### 3. WSL 2 (pendiente de probar)

En una terminal de administrador; después, reiniciar:

```powershell
wsl --install --no-distribution
```

### 4. Docker Desktop (pendiente de probar)

```powershell
winget install --id Docker.DockerDesktop -e --version 4.103.0 --source winget
```

Abrirlo una vez, aceptar los términos y comprobar:

```powershell
docker run --rm hello-world
```

## Tried and ruled out

- Instalar Go sin nadie frente a la PC: terminó con el código 1602, «You cancelled the installation», unos 2 minutos después de empezar. Lo más probable es que haya vencido el permiso de Windows sin respuesta. El mismo paquete se instaló bien al reintentar y aceptar el permiso.
- Instalar Docker antes de activar la virtualización: se descartó porque Docker Desktop necesita WSL 2, y WSL 2 no funciona sin ella.

## Watch out

- Las terminales abiertas antes de instalar Go no lo encuentran en el PATH.
- Docker Desktop requiere suscripción paga en empresas grandes: revisar la licencia antes de aceptarla.
