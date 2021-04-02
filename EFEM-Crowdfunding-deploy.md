# Despliegue

En esta sección de describe el despliegue de la aplicación en cada ambiente.

## Testing (https://beta.give4forest.org)
El despliegue en el ambiente de Testing se visualiza a continuación:

![Deploy Testing](images/deploy/deploy-testing.png)

El ambiente de testing se ejecuta sobre una máquina virtual de algún proveedor de internet. Utilizamos docker y docker-compose para la ejecución de contenedores con las distintas partes de la solución, evitando asi posibles conflictos de dependencias.
El proveedor que estamos utilizando es [Digital Ocean](https://www.digitalocean.com/), pero es relativamente sencillo moverse a otros.  
En esta VM se levantan los contenedores de Feathers e IPFS. Anteriormente existian contenedores para la dapp y mongodb, pero se reemplazaron de la siguiente manera:
* La dapp se construye de la forma especificada en [React Production Build](https://reactjs.org/docs/optimizing-performance.html#use-the-production-build). Se genera de esta forma un directorio de recursos estáticos que podemos servir con cualquier servidor web, en nuestro caso utilizamos Nginx.
* La instancia local de mongodb, fue reemplazada mediante el uso de servicio [Mongo Atlas](https://www.mongodb.com/cloud/atlas), esto nos permite liberar recursos dentro de las VMs, mientras que mejora la disponibilidad.

El nodo *IPFS* se utiliza como Gateway de la *Dapp* en el browser. Para asegurar la persistencia de los recursos almacenados en IPFS se utiliza el servicio de Pinning de *Pinata*.

No se cuenta con un nodo propio de la Blockchain de *RSK*, sino que se utiliza el nodo público de la red *Testnet* accesible desde https://public-node.testnet.rsk.co.

Además de los contenedores mencionados anteriormente, utilizamos Nginx para exponer los servicios de los contenedores en distintos subdominios. En el caso del ambiente de testing, los dominios son los siguientes:

https://beta.give4forest.org           
https://ipfs.beta.give4forest.org  
https://feathers.beta.give4forest.org

## Pasos para el despliegue de nuevas imagenes en testing
Los repositorios de la dapp y feathers cuentan con [actions](https://github.com/features/actions) que automatizan el proceso de generación de nuevas imágenes y el despliegue en algunos casos.  
En el caso de la *dapp*, los **push sobre la rama master** disparan un action que se encarga de armar el build de producción y dejarlo
disponible en https://beta.give4forest.org.  
En el caso de *feathers*, los **push sobre la rama master** disparan un action que crea una nueva imagen de contenedor para *acdi/give4forests-dapp:latest*. Para actualizar la versión que se está ejecutando actualmente es necesario ejecutar 
`` docker pull acdi/give4forests-dapp:latest`` desde la máquina virtual para traer la última versión disponible desde dockerhub. También puede ser necesario actualizar las versiones dentro de los archivos de docker-compose.  
