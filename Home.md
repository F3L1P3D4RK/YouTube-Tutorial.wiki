# como acessar o VSCode de navegador
### 1° crie um projeto na [Repl.it](https://replit.com) usando a linguagem Bash
![projeto](https://cdn.discordapp.com/attachments/832675230459232296/834828322533539850/IMG-20210422-WA0097.jpg)

### 2° coloque em main.sh o código abaixo:
```
if [[ ! -d code-server-3.9.3-linux-amd64 ]]
then
    wget https://github.com/cdr/code-server/releases/download/v3.9.3/code-server-3.9.3-linux-amd64.tar.gz
    tar xvzf code-server-3.9.3-linux-amd64.tar.gz
fi

cd code-server-3.9.3-linux-amd64/bin

# ./code-server --install-extension extension.id

./code-server --bind-addr 0.0.0.0:8080 --auth password 
```

### 3° em .env cria uma variável "PASSWORD" e coloque uma senha no valor 
![senha](https://cdn.discordapp.com/attachments/832675230459232296/834829515389010021/IMG-20210422-WA0098.jpg)

### 4° dar run e esperar todo o processo carregar depois usar o link em uma nova aba e colocar a sua senha do arquivo .env