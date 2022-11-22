# Bem vindo ao Bookmaker-Builder

Construa casas de apostas utilizando dados das principais casas de aposta do mercado. Baseada na biblioteca [Radar-sports](https://github.com/victorratts13/radar-sport-api), você pode construir uma API simples que irá auxiliar na construção de uma casa de apostas com suporte a historico de jogos, tabela de partidas, mais de 20 categorias de esportes, esportes ao vivo, Mais de 100 opções de mercados e construtor de Odds.

## Introdução

A biblioteca Utiliza de uma API derivada do Sport-Radar que se conecta com as principais casas de aposta do mercado. Essa API fornece dados importantes de Jogos, ligas, Temporadas, times, cotações, opções de percados, Odds e Esportes. Você pode olhar uma lista de Casas de aposta Suportadas pela API:

- bet365
- betway
- betFair
- betano
- rivalo
- tipbet
- 888sport
- sportingbet

>- Nota: A lista de apostas pode ser ainda maior. Para mais informações, consulte a Documentação da clase de construção e primeiros passos para saber se alguma casa de aposta especifica é suportada pela API.

## Inicio Rápido

Caso queira testar ou executar um projeto simples, Sega os passos abaixo:

1 - Instale através do NPM ou Yarn as dependências necessárias:

NPM: 
```bash
npm install bookmaker-builder --save
```
YARN
```sh
yarn add bookmaker-builder
```

>- Nota: Você pode Clonar o repositório e importar dentro do seu projeto através do ``` git clone https://github.com/victorratts13/bookmaker-builder.git ```. 

2 - Importe dentro do seu projeto / sistema:

Com javascript procedural (importação classica)

```js
const BookMaker = require('bookmaker-builder');
```

Com ES6

```js
import BookMaker from "bookmaker-builder";
```
3 - Chame o construtor:

```js
const book = new BookMaker({
    provider: 'bet365', // Provedor - casa de aposta que fornece os dados.
    lang: 'pt', // língua dos dados retornados
    server: 'America:Montevideo', // Servidor (pode utilizar America:Montevideo ou Europe:Berlin)
    index: '/41/0' // Indice da API.
});
```

Ou use apenas

```js
/*
* Por padrão os dados construídos
* são derivados do SportRadar, caso não defina 
* A casa de apostas de onde deseja obter os dados.
*/
const book = new BookMaker();
```

>- Para mais detalhes, veja a sessão de ``construtor`` para ver os detalhes completos.



