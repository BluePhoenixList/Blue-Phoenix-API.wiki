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

Com a sua Key você poderá atualizar as informações do seu bot para gerar uma Key você precisa [clicar aqui](https://bluephoenixlist/api)

### EndPoints

#### Pegar informações de um bot
* `GET` https://bluephoenixlist/api/bot/{id}

| Parâmetros  | Descrição   |
| ----------- | ----------- |
|     id      | O id do bot que está sendo buscado.        |

* Retornará um objeto parecido com esse:
~~~javascript
{
  username: String,
  id: String,
  avatar: String,
  data: {
    votos: Number,
    descricao: String?,
    descricao_curta: String?,
    linguagem: String,
    id_do_dono: String,
    tags: Array | String | null,
    prefixo: String,
    website: String?,
    suporte: String?,
    banner: String?
  }
}
~~~

#### Pegar informações de um user:
* `GET` https://bluephoenixlist/api/user/{id}

| Parâmetros  | Descrição   |
| ----------- | ----------- |
|     id      | O id do usuário que está sendo buscado.        |

* No parâmetro `bots` retornará um array de bots com o objeto acima ou então `null` se o user não tiver bots.
* Retornará um objeto parecido com esse:
~~~javascript
{
  username: String,
  id: String,
  avatar: String,
  bio: String?,
  bots: Array?
}
~~~