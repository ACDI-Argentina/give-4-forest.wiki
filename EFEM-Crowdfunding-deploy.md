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

### Despliegue de nuevas versiones en testing
Los repositorios de la dapp y feathers cuentan con [actions](https://github.com/features/actions) que automatizan el proceso de generación de nuevas imágenes y el despliegue en algunos casos.  
En el caso de la *dapp*, los **push sobre la rama master** disparan un action que se encarga de armar el build de producción y dejarlo
disponible en https://beta.give4forest.org.  
En el caso de *feathers*, los **push sobre la rama master** disparan un action que crea una nueva imagen de contenedor para *acdi/give4forests-dapp:latest*. La imagen es subida automáticamente a dockerhub, pero para actualizar la versión en la máquina virtual es necesario ejecutar lo siguiente `` docker pull acdi/give4forests-dapp:latest``. También puede ser necesario actualizar las versiones dentro de los archivos de docker-compose.  

Para comprobar que versión de la dapp es la que se está utilizando actualmente, se puede consultar el siguiente link: https://beta.give4forest.org/version.html



## Producción (https://give4forest.org)
El despliegue en el ambiente productivo es similar al del ambiente de testing, pero se ejecuta en una máquina virtual distinta. Esto permite mejorar el aislamiento entre los distintos entornos.  
Los subdominios disponibles son los siguientes:

https://give4forest.org           
https://ipfs.give4forest.org  
https://feathers.give4forest.org

### Despliegue de nuevas versiones en producción 
Los repositorios de la dapp y feathers cuentan con actions que facilitan el despliegue de nuevas versiones para el ambiente productivo.  

En el caso de la dapp, existe un action que se ejecuta cuando se agregan nuevos tags de la forma [0-9]+.[0-9]+.[0-9]+. El mismo se encarga de generar el build de React con la configuración del ambiente productivo (esto incluye la dirección del smart contract en RSK Mainnet) y de dejarlo disponible en el servidor de producción en un directorio cuyo nombre es igual al tag utilizado. 
Luego tenemos un link simbólico (*/home/deployer/dapp*) que usamos para especifiar la versión que queremos que usar.  
Al no sobreescribir el directorio con la versión previa ,tenemos la posibilidad de realizar un rollback si algo salio mal.

En el caso de feathers, existe un actions que se ejecuta al crear tags de la forma [0-9]+.[0-9]+.[0-9]+
Este se encarga de generar y subir a dockerhub imagenes con los tags utilizados en el repositorio.
A modo de ejemplo, una imagen generada por este action será de la forma: *acdi/give4forests-feathers:1.0.0* 

Actualmente los contenedores no se actualizan automáticamente en los servidores. Es necesario conectarse mediante ssh y modificar los docker-compose.yml para que referencien a las versiones deseadas.
