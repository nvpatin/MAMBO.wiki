Welcome to the MAMBO wiki!

MAMBO is an R package that relies on several dependencies. These can be installed natively on your system and we provide the list below. Alternatively, you can use the Docker container. Instructions for both options are provided below. We highly recommend using Docker to avoid issues with dependencies!

Option 1: Native installation
 
MAMBO has both system-wide and R-library dependencies.

System: JAGS, gdal, cmake

R: rjags, udunits2, sf, car, swfscMisc

2. Option 2: Docker

To run MAMBO inside a Docker container:

1. Install Docker Desktop (Mac, Windows, or Linux) from [Docker.com](https://docs.docker.com/get-docker/).

2. Open Docker Desktop.

3. Download the Docker image from [DockerHub](https://hub.docker.com/r/lukenoaa/tourmaline) (command below).

4. Run the Docker image (command below).

```
docker pull aomlomics/MAMBO
docker run --rm -it -e PASSWORD=password -p 8787:8787 \
-v $HOME:/mambo mambo:0.1.0
```

The -v (volume) flag above allows you to mount a local file system volume (in this case your home directory) to read/write from your container. Note that symbolic links in a mounted volume will not work.
