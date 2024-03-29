Welcome to the MAMBO wiki!

## 1. Installation

MAMBO is an R package that relies on several dependencies. These can be installed natively on your system. Alternatively, you can use the Docker container. Instructions for both options are provided below. We highly recommend using Docker to avoid issues with dependencies!

Option 1: Native installation
 
MAMBO has both system-wide and R-library dependencies. 

System-wide dependencies: 

1. JAGS: manually download JAGS from https://sourceforge.net/projects/mcmc-jags/ and run the package installer

2. udunits: on Mac OS, run "brew install udunits"

3. gdal: on Mac OS, run "brew install gdal"

4. cmake: on Mac OS, run "brew install cmake"

R dependencies:

1. rjags: install.packages("rjags")

2. udunits2, sf, car, swfscMisc

3. devtools

3. mambo: devtools::install_github('nvpatin/mambo/mambo')

Option 2: Docker

To run MAMBO inside a Docker container:

1. Install Docker Desktop (Mac, Windows, or Linux) from [Docker.com](https://docs.docker.com/get-docker/).

2. Open Docker Desktop.

3. Download the Docker image from [DockerHub](https://hub.docker.com/r/lukenoaa/tourmaline) (command below).

4. Run the Docker image (command below).

```
docker pull aomlomics/MAMBO # change this once we have it in Dockerhub
docker run --rm -it -e PASSWORD=password -p 8787:8787 \
-v $HOME:/mambo mambo:0.1.0
```

5. Open a browser tab and enter 'localhost:8787'. This should take you to a login page for RStudio. Enter 'rstudio' for the username and 'password' for the password.

6. Once in RStudio, you can run MAMBO the same way as you would natively on your system. Start by loading library(mambo)!

## 2. Running MAMBO

In R or RStudio, import the mambo library
 
```
library(mambo)
```

Run the full mambo function
```
# Run the mambo function
# There should be an example of this in the tutorial!
res.CCE <- mambo(
  resp.label = '18s',
  resp.counts = counts.18s,
  pred.label = '16s',
  pred.counts = counts.16s,
  nrep=10,
  chains=3,
  adapt=100,
  burnin=1000,
  total.samples=1000,
  thin=1,
  run.label="mambo",
  output.log=TRUE
)
```