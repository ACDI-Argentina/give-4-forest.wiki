# Crowdfunding Smart Contract

Permite registrar donaciones, transferencia de los fondos entre los presupuestos de las distintas entidades y el desembolso de los mismos para el financiamiento de las tareas de los proyectos.

A continuación se visualizan los componentes que conforma el smart contract.

![Crowdfunding Contract Componentes](images/design/contract/crowdfunding-components.svg)

<a name="crowdfunding-components">Figura 1</a>: **Componentes del smart contract Crowdfunding**

Como se observa, existen 2 smart contracts que constituyen la funcionalidad de crowdfunding.

- **Crowdfunding**: este es el smart contract principal, encargado de exponer servicios para registrar donaciones, transferir los fondos entre los presupuestos de las entidades y retirar los mismos del sistema. Mantiene como estado los datos de Dacs, Campaigns, Milestones, Presupuestos y Donaciones. Además expone servicios para la gestión de dichas entidades. Delega la implementación de los servicios en [librerías](https://solidity.readthedocs.io/en/v0.4.24/contracts.html#libraries) específicas según los datos tratados y reducir el bytecode por restricción [EIP 170](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-170.md).
- **Vault**: permite registrar todos los fondos del smart contract *Crowdfunding*. Este smart contract no provee de servicios a los actores y puede ser únicamente utilizado por el smart contract principal.

Ambos smart constracts son [AragonApp](https://hack.aragon.org/docs/aragonos-ref#aragonapp). El diseño de los mismos siguen los lineamientos de Aragon para que formen parte de las apps de una DAO.

En el storage del smart contract de almacenan los datos on-chain de la aplicación como se visualizan a continuación.

![Crowdfunding Contract Storage](images/design/contract/crowdfunding-storage.svg)

<a name="crowdfunding-storage">Figura 2</a>: **Datos On-Chain de la aplicación**

Observaciones sobre las entructuras de datos:

- Las estructuras de *DAC*, *Campaign* y *Milestone* son especializaciones de *Entity*. Existe una única generación identificaciones de *Entity*, la cual es compartida por las especializaciones.
- Los datos se almacenan siguiendo el patrón [iterable mapping](https://solidity.readthedocs.io/en/v0.6.11/types.html?highlight=iterable%20mapping#iterable-mappings).
- Donde se necesita información descriptiva para una estructura de datos, se almacena el [Content Identifiers (CID)](https://docs.ipfs.io/concepts/content-addressing/) de IPFS con la información.

## Seguridad

El control de acceso a los servicios del smart contract se realiza a través de [ACLs de Aragon](https://hack.aragon.org/docs/acl-intro). La verificación se realiza embebida en el smart contract y depende de la definición y datos de la entidad con la cual se realiza la transacción.