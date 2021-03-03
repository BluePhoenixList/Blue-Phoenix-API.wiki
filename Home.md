# Blue Phoenix API
##### Veja aqui a documentação e como usar a API da botlist [Blue Phoenix](https://bluephoenixlist.tk)

### Documentação da API Rest

#### Referência
A URL principal da API é:
* https://bluephoenixlist/api

> Os tipos marcados com `?` será do tipo marcado ou então `null`

#### API Key
Para algumas requisições `POST` você precisará de uma Key para poder efetuar a requisição a Key será parecida com essa:
* `A38zJskeo8sjemxhc63jsndk92jsmlskfu2920djcnslso`

Como a sua Key você poderá atualizar as informações do seu bot para gerar uma Key você precisa [clicar aqui](https://bluephoenixlist/api)

### EndPoints

#### Pegar informações de um bot
* `GET` https://bluephoenixlist/api/bot/{id}
* Retornará um objeto parecido com esse:
~~~javascript
{
  username: String,
  id: String,
  votos: Number,
  descricao: String?,
  descricao_curta: String?,
  id_do_dono: Number,
  guilds: Number?,
  users: Number?,
  shards: Number?
}
~~~

#### Pegar informações de um user:
* `GET` https://bluephoenixlist/api/user/{id}
* Retornará um objeto parecido com esse
* No parâmetro `bots` retornará um array de bots com o objeto acima ou então `null` se o user não tiver bots.
~~~javascript
{
  username: String,
  id: String,
  bots: [Array]?
}
~~~