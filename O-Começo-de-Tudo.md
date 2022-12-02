# Configurações iniciais - Servidor

## Instalação do servidor
> Digite no terminal `sudo apt-get install nfs-kernel-server` .

![first_command](https://user-images.githubusercontent.com/28130158/205201776-84d46c28-4e40-4ec8-a87e-7903c633b1db.jpeg)

_Caso tenha dado um erro parecido com isso:_

![image](https://user-images.githubusercontent.com/28130158/205202276-fcbb6dfc-0bfd-448c-afd5-ddd593a2f28f.png)

> [Possível solução](https://linuxavante.com/corrigir-o-nome-de-usuario-nao-esta-no-arquivo-sudoers-este-incidente-sera-relatado-no-debian)


> Depois de ter instalado corretamente, vamos criar uma pasta para compartilhar: `sudo mkdir /intranet` .

![mkdir](https://user-images.githubusercontent.com/28130158/205202606-8e0919a8-fb87-4413-a0e6-6de7cc66014d.jpeg)

> Abra o arquivo `nano /etc/exports` .

![exports](https://user-images.githubusercontent.com/28130158/205202937-054a1ef1-05e1-443d-ba5b-bca65b7c587d.jpeg)

> Coloque a seguinte linha no arquivo como está abaixo `/intranet*(rw,sync,no_subtree_check,no_root_squash)` :

![rw](https://user-images.githubusercontent.com/28130158/205203548-951809b2-2c9e-46e2-bf87-fc4e113ce7ad.jpeg)

