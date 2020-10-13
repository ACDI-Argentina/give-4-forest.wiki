# Despliegue

En esta sección de describe el despliegue de la aplicación en cada ambiente.

## Testing

El despliegue en el ambiente de Testing se visualiza a continuación:

![Deploy Testing](images/deploy/deploy-testing.png)

Sobre *[Google Cloud Platform](https://cloud.google.com/)* se cuenta con una máquina virtual utilizando el producto *Compute Engine*. Dicha VM tiene instalado *Docker* y *Docker Compose* para la ejecución de los contenedores.

En la VM se levantan los contenedores de *Dapp*, *Feathers*, *MongoDB* e *IPFS*.

El nodo *IPFS* se utiliza como Gateway de la *Dapp* en el browser. Para asegurar la persistencia de los recursos almacenados en IPFS se utiliza el servicio de Pinning de *Pinata*.

No se cuenta con un nodo propio de la Blockchain de *RSK*, sino que se utiliza el nodo público de la red *Testnet* accesible desde https://public-node.testnet.rsk.co.


## Pasos para el despliegue de nuevas imagenes en testing

Es importante que el código de la versión a construir se encuentre en *\${EFEM_ARTIFACTS_PATH}/dapp/app* y *\${EFEM_ARTIFACTS_PATH}/feathers/app* respectivamente. Esto es asi porque en las instrucciones de build, se utilizan como directorios dapp y feathers de forma relativa. 

La instruccion [build](https://docs.docker.com/compose/compose-file/#build) del compose file, le indica a docker cual es el directorio que debe utilizar para construir una imagen. Se espera que en ese directorio se encuentre el archivo Dockerfile junto con el resto de recursos necesarios.

### Construcción de images y subida a [DockerHub](https://hub.docker.com/)
```
IMG_TAG=v1.0.0-alpha.3

cd ${EFEM_ARTIFACTS_PATH}
SERVICE_NAME=efem-dapp 
IMAGE_NAME=acdi/give4forests-dapp

docker-compose -f docker-compose.yml -f docker-compose.development.yml build ${SERVICE_NAME}

docker tag ${IMAGE_NAME}:latest ${IMAGE_NAME}:${IMG_TAG}

docker push ${IMAGE_NAME}:${IMG_TAG}
docker push ${IMAGE_NAME}:latest
```


### Actualización de la imagen en el entorno destino (staging)
Nos conectamos por ssh a la VM destino, y hacemos lo siguiente

Obtenemos la nueva imagen:
```
docker pull acdi/give4forests-dapp:latest
```
Podemos verificar que las imagenes se hayan descargado correctamente ejecutando
```
docker image ls
```

Actualizamos las variables de entorno desde el archivo **docker-compose.staging.yml**, esto suele ser necesario para actualizar el address del smart contract de crowdfunding

Detenemos y borramos el contenedor a actualizar
```
SERVICE_NAME=efem-dapp
docker stop ${SERVICE_NAME} && docker rm ${SERVICE_NAME}
cd ${EFEM_ARTIFACTS_PATH}
docker-compose -f docker-compose.yml -f docker-compose.staging.yml up -d ${SERVICE_NAME}
```



Dapp: http://34.122.49.162