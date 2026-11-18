#AI

## Resumo
Para usar o mythic server com mcp devemos seguir esses passos

```
# Aqui a gente atualiza os pacotes do sistema e verifica se está tudo certo com # docker e docker compose

sudo apt update && sudo apt upgrade -y
docker --version
docker-compose --version
```

```
# Aqui clonamos o repo do mythic server e nele executamos o make para fazer os containers subirem e as demais configurações serem feitas
git clone https://github.com/its-a-feature/Mythic.git
cd Mythic
sudo make
``` 

```
# Aqui iniciamos os containers e verificamos o status para ver se ta tudo certo
sudo ./mythic-cli start
sudo ./mythic-cli status

# Aqui vemos as informações do usuário admin e password dele para acessar o painel web 
sudo ./mythic-cli config get admin_user
sudo ./mythic-cli config get admin_password
``` 

``` 
# Aqui instalamos os agentes para podermos criar os payloads deles para inserirmos no alvo
sudo ./mythic-cli install github https://github.com/MythicAgents/apfell
sudo ./mythic-cli install github https://github.com/MythicAgents/apollo
sudo ./mythic-cli install github https://github.com/MythicAgents/poseidon
``` 

```
# Aqui instalamos os perfis de C2 para conseguirmos comunicar com os agentes
sudo ./mythic-cli install github https://github.com/MythicC2Profiles/http
sudo ./mythic-cli install github https://github.com/MythicC2Profiles/websocket
```

```
# Agora clonamos o mcp para podermos usar ele para conectar no hermes agent
git clone https://github.com/xpn/mythic_mcp

# Aqui iremos baixar as dependencias e criar o venv 
uv sync
```

```
Depois no hermes agente iremos adicionar o MCP para permitir que comuniquemos com o mythic server.

"mythic": {
"command": "<PATH>/.venv/bin/python3",
"args": [
"<PATH>/main.py",
"mythic_admin",
"<PASSWORD>",
"localhost",
"7443"
]
``` 

Após isso só precisamos criar o payload , mandar para o alvo , criar nosso servidor python web server e no alvo executar o agente. Com isso já podemos mandar comandos na IA para ela executar o que queremos no alvo , os resultados são enviados via http pelo agente para nosso web server que o mythic pega esses resultado e joga para o MCP na qual o MCP joga para IA que nos devolve esse resultado e nos mostra insights sobre o que pedimos.

