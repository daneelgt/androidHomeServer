# Do NAS ao Servidor de Minecraft 🎮
Se você tem um celular Android encostado na gaveta ou quer transformar o seu aparelho principal em uma verdadeira máquina de guerra, veio ao lugar certo.

Este guia vai te ensinar o passo a passo definitivo para transformar o seu Android em um servidor NAS caseiro (com interface web para gerenciar arquivos) e, de quebra, rodar um servidor multiplayer de Minecraft (PaperMC 1.20.4) estável para jogar em LAN ou com os amigos de fora da sua rede. Tudo isso usando o poder do Termux! 🚀

### Parte 1: Transformando o Celular em um NAS Caseiro
1. Preparando o Terreno (Instalação)

    > ⚠️ ATENÇÃO: Baixe o Termux e o Termux:Boot exclusivamente pela loja F-Droid. A versão da Google Play Store está totalmente desatualizada e vai quebrar seus pacotes.

Abra o Termux e atualize os repositórios (digite y ou apenas dê Enter caso ele pergunte algo):
```bash
pkg update && pkg upgrade -y
```
Agora, dê permissão para o Termux acessar os arquivos do seu celular:
```bash
termux-setup-storage
```
### 2. Configurando o Acesso Remoto (SSH)
Para não ter que ficar digitando em tela de celular, vamos instalar o OpenSSH para você controlar tudo direto pelo terminal do seu PC:
```bash
pkg install openssh -y
```
Por padrão, o Termux bloqueia logins SSH sem senha definida. Vamos criar uma senha forte para o seu usuário:
```bash
passwd
```
(Digite sua senha e dê Enter. Os caracteres não vão aparecer na tela, é normal por segurança!).

Inicie o servidor SSH:
```bash
sshd
```

Para garantir que o SSH sempre inicie quando você abrir o Termux, adicione-o ao seu arquivo de inicialização:
```bash
echo "sshd" >> ~/.bashrc
```
## 3. Instalando o File Browser (A Interface Web do seu NAS)
O File Browser vai criar uma interface linda no seu navegador para você arrastar, baixar e organizar arquivos do celular.

Baixe e instale o script oficial:
```bash
curl -fsSL https://raw.githubusercontent.com/filebrowser/get/master/get.sh | bash
```
Antes de iniciar, precisamos criar o banco de dados e o usuário administrador. Siga esta ordem exata de comandos:
```bash
# Inicializa as configurações
filebrowser config init

# Define onde o banco de dados vai ficar salvo
filebrowser config set --database ~/.termux/filebrowser.db

# Cria o usuário admin (Substitua SUA_SENHA_AQUI pela senha que desejar)
filebrowser users add admin SUA_SENHA_AQUI --perm.admin
```
Para iniciar o File Browser apontando para a memória interna do seu celular:
```bash
filebrowser -a 0.0.0.0 -p 8080 -r ~/storage/shared
```
``-a 0.0.0.0 `` — Aceita conexões de qualquer dispositivo na sua rede local.

``-p 8080`` — Porta de acesso na rede.

``-r ~/storage/shared`` — Define a pasta raiz que será exibida (toda a memória interna compartilhada).

### 4. Automatizando Tudo com Termux:Boot
Ninguém merece ter que reconfigurar tudo se o celular descarregar ou reiniciar. Vamos fazer o servidor ligar sozinho junto com o aparelho!

Evite que o sistema do Android coloque o Termux para dormir:
```bash
termux-wake-lock
```
Crie a pasta de inicialização do Termux:Boot:
```bash
mkdir -p ~/.termux/boot
```
Crie o script de inicialização usando o editor de texto nano:
```bash
nano ~/.termux/boot/start-services.sh
```
Cole o seguinte conteúdo lá dentro:
```bash
#!/data/data/com.termux/files/usr/bin/sh
termux-wake-lock
sshd
filebrowser -a 0.0.0.0 -p 8080 -r ~/storage/shared --database /data/data/com.termux/files/home/.termux/filebrowser.db > /dev/null 2>&1 &
```
(Para salvar no nano: aperte Ctrl + O, depois Enter. Para sair: Ctrl + X).

Dê permissão de execução para o script:
```bash
chmod +x ~/.termux/boot/start-services.sh
```
Abra o aplicativo Termux:Boot no seu celular pelo menos uma vez para ativar o recurso no sistema.

### 5. Como Acessar o NAS e Monitorar
Descubra o IP local do seu celular rodando:
```bash
ifconfig
```
Procure pela seção wlan0. O seu IP vai estar logo à frente de inet (algo como 192.168.1.123).
No navegador do seu PC ou celular, digite:
``http://SEU_IP_AQUI:8080``
Se quiser monitorar o uso de memória RAM e do processador do celular em tempo real pelo terminal, instale o htop:
```bash
pkg install htop -y
htop
```
---

# Como fazer um servidor de Minecraft dentro do Servidor Caseiro no Celular via Termux (PaperMC 1.20.4)
Agora que o seu terminal está acessível pelo PC via SSH, conecte-se a ele para facilitar a digitação:
```bash
# No terminal do seu computador (Linux/Windows)
ssh SEU_IP_DO_CELULAR -p 8022
```
### 1. Instalando as Dependências do Java
Para rodar a versão 1.20.4 do Minecraft, precisamos do Java 17. Vamos instalá-lo junto com o utilitário wget:
```bash
pkg install openjdk-17 wget -y
```
### 2. Baixando o Servidor
Crie uma pasta dedicada para o jogo e entre nela:
```bash
mkdir ~/minecraft && cd ~/minecraft
```
Faça o download do build estável do PaperMC:
```bash
wget https://api.papermc.io/v2/projects/paper/versions/1.20.4/builds/497/downloads/paper-1.20.4-497.jar -O server.jar
```
Aceite os termos de uso (EULA) do Minecraft:
```bash
echo "eula=true" > eula.txt
```
### 3. Ligando o Servidor na Rede Local (LAN)
Para rodar o servidor alocando um limite máximo de 2GB de RAM e 1GB inicial (ajuste conforme o hardware do seu celular):
```bash
java -Xmx2G -Xms1G -jar server.jar nogui
```
Quando o terminal exibir a mensagem ``[Server thread/INFO]: Done!``, seu servidor está online!
Para jogar com quem está na mesma casa (LAN): Basta abrir o Minecraft, ir em Multiplayer, adicionar servidor e colocar o IP do celular (ex: 192.168.1.123:25565).

---

# Abrindo o Servidor para Amigos Fora da Rede (Online)
Se os seus amigos moram longe, eles não vão conseguir usar seu IP local (192.168.x.x). 
Precisamos criar um túnel seguro para a internet.

## Usando o Pinggy (A mais rápida e recomendada)
```bash
ssh -p 443 -R 0:localhost:25565 tcp@a.pinggy.io
```
Ele vai gerar uma linha parecida com esta no painel:
``tcp://aacow-2804-d45-b034.run.pinggy-free.link:38025``
O que passar para os seus amigos? Remova o ``tcp://`` do início e mande apenas o texto e a porta final. Exemplo:
```bash
aacow-2804-d45-b034.run.pinggy-free.link:38025
```
> Na versão gratuita, o link expira após 60 minutos. Se fechar, basta rodar o comando de novo e mandar o novo endereço gerado.

# Dicas de Sobrevivência do Servidor
- **Mantenha as abas abertas: Se você fechar o Termux ou encerrar os processos com Ctrl + C, tanto o NAS quanto o Minecraft cairão na hora.**
- **Ajuste de RAM: Se o servidor de Minecraft fechar sozinho com erro de Out of Memory, altere o comando de inicialização diminuindo o limite de memória para -Xmx1G -Xms512M.**

---

<div align="center">
  <p>Feito com ☕ e muito terminal por <a href="https://github.com/daneelgt">daneelgt</a></p>
    <p>Se curtiu esse projeto, deixa uma ⭐️ no repositório!</p>
</div>
