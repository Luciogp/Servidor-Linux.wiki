FTP (File Transfer Protocol) é um protocolo utilizado para transferir arquivos entre computadores em uma rede. Ele permite que você envie e receba arquivos de um computador para outro, seja em uma rede local ou através da Internet. O FTP é amplamente utilizado para o gerenciamento e compartilhamento de arquivos em servidores.
Para baixar e instalar basta digitar esse código `apt install proftpd` que baixará o pacote proftpd

![instalação ftp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ff758180-0d3f-4520-ba06-b81427b630bf)

Para a configuração vamos abrir esse arquivo /etc/proftpd/proftpd.conf nele vamos trocar o nome do servidor de Debian para lucioftp

![servidor ftp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/6c3fd0c6-c0df-4c3d-bdea-3f743e4bdab8)

Em ShowSymLinks vamos deixar off, essa configuração determina se os links do sistema aparecem ou não para o usuário, nesse caso queremos que não apareça amos descomentar as configurações DefaultRoot~ e RequireValidShell off, sendo que o DefaultRoot define o diretório inicial padrão para o usuário FTP após o login, no nosso caso o ~ representa o diretório home do usuário, onde após o login, o usuário será direcionado para o seu diretório home no servidor que no nosso caso será o /home/usuarioftp1 já o RequireValidShell off define se permite que usuários com um shell inválido façam login no servidor FTP, como o valor que colocamos é off isso permite que qualquer usuário faça login, mesmo que o shell listado em /etc/passwd seja inválido.

![servidor ftp 2](https://github.com/Luciogp/Servidor-Linux/assets/38143874/9647ba83-e355-4a89-b2ec-ec8eff17e0ce)

Após configuramos essa parte vamos criar um usuário, para poder usar o ftp com ele, para criar um usuário é só digitar o comando adduser nome_do_usuário e logo após digitar e senha (não esqueça a senha!)

![criando usuário ftp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/68063cb7-aa2a-4ed4-99a3-741d74e1dbc6)

Após isso aparecerá um breve formulário para preencher, ele é opcional, eu não preenchi e pulei apenas apertando Enter
Agora vamos modificar o seguinte arquivo /etc/passwd (Muito cuidado ao mexer nessa configuração pois você pode perder o acesso ao servidor permanentimente, modifique somente o usuário que criou) vamos modificar a pasta do usuário que acabamos de criar para ficar assim /home/usuarioftp1/ftp e a pasta do shell para /usr/sbin/nologin por isso colocamos o RequireValidShell em off

![mudando linha usuarioftp1](https://github.com/Luciogp/Servidor-Linux/assets/38143874/641618f1-cd4b-4dc8-8b0d-3b2076223955)

Criando  a pasta ftp já que definimos anteriormente a pasta do usuário como /home/usuarioftp1/ftp, para isso vamos na pasta /home e no usuário que é o usuarioftp1 em /home/usuarioftp1 e estando nela digitamos mkdir ftp para criar a pasta ftp

![criando pasta ftp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/fa8e5b55-e3a4-423d-8ad1-b680906a6332)

Agora vamos criar a pasta ftp já que definimos anteriormente a pasta do usuário como /home/usuarioftp1/ftp, para isso vamos na pasta /home e no usurario que é o usuarioftp1 em /home/usuarioftp1 e estando nela digitamos mkdir ftp para criar a pasta ftp

![mundando permissão](https://github.com/Luciogp/Servidor-Linux/assets/38143874/07dd6004-2f48-4dd0-9769-9d05818e7c23)

Agora é só conectar, no meu caso irei usar o gerenciador de arquivos do Linux que tem essa possibilidade de conectar FTP

Digitei essa url ftp://ip_do_seu_servidor na página outros dispositivos

![login ftp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/f9b7762c-e2e6-4a7a-88a6-d4d2ff50c143)
![pasta ftp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/2dc099f4-35fa-4bb6-b714-749c3ab839d6)


