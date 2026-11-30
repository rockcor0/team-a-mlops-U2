# Anexo: Construir y Correr la Imagen de Docker

Paso a paso para construir, ejecutar y detener el servicio descrito en [`servicio-docker.md`](servicio-docker.md), y para correr sus pruebas.

## Prerrequisitos
Tener **Docker** instalado y en ejecución en el sistema (Docker Desktop en Windows/Mac o Docker Engine en Linux).

## Paso 1: Ubicarse en la carpeta del servicio
Abrir una terminal y navegar a la carpeta `servicio/`, donde se encuentra el `Dockerfile`:

```bash
cd team-a-mlops-U2/servicio
```

## Paso 2: Construir la imagen de Docker (`docker build`)
Ejecutar el siguiente comando para construir la imagen llamada `servicio-medico-ml`:

```bash
docker build -t servicio-medico-ml:1.0 .
```

Para verificar que la imagen fue creada correctamente:

```bash
docker images | grep servicio-medico-ml
```

## Paso 3: Ejecutar el contenedor (`docker run`)
Iniciar el contenedor mapeando el puerto `5000` de la máquina local al puerto `5000` del contenedor:

```bash
docker run -d -p 5000:5000 --name contenedor-medico servicio-medico-ml:1.0
```

*(Nota para usuarios de macOS: si el puerto `5000` está ocupado por AirPlay Receiver, puede mapearse cualquier otro puerto local, por ejemplo `-p 5050:5000`, accediendo a `http://localhost:5050`).*

Para conservar las estadísticas de predicciones aunque el contenedor se elimine, se puede montar un volumen en `/app/data`:

```bash
docker run -d -p 5000:5000 -v "$(pwd)/data:/app/data" --name contenedor-medico servicio-medico-ml:1.0
```

Para comprobar que el contenedor está corriendo:

```bash
docker ps
```

## Alternativa: usar la imagen publicada

En lugar de los pasos 1 y 2, se puede descargar la imagen que publica el pipeline de CI/CD en GitHub Packages:

```bash
docker pull ghcr.io/rockcor0/team-a-mlops-u2:latest
docker run -d -p 5000:5000 --name contenedor-medico ghcr.io/rockcor0/team-a-mlops-u2:latest
```

Además de `latest`, cada imagen se etiqueta con el SHA corto del commit de `main` que la generó (por ejemplo, `sha-1a2b3c4`).

## Detener y eliminar el contenedor

```bash
docker stop contenedor-medico
docker rm contenedor-medico
```

## Correr las pruebas unitarias sin Docker

```bash
cd team-a-mlops-U2/servicio
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
pytest -v
```
