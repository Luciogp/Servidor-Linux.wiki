No Linux usaremos o Nano um editor de texto para configurar o parâmetros do serviço SSH. para configurar o SSH usaremos esse código`nano /etc/ssh/sshd_config`<br>

![SSH](https://github.com/Luciogp/Servidor-Linux/assets/38143874/66a3b179-57a1-461d-b9ff-364ee75620ec)

<br> O comando irá abrir o editor de texto com os parâmetros de configuração do servidor SSH<br>

![VirtualBox_Linux server_30_04_2023_02_59_46](https://github.com/Luciogp/Servidor-Linux/assets/38143874/15e833df-f932-4707-9d4c-4d6ba702f817)

<br> Após entrar no arquivo irá ter uma linha escrita'`#Port 22` você irá apenas apagar a `#` e colocar a porta em que deseje utilizar o serviço, no meu caso usarei a porta `222` e ficará como demonstrado na imagem acima.<br>

Aperte `Ctrl+O` e depois Enter para salvar o arquivo e depois de salvo `Ctrl+X` para sair do arquivo. Nota sempre que formos editar arquivos de texto com o Nano lembre-se de salvar e sair<br>
Após modificar as configurações precisamos reiniciar o serviço. usando o comando `/etc/init.d/ssh restart`<br>

![VirtualBox_Linux server_30_04_2023_03_02_47](https://github.com/Luciogp/Servidor-Linux/assets/38143874/142a07cb-e09a-4b08-84f8-99742519116c)

Reiniciando o serviço<br>

![VirtualBox_Linux server_30_04_2023_03_03_00](https://github.com/Luciogp/Servidor-Linux/assets/38143874/81d28d6a-8846-41a4-a6b9-5ca206a6c525)

<br>Agora após reiniciar o serviço precisamos conferir se o mesmo está rodando corretamente! para isso usaremos o comando `/etc/init.d/ssh status`<br>

![VirtualBox_Linux server_30_04_2023_03_04_02](https://github.com/Luciogp/Servidor-Linux/assets/38143874/53c715e4-78e9-40db-8a81-1e57174541cc)
<br> Agora vamos testar o serviço SSH para isso precisamos saber o IP do servidor e descobrimos isso usando o comando `ifconfig`

![SSH1](https://github.com/Luciogp/Servidor-Linux/assets/38143874/3037318a-d943-461f-83da-6311610d8105)

agora vamos em outra maquina e testamos o servidor. Nota ser for Windows podemos usar o PowerShell e Linux o terminal. Para acessar o serviço SSH usaremos esse comando `ssh nome_do_servidor@ip_do_servidor -p porta` aqui ficou assim`ssh lucio@192.168.2.101 -p 222`

![acesso ssh](https://github.com/Luciogp/Servidor-Linux/assets/38143874/c50e205c-67dc-4e70-a762-a15e42d61564)


