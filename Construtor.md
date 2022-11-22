# Construtor

Para utilizar as funções, é necessário iniciar o construtor utilizando as definições preferenciais que deseja colher. O construtor possui algumas opções que podem ser alteradas utilizando a Variável Global ``config``.

## Instalação & construção.

`Bookmaker-builder` está disponível no gerenciador de pacotes [NPM](https://www.npmjs.com/package/bookmaker-builder). Instale através do comando ```npm install bookmaker-builder --save``` e depois importe dentro do seu projeto. Utilize Javascript Procedural ou ES6.

```js
import BookMaker from "bookmaker-builder";

const book = new BookMaker();

var sports = await book.Sports();
```

## Opções do construtor

Por padrão, o construtor ja possui algumas configurações que você pode consultar em ``book.config``. Porem, algumas configurações podem ser alteradas ou manipuladas atraves do construtor ```new BookMaker()```.

| opção | descrição | Tipo
|-------|-----------|-------
| ``provider`` | Provedor de serviço da API. consulte a lista de provedores em: [Inicio](https://github.com/victorratts13/bookmaker-builder/wiki/Inicio#introdu%C3%A7%C3%A3o) | String
| ``lang`` | Língua / idioma dos dados retornados | String
| ``server`` | Servidor de dados de serviço. Atualmente 2 servidores estão disponíveis. Por padrão, o servidor `America:Montevideo` é o escolhido. | String
| ``index`` | Indice de busca da API interna. | String