# Miscelaneo

## Conversión RBTC / USD

El smart contract almacena las cantidades de dinero FIAT en centavos de dólar con una precisión de 2 decimales.

Por ejemplo: USD 203.09 es almacenado como un entero 20309.

La conversión de RBTC / USD y veceversa se realiza teniendo de referencia la equivalencia de USD 0.01 en RBTC medido en Wei.

Por ejemplo: 1 RBTC = 100 USD (10000 centavos USD)

- 1 RBTC      = 1000000000000000000 Wei
- 100 USD     = 10000 * 0.01 USD
- 0.01 USD    = 100000000000000 Wei