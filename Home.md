# Blue Phoenix API
##### Veja aqui a documentação e como usar a API da botlist [Blue Phoenix](https://bluephoenixlist.tk)

### Documentação da API Rest

#### Referência
A URL principal da API é:
* https://bluephoenixlist/api

> Os tipos marcados com `?` será do tipo marcado ou então `null`

### EndPoints

#### Pegar informações de um bot
* `GET` https://bluephoenixlist/api/bot/{id}

| Parâmetros  | Descrição   |
| ----------- | ----------- |
|     id      | O id do bot que está sendo buscado.        |

* Retornará um objeto parecido com esse:
~~~javascript
Bot {
  username: String,
  _id: String,
  avatar: String,
  votes: Array | Object | null,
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

| Elementos   | Tipo | Descrição   |
| ----------- | ---- | ----------- |
|   username  |String| O nome do bot|
|   _id       |String|O mesmo id passado no parâmetro
|   avatar    |String|O avatar do bot |
| votes | Array? | Retorna um array ou um objeto(s) { User } de todos os usuários que votaram nesse bot |
| data | Object | Toda a data desse bot |
| data.votos | Number | A quantidade de bots |
| data.descricao | String? | A descrição do bot |
| data.descricao_curta | String? | A descrição curta do bot |
| data.linguagem | String | A linguagem do bot |
| data.id_do_dono | String | O id do dono do bot |
| data.tags | Array?String?null | As tags do bot |
| data.prefixo | String | O prefixo do bot |
| data.website | String? | A URL do site do bot |
| data.suporte | String? | A URL do servidor de suporte do bot|
| data.banner | String? | A URL da imagem do banner do bot |

#### Pegar informações de um user:
* `GET` https://bluephoenixlist/api/user/{id}

| Parâmetros  | Descrição   |
| ----------- | ----------- |
|     id      | O id do usuário que está sendo buscado.        |

* No parâmetro `bots` retornará um array de bots com o objeto acima ou então `null` se o user não tiver bots.
* Retornará um objeto parecido com esse:
~~~javascript
User {
  username: String,
  _id: String,
  avatar: String,
  bio: String?,
  bots: Array | Object | null
}
~~~
| Elementos | Tipo  | Descrição   |
| --------- | ------| ------------|
|     username      | String | O id do bot que está sendo buscado. |
| _id | String | O mesmo id passado pelo parâmetro |
| avatar | String | O avatar do user |
| bio | String? | A biografia do perfil do user |
| bots | Array?Object?null | Retorna um array ou um objeto(s) { Bot } de todos os bots do user |