O Apache HTTP Server, comumente chamado de servidor web Apache, é um dos servidores web mais populares e amplamente utilizados do mundo. Ele oferece uma plataforma robusta e confiável para hospedar sites e aplicativos da web. para instalar o Apache usaremos esse comando `apt install apache2 apache2-doc` Lembrando o comando tem que ser efetuado por usuário root ele irar instalar o apache e a documentação!<br>

![VirtualBox_Linux server_30_04_2023_03_15_46](https://github.com/Luciogp/Servidor-Linux/assets/38143874/0efe2768-bafa-4f32-ac0a-fa1422f4f617)

Após a instalação podemos verificar se tudo está ok abrindo o IP do servidor no navegador!<br>

![apache pagina inicial](https://github.com/Luciogp/Servidor-Linux/assets/38143874/8a6c9557-54e8-4d62-bd31-f1be57690f08)

Antes de configurar vamos na pasta onde está as configurações do apache digitando `cd /etc/apache2` logo após `ls` para lista os arquivos.

![VirtualBox_Linux server_30_04_2023_03_24_01](https://github.com/Luciogp/Servidor-Linux/assets/38143874/86651111-b97f-49eb-87d7-adf859da8e3d)

Esses arquivos são os que usaremos para configurar o Apache.

apache2.conf: Este é o arquivo de configuração principal do Apache. Ele define as configurações globais do servidor, como o diretório raiz do servidor, os módulos carregados e as opções de log.

ports.conf: Este arquivo define as portas nas quais o servidor web Apache escuta as conexões.

sites-available e sites-enabled: Essas pastas contêm arquivos de configuração que definem os sites virtuais que o Apache pode servir. O diretório sites-available contém os arquivos de configuração para todos os sites virtuais disponíveis, enquanto o diretório sites-enabled contém links simbólicos para os arquivos de configuração que estão ativos.

mods-available e mods-enabled: Essas pastas contêm arquivos de configuração que definem os módulos do Apache que estão disponíveis e habilitados. O diretório mods-available contém os arquivos de configuração para todos os módulos disponíveis, enquanto o diretório mods-enabled contém links simbólicos para os arquivos de configuração dos módulos habilitados.

envvars: Este arquivo define as variáveis de ambiente usadas pelo Apache, como o usuário e o grupo sob os quais o servidor é executado.

conf-available e conf-enabled: Essas pastas contêm arquivos de configuração que são usados para definir opções globais do servidor ou módulos que não têm um arquivo de configuração dedicado. O diretório conf-available contém os arquivos de configuração para todas as opções globais ou módulos disponíveis, enquanto o diretório conf-enabled contém links simbólicos para os arquivos de configuração que estão ativos.

magic: é um arquivo de especificações de formato de arquivo usado pelo Apache e outros utilitários para determinar o tipo de conteúdo de um arquivo com base em seu conteúdo.

Iniciaremos configurando o arquivo charset.conf para isso entre na pasta usando o comando `cd /etc/apache2/conf-enabled` e depois `nano charset.conf`

Dentro desse arquivo é só apagar a `#` do AddDefultCharset UTF-8. Essa configuração faz com que o servidor reconheça caracteres especiais como letras com acento por padrão.

![VirtualBox_Linux server_30_04_2023_03_39_13](https://github.com/Luciogp/Servidor-Linux/assets/38143874/a6e74ec7-2dc2-4e3e-a828-9f786ad26392)

Feixando e salvando o arquivo charset.conf vamos edita agora o apache2.conf, vamos abrir ele com o comando `nano apache2.conf`

![VirtualBox_Linux server_30_04_2023_04_00_00](https://github.com/Luciogp/Servidor-Linux/assets/38143874/85cbbf12-22ae-4632-ada2-894258c3daf3)
<br>Em Timeout, que é o tempo que uma conexão do cliente permaneçe aberta, onde deixar o tempo muito alto pode consumir recursos do servidor e afetar o desempenho, nessa configuração irei colocar em 60 (esse numero é o tempo em segundos). MaxKeepAliveRequests que é quantidade de solicitações que podem ser enviadas por uma única conexão mantida ativa, que ajuda a equilibrar o desempenho e o uso de recursos do servidor, deixei no meu o valor de 50 descendo mais um pouco no arquivo temos o <Directory /usr/share> onde nele tem o Require all granted iremos modificar para Require all denied ele define as configurações para o diretório /usr/share no sistema de arquivos e nesse caso estamos negando o acesso de todas as requisições. salve e feixe o arquivo<br>
![VirtualBox_Linux server_30_04_2023_04_01_31](https://github.com/Luciogp/Servidor-Linux/assets/38143874/3e964e49-ceec-45df-900b-ff1f8b6cf236)

Agora vamos reiniciar o serviço para atualizar as configurações `/etc/init.d/apache2 restart` logo depois verificamos o status `/etc/init.d/apache2 status`<br>

![apache 2 status](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ecb9e9d3-29d3-4690-b429-1ae0eaf20276)

Agora vamos para a pasta sites-available que é onde fica os sites disponíveis, vemos na imagem que dentro dessa pasta tem dois arquivos, o 000-defult.conf e o default-ssl.conf, iremos fazer uma cópia do 000-defult.conf com o nome de 010-lucio.conf com o código cp 000-defult.conf 010-lucio.conf.<br>

![copia do arquivo defult](https://github.com/Luciogp/Servidor-Linux/assets/38143874/4895b64d-ebcc-443c-ac25-25004d2db184)

Vamos habilitar nossa configuração de site 010-lucio.conf com o comando a2ensite 010-lucio.conf, e já reiniciamos e conferimos se está tudo ok.

![status apache apos modificação](https://github.com/Luciogp/Servidor-Linux/assets/38143874/f688f3a5-c10f-49d5-ae89-d7ff55dcb4f1)

Vamos habilitar nossa configuração de site 010-elvis.conf com o comando a2ensite 010-elvis.conf, e já reiniciamos e conferimos se está tudo ok. reiniciando serviço <br>

![reiniciando e conferindo apache2](https://github.com/Luciogp/Servidor-Linux/assets/38143874/101d55b3-93ad-4944-bdfd-5f868497b317)

<br>Com isso só temos nosso site ativo agora vamos mudar as configurações 010-lucio.conf <br> 

![modificando site padrão](https://github.com/Luciogp/Servidor-Linux/assets/38143874/4c35359b-6c7a-4d1a-ae19-1ecbec30967b)

<br>Apagando `#` ServerName [www.exemple.com](http://www.exemple.com/) e modificar a url para a ulr que iremos usar futuramente com DNS que será [www.lucio.com](http://www.lucio.com/) e em ServerAdmin webmaster@localhost vou trocar pelo meu email [lucio.pinto@acad.ifma.edu.br](mailto:lucio.pinto@acad.ifma.edu.br)<br>
![VirtualBox_Linux server_30_04_2023_16_58_00](https://github.com/Luciogp/Servidor-Linux/assets/38143874/bca860b0-fc92-4688-b66c-9e198326d98d)

<br>Agora reiniciando o serviço e verificando status<br>

![verificando status do apache](https://github.com/Luciogp/Servidor-Linux/assets/38143874/a5750a81-2acb-4e4a-a9c3-b24d5acf964c)

Agora vamos excluir o site padrão e colocar um baixado  https://html5up.net/ onde existe site prontos para baixar para excluir iremos na pasta`cd /var/www/html` e depois `rm index.html` para excluir<br>

![excluindo site padrão](https://github.com/Luciogp/Servidor-Linux/assets/38143874/c37450e0-dca1-4bae-9441-116782052ce0)

Para baixarmos basta copiar o link de download do site e colar ele nesse comando (você precisa está dentro da pasta /var/www/html para baixar dentro da pasta correta) wget --no-check-certificate link_de_download no meu caso ficou wget --no-check-certificate https://html5up.net/halcyonic/download. <br>

![baixando novo site](https://github.com/Luciogp/Servidor-Linux/assets/38143874/1dab2e11-4e03-4e42-85d0-672cdd7742ce)
<br> Descompactando o site com o comando `unzip download` <br>

![descompactando site](https://github.com/Luciogp/Servidor-Linux/assets/38143874/0a57a553-9ec5-46d3-b241-b59c40306df0)
<br>agora colocamos o endereço do nosso servidor no navegador para verificarmos nosso site! <br>

![teste site](https://github.com/Luciogp/Servidor-Linux/assets/38143874/4c29b748-732f-4f0c-8440-9632f006b33f)



 
