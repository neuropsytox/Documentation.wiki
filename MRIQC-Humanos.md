# Actualización 01 SEP 2026

# Usando MRIQC

Revisar el video de la clase práctica [Clase Practica 5](https://youtu.be/SyqWGyHzMeU?si=jgNJup7tboJMv-SX).

## Instalar Docker

Se intala primero Docker Engine para Ubuntu Terminal en este [link](https://docs.docker.com/engine/install/ubuntu/). Importante que no estoy instalando Docker Desktop, pero pueden hacerlo.

## Instalar MRIQC en Docker

En esta pagina podemos ver todo lo relacionado a MRIQC y otros programas en Docker, [link](https://www.nipreps.org/apps/docker/).
Ya teniendo Docker instalado, se usa el siguiente comando para instalar MRIQC

```sudo docker pull nipreps/mriqc```

## Correr MRIQC en un sujeto


```
sudo docker run -ti --rm \
-v $curso/afni/data_00_basic:/data:ro \
-v $curso/derivatives/mriqc:/out \
nipreps/mriqc \
/data /out \
participant --participant_label 112 115 206 310 417 516 603 607
```

## Correr MRIQC en muchos grupo

```
sudo docker run -ti --rm \
-v $curso/data_00_basic:/data:ro \
-v $curso/derivatives/mriqc:/out \
nipreps/mriqc \
/data /out \
group
```

## Correr MRIQC en Don Clusterio usando apptainer

Se debe activar el modulo apptainer

`module load apptainer`

Despues se debe crear una imagen de MRIQC importada de docker

`apptainer build mriqc.sif docker://nipreps/mriqc`

Esta se guarda en el folder donde estas. Una vez creada la imagen, ahora si podemos usar apptainer, por ejemplo:

```
fsl_sub -N mriqc apptainer run --cleanenv \
--bind /misc/tezca/egarza/Curso_Redes2026/afni/data_00_basic:/bids \
--bind /misc/tezca/egarza/Curso_Redes2026/derivatives/mriqc:/output \
--bind /misc/tezca/egarza/Curso_Redes2026/derivatives/mriqc/work:/work \
/misc/tezca/egarza/apps/mriqc.sif -w /work \
/bids /output participant
```

-------------------------------------------------------------------------

# Viejo

# MRIQC para humanos

Se recomienda usar contenedores basados en `docker` o `singularity`.
Aquí hay un video con instrucciones similares como Tutorial: [Curso Redes - Practica MRIQC 5 - Quality Control](https://youtu.be/SyqWGyHzMeU?si=ol57QqcBbJo61-ks)

## Instalar Docker

Se instala Docker Engine de la página [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/).
Una vez instalado, ya puede utilizarse con `mriqc`.
Aquí hay más sobre estas instrucciones para MRIQC: [https://www.nipreps.org/apps/docker/](https://www.nipreps.org/apps/docker/)

## Instalar MRIQC en contenedor

Docker generalmente corre con el comando `sudo`

Para instalar `mriqc` solo hay que correrlo con docker la primera vez.

Por ejemplo, pueden correr esto:

```sudo docker run -it nipreps/mriqc:latest --version```

Docker bajará todos los archivos necesarios y los instalará. Esto puede pesar mucho y tardarse tiempo.

## Correr MRIQC

Los archivos deben estar en formato BIDS.

Para correr un solo participante, por ejemplo el `sub-112` y el `sub-115`

```sudo docker run -it --rm -v /path/to/data/bids:/data:ro -v /path/to/output:/out nipreps/mriqc:latest /data /out participant --participant_label label```

o en el ejemplo:

```
sudo docker run -ti --rm \
-v $curso/data_00_basic:/data:ro \
-v $curso/derivatives/mriqc:/out \
nipreps/mriqc \
/data /out \
participant --participant_label 112 115
```

Para correr a todos los participantes:

```sudo docker run -it --rm -v /path/to/data/bids:/data:ro -v /path/to/output:/out nipreps/mriqc:latest /data /out participant```

```
sudo docker run -ti --rm \
-v $curso/data_00_basic:/data:ro \
-v $curso/derivatives/mriqc:/out \
nipreps/mriqc \
/data /out \
participant
```

Ya que corra a todos, podemos correr el análisis de grupo.

```sudo docker run -it --rm -v /path/to/data/bids:/data:ro -v /path/to/output:/out nipreps/mriqc:latest /data /out group```

```
sudo docker run -ti --rm \
-v $curso/data_00_basic:/data:ro \
-v $curso/derivatives/mriqc:/out \
nipreps/mriqc \
/data /out \
group
```

## Correr MRIQC en el cluster C13 alias Don Clusterio (Ejemplo Opcional)

Se usa `singularity` en lugar de `docker`. 

Cargar `singularity` con el comando:

```module load apptainer/```


Primero se crea un contenedor dentro de nuestro folder

```singularity build mriqc.sif docker://nipreps/mriqc```

Luego se corre con `singularity` usando `fsl_sub`

```fsl_sub -N sub-20 singularity run -B /path/to/data/bids -B /path/to/output mriqc.sif -m T1w bold --fd_thres 0.5 /bids /out participant --participant_label 020 ```








