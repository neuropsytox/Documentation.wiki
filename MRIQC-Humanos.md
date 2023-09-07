# MRIQC para humanos

Se recomienda usar contenedores basados en `docker` o `singularity`.

## Instalar Docker

Se instala Docker Engine de la página [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/).
Una vez instalado, ya puede utilizarse con `mriqc`.
Aquí hay más sobre estas instrucciones para MRIQC: [https://mriqc.readthedocs.io/en/latest/docker.html](https://mriqc.readthedocs.io/en/latest/docker.html)

Docker generalmente corre con el comando `sudo`

sudo docker run -it --rm -v /mnt/d/Trabajo/Academia/Docencia/Cursos/2023/CursoRedes_2023/Practica/raw20:/data:ro -v /mnt/d/Trabajo/Academia/Docencia/Cursos/2023/CursoRedes_2023/Practica/practica20mriqcout:/out nipreps/mriqc:latest -m T1w bold --fd_thres 0.5 /data /out participant --participant_label 020

