### Introducción 
Para obtener las cotizaciones de los tokens Efem hace uso de oráculos. Estos mismos constan de una parte on-chain conformada por un conjuntos de smart contracts, y una parte de off-chain, que son programas que recolectan datos del mundo exterior y se los comunican a los smart contracts. Debido a su parte off-chain son un componente crítico con respecto a la seguridad de muchos sistemas basados en blockchain. Cómo la implementación de un oráculo completamente descentralizado y seguro llevaria una cantidad considerable de tiempo, se optó por utilizar uno provisto por Money On Chain. A continuación se detalla como se llevo adelante dicha implementación.

### Interacción entre componentes
El smart contract de Crowdfunding delega la función de obtener las cotizaciones de los tokens al smart contract ExchangeRateProvider,
en el siguiente diagrama se muestra la secuencia de interacciones entre los smart contracts de Efem y otros externos.
![Oraculos-crowdfunding](https://user-images.githubusercontent.com/32737769/97764144-67bd5f00-1aec-11eb-818a-250ffce09538.png)

El ExchangeRateProvider actua como un intermediario con los proveedores reales de precios. Esto nos permite aislar al smart contract de Crowdfunding de cambios en las interfaces de los providers y de los distintos formatos que pueden proporcionar los proveedores.Una vez que obtiene las cotizaciones,se encarga de realizar las conversiones necesarias para devolverselas a Crowdfunding en un formato uniforme.

### Actualización 
El ExchangeRateProvider utilizado puede ser actualizado en cualquier momento, siempre que se tengan los permisos para realizar dicha acción.
Esto nos permite implementar nuevas versiones en donde se soporten las cotizaciones de nuevos tokens, sin tener que hacer ningún cambio sobre 
el smart contract de Crowdfunding

#### ExchangeRate

El formato establecido se denomina ExchangeRate, y se define como la cantidad de token (en wei) equivalente a 0.01 USD.

weiUSD = wUSD = 1e-18 USD
Para el caso del RBTC, MoC devuelve la cotización en wUSD. Por ejemplo,
1 BTC = 13600.90 USD
1 BTC = 13600900000000000000000 wUSD

Se calcula de la siguiente manera:
````
 10**18 wei token = 10**18 price wUSD (1 USD)
   ${X} wei token = 10**16 price wUSD (0.01 USD)

Por regla de 3 simple:

    (10**16) * (10**18)
  -------------------------  = RATE
   usd PRICE * (10**18)

    (10**34)
  -------------  = RATE
   price wUSD

````

En este caso, el ExchangeRate será de 735245461697 wei, es decir que:
````
 0.01 USD = 735245461697 wei RBTC
````
