Samba é uma implementação de código aberto do protocolo SMB/CIFS (Server Message Block/Common Internet File System), que permite compartilhar arquivos, impressoras e outros recursos entre sistemas operacionais diferentes em uma rede. Ele é particularmente usado para compartilhar recursos entre sistemas Windows e sistemas baseados em Linux/Unix.

Se você deseja baixar e instalar o Samba em seu sistema, você pode fazê-lo digitando o seguinte comando: "`apt install samba samba-common`". O pacote "samba" inclui os arquivos binários e pacotes necessários para executar o serviço do Samba. Por outro lado, o pacote "samba-common" contém arquivos de configuração compartilhados entre os diferentes componentes do Samba. Isso inclui os arquivos de configuração do daemon, responsável por executar o serviço, e os arquivos de configuração do cliente, que são usados para configurar a interação entre o Samba e outros sistemas na rede. Ao instalar esses pacotes, você terá os componentes essenciais do Samba disponíveis em seu sistema para configurar e utilizar o compartilhamento de arquivos e outros recursos.

![instalando samba](https://github.com/Luciogp/Servidor-Linux/assets/38143874/8f881d9f-c195-45bd-817a-97dd13cc08af)

Antes de configurarmos vamos fazer o backup do arquivo de configuração smb.conf que está na pasta /etc/samba, com o comando cp

![configuração smb bkp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/73872f84-e86b-49fa-b801-f8c76b6204ed)


Após isso vamos abrir o arquivo smb.conf para configura-lo. vamos selecionar e apagar toda essa configuração que veio nele.

Para selecionar você segura o Shift + seta para baixo e para apagar precione ctrl + k
![configuração smb](https://github.com/Luciogp/Servidor-Linux/assets/38143874/804dfdde-c2e9-4a4e-840c-aaba85e83c9e)

![configuração smb 2](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ae074ab7-0eef-46d4-8004-3f512c477d40)

[global]
netbios name = usuarioftp1
workgroup = usuarioftp1
server string = Servidor dos Alunos
security = user

[public]
path = /home/samba
guest ok = yes
browseable = yes
writeable = yes
printable = no
create mask = 0777
force create mode = 0777

[printers]
comment = Compartilhando as Impressoras
print ok = yes
guest ok = yes
path = /var/spool/samba

[elvis]
Comment = Diretórios dos alunos
path = /etc/samba/elvis
valid users = usuarioftp1
create mask = 0777
force create mode = 0777
read only = no

Onde essas configurações significam:

[global] - significa que as configurações dentro dela afetam todo o servidor Samba

[homes] - significa que as configurações dentro dela afetam a pasta home para cada usuário

[printers] - significa que as configurações dentro dela controlam as impressoras na rede

[nome_qualquer] – significa que as configurações e informações são personalizadas

Configurações dentro das chaves:

- netbios name: define o nome do servidor.

- workgroup: define o nome do grupo de trabalho/domínio.

- server string: define a string de descrição do servidor.

- security: define o modo de segurança que no nosso caso é de usuário.

- path: define o caminho para o diretório compartilhado.

- guest ok: permite que usuários não-autenticados acessem o compartilhamento.

- browseable: permite que o compartilhamento seja listado pelos clientes.

- writeable: permite que os usuários possam escrever arquivos no compartilhamento.

- printable: permite a impressão de arquivos do compartilhamento.

- create mask: define as permissões dos arquivos criados pelos usuários no compartilhamento.

Para reiniciar o serviço digite o comando `/etc/init.d/smbd restart` e para ver o status do serviço `/etc/init.d/smbd status`

![configuração smb 3](https://github.com/Luciogp/Servidor-Linux/assets/38143874/5cb89e6e-ae20-4793-8c2c-aaa4938ec7f8)

Agora vamos criar as pastas que listamos nas configurações e das as permissões para que ela possa ser acessada.

![configuração smb 4](https://github.com/Luciogp/Servidor-Linux/assets/38143874/5e508b02-cae1-41c0-937f-e67fcaed33f5)

Nesse primeira parte criei a pasta lucio usando o comando mkdir nome_da_pasta, listei as permissões da pasta com ls -l alterei o usuário da pasta para o usuarioftp1 com o comando chown usuário:grupo_do_usuário pasta e depois alterei as permissões com o comando chmod 777 pasta permitindo que a pasta seja totalmente aberta, cuidado ao fazer isso, pois pode deixar falhas de segurança.

![configuração smb 5](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ea6adcef-aef7-464e-8d78-39ca83d67e95)

Agora para finalizar a configuração vamos adicionar o usuarioftp1 aos usuários samba com o comando smbpasswd -a usuário.

![configuração smb 6 add user](https://github.com/Luciogp/Servidor-Linux/assets/38143874/d5dd5998-a3e5-4c95-9ed8-9f97c9707fe0)

Agora já podemos enviar arquivos para nosso servidor, basta colocar login e senha na pasta de usuário

![configuração smb 7 login](https://github.com/Luciogp/Servidor-Linux/assets/38143874/cdbd1d9e-8e0e-42b6-b20a-72e8d14decd7)
![configuração smb 7 pastas](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ed0087eb-90f2-4a1e-a065-81d65b3406a7)
