# Despliegue

En esta sección de describe el despliegue de la aplicación en cada ambiente.

## Testing

El despliegue en el ambiente de Testing se visualiza a continuación:

![Deploy Testing](images/deploy/deploy-testing.png)

Sobre *Google Cloud Platfrom* se cuenta con una máquina virtual utilizando el producto *Compute Engine*. Dicha VM tiene instalado *Docker* y *Docker Compose* para la ejecución de los contenedores.

En la VM se levantan los contenedores de *Dapp*, *Feathers*, *MongoDB* e *IPFS*.

El nodo *IPFS* se utiliza como Gateway de la *Dapp* en el browser. Para asegurar la persistencia de los recursos almacenados en IPFS se utiliza el servicio de Pinning de *Pinata*.

No se cuenta con un nodo propio de la Blockchain de *RSK*, sino que se utiliza el nodo público de la red *Testnet* accesible desde https://public-node.testnet.rsk.co.

Dapp: http://35.239.193.190