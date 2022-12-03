## Descrições iniciais

> Você irá verificar se na região selecionada está aparecendo o diretório `intranet`, se aparecer então tudo foi configurado corretamente,<br /> caso não tenha dado certo revise suas configurações e olhe novamente os passos anteriores.

![files](https://user-images.githubusercontent.com/28130158/205414349-609967b0-0582-4434-87c9-05af7b0e8b9c.png)

> Os testes foram feitos com arquivos de `1|10|50|100M` e `1|5|10G` .

> Você pode copiar do servidor para alguma pasta local sua à vontade, mas caso queira acompanhar detalhes como velocidade, acompanhe os próximos passos.

## Demonstações de Transferência

> Para saber mais detalhes da transferência de arquivos digite no terminal 
`sudo time rsync -avh --info=progress2 --stats pastaorigem pastadestino`

_Você verá em tempo real a cópia do seu arquivo!_

> Arquivo **1M**

![arquivo1M](https://user-images.githubusercontent.com/28130158/205414909-4146835b-c85a-4922-92e7-423d46047cb0.png)

> Arquivo **10M**

![arquivo10M](https://user-images.githubusercontent.com/28130158/205414951-a926a642-783e-4edd-ad37-40830f4cd519.png)

> Arquivo **50M**

![arquivo50M](https://user-images.githubusercontent.com/28130158/205414975-fd3c798d-ee8b-476f-a916-a79467db484a.png)

> Arquivo **100M**

![arquivo100M](https://user-images.githubusercontent.com/28130158/205414987-c19ccf1c-267f-4fdb-a2fd-6bd3b9ab9e83.png)

> Arquivo **1G**

![arquivo1G](https://user-images.githubusercontent.com/28130158/205415002-0f815721-87d4-4a1c-99ce-6464fceb71d6.png)

> Arquivo **5G**

![arquivo5G](https://user-images.githubusercontent.com/28130158/205415023-891796a9-59a5-4c9f-acf0-92dedb32657a.png)

> Arquivo **10G**

![arquivo10G](https://user-images.githubusercontent.com/28130158/205415040-c4c9e267-b02c-40b0-9421-931efe45c02c.png)






