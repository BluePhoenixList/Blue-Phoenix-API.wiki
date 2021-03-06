# BluePhoenix API
**Esse módulo foi feito para ajudar as pessoas a usar a api da [BluePhoenix](https://github.com/BluePhoenixList/Blue-Phoenix-API/wiki)**

## Instalação
```
npm install bpl-helper
```

# Exemplos de uso com [Discord.js]()

### Exemplo de vote listener

~~~javascript
const Discord = require("discord.js");
const client = new Discord.Client();
const bplHelper = require("bpl-helper");
const helper = new bplHelper("id_do_seu_bot");

helper.on("ready", (socket) => {
  console.log("BluePhoenix Helper conectado com sucesso!");
});

helper.on("vote", data => {
  client.channels.cache.get("algum_id").send(`Opa, ${data.user.username} acabou de votar em mim, agora eu tenho ${data.bot.votos} votos!!`);
});

client.login("TOKEN");
~~~

### Exemplos de achar um usuário

~~~javascript
const Discord = require("discord.js");
const client = new Discord.Client();
const bplHelper = require("bpl-helper");
const helper = new bplHelper("id_do_seu_bot");

helper.getUser("id_de_um_user").then(data => {
  console.log(data);
}).catch(err => {
  console.log(err);
});
~~~

### Exemplos de achar um bot.

~~~javascript
const Discord = require("discord.js");
const client = new Discord.Client();
const bplHelper = require("bpl-helper");
const helper = new bplHelper("id_do_seu_bot");

helper.getBot("id_de_um_bot").then(data => {
  console.log(data);
}).catch(err => {
  console.log(err);
});
~~~