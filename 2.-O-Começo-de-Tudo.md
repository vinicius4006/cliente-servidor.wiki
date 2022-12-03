# Configurações iniciais - Servidor

## Instalação do servidor
> Digite no terminal `sudo apt-get install nfs-kernel-server` .

![first_command](https://user-images.githubusercontent.com/28130158/205201776-84d46c28-4e40-4ec8-a87e-7903c633b1db.jpeg)

_Caso tenha dado um erro parecido com isso:_

![image](https://user-images.githubusercontent.com/28130158/205202276-fcbb6dfc-0bfd-448c-afd5-ddd593a2f28f.png)

> [Possível solução](https://linuxavante.com/corrigir-o-nome-de-usuario-nao-esta-no-arquivo-sudoers-este-incidente-sera-relatado-no-debian)

***
## Criando pastas e configurando arquivos
> Depois de ter instalado corretamente, vamos criar uma pasta para compartilhar: 
`sudo mkdir /intranet` .

![mkdir](https://user-images.githubusercontent.com/28130158/205202606-8e0919a8-fb87-4413-a0e6-6de7cc66014d.jpeg)

> Abra o arquivo `nano /etc/exports` .

![exports](https://user-images.githubusercontent.com/28130158/205202937-054a1ef1-05e1-443d-ba5b-bca65b7c587d.jpeg)

> Coloque a seguinte linha no arquivo como está abaixo `/intranet*(rw,sync,no_subtree_check,no_root_squash)` :

![rw](https://user-images.githubusercontent.com/28130158/205203548-951809b2-2c9e-46e2-bf87-fc4e113ce7ad.jpeg)

***

## Configurando Permissões
> Digite `sudo nano /etc/hosts.deny` e coloque no arquivo as linhas que estão na imagem abaixo:

![hosts.deny](https://user-images.githubusercontent.com/28130158/205205888-d3dac632-3c8b-437e-a3b9-6aa6fddb3089.jpeg)

> Depois de colocar, `CRTL + X`, `S`, `ENTER`

> Faça a mesma coisa com `sudo nano /etc/hosts.allow`:

_Lembre-se que o I.P abaixo é um exemplo, você coloca seu I.P de acordo com sua rede._

![hosts.allow](https://user-images.githubusercontent.com/28130158/205206124-934742cd-ec86-422b-b753-3c625c828c6b.jpeg)

> Agora renicie o servidor `sudo /etc/init.d/nfs-kernel-server restart` .

> Pronto, seu servidor está devidamente configurado, vamos para a próxima etapa, instalar o lado do cliente!

![Isso aí](https://www.criarmeme.com.br/meme/meme-15647-e-isso-ai-nos-somos-demais.jpg)

# Configurações iniciais - Cliente

## Instalação do cliente

> Depois de escolher um computador que será o cliente, digite o seguinte comando no terminal `sudo apt-get install nfs-common`.

## Criação de pastas e edição de arquivos

> Vamos criar a pasta para o acesso `sudo mkdir /media/intranet`

> Abrir o arquivo `sudo nano /etc/fstab`

![fstab vazio](https://user-images.githubusercontent.com/28130158/205412685-e3f46eff-6c98-4693-90cf-c330f5158577.png)

E digite no arquivo `ip-servidor:/intranet /media/intranet nfs rw 0 0` como mostrado abaixo: 

Para salvar `CRTL + X`, `S`, `ENTER`

_Lembre-se de verificar o IP do servidor que nesse caso é outro computador, para saber qual é digite `ip a` no terminal da máquina!_

![fstab-comando](https://user-images.githubusercontent.com/28130158/205412995-f6b1da78-7c1c-466c-8c80-b922d9113a04.png)

## Montando diretório

> Agora só montar o diretório `sudo mount ip-servidor:/intranet /media/intranet`

![commands](https://user-images.githubusercontent.com/28130158/205413284-7fb89cd7-6727-4e73-b77f-0ce456dacc1b.png)

> Cliente configurado, agora vamos para os testes!

![sucess](https://i.imgur.com/4q4AaBu.jpg)









