MySQL é um sistema de gerenciamento de banco de dados relacional (SGBDR) de código aberto. Ele fornece um ambiente para armazenar, organizar e gerenciar dados de forma eficiente. O MySQL utiliza a linguagem SQL (Structured Query Language) para consultar, manipular e recuperar dados de bancos de dados relacionais. Ele é amplamente utilizado em aplicativos da web e suporta recursos avançados, como indexação, replicação, transações ACID (Atomicidade, Consistência, Isolamento e Durabilidade) e segurança de acesso aos dados.

PHP é uma linguagem de script de código aberto usada principalmente para o desenvolvimento de aplicativos da web. Ela é especialmente adequada para o lado do servidor e é incorporada diretamente em páginas HTML. O PHP permite que os desenvolvedores criem páginas dinâmicas, interajam com bancos de dados, gerem conteúdo personalizado e executem uma ampla variedade de tarefas relacionadas à lógica e manipulação de dados. Ele é amplamente usado em conjunto com o MySQL para criar aplicativos da web completos e dinâmicos.

Integração do MySQL e PHP:
A integração do MySQL e PHP permite que os desenvolvedores acessem, manipulem e exibam dados armazenados em um banco de dados MySQL em suas páginas PHP. O PHP fornece várias funções e extensões específicas para trabalhar com o MySQL, permitindo a criação de consultas SQL, inserção, atualização e exclusão de registros, além de recuperar e exibir resultados em páginas da web. Essa combinação é muito popular no desenvolvimento de aplicativos da web devido à sua simplicidade, desempenho e escalabilidade.

Para instalar o php basta digitar esse comando `apt-get install php libapache2-mod-php` aonde php é o pacote de instalação da linguagem php já o pacote libapache2-mod-php é um módulo do Apache que permite ao servidor Apache interpretar e executar scripts PHP.

Para instalar o MySQL basta digitar esse comando `apt install MySQL-server` que será baixado e instalado em seu servidor.

![instalando php](https://github.com/Luciogp/Servidor-Linux/assets/38143874/08dda489-3c81-4e4a-b229-d453c122419e)
![instalando php finalizada](https://github.com/Luciogp/Servidor-Linux/assets/38143874/19db6998-8390-4953-8339-7215a5fac7c8)
![intalação mysql](https://github.com/Luciogp/Servidor-Linux/assets/38143874/9f54e32d-7359-4087-8c6c-7bd0769477f4)

<br>Reiniciando serviço do apache2 `/etc/init.d/apache2 restart`<br>

![reiniciando apos instalação mysql](https://github.com/Luciogp/Servidor-Linux/assets/38143874/99b6eb77-7960-40e9-917c-c9a714fa5ee2)

<br>Agora vamos na pasta /var/www/html com o comando `cd /var/www/html` e vamos criar uma pasta php com o `mkdir php` vamos entrar nela com cd e criar o arquivo index.php com touch index.php e nesse arquivo vamos adicionar o sequinte código com o comando `nano index.php`:<br>

![chiando arquivo php](https://github.com/Luciogp/Servidor-Linux/assets/38143874/65d98bea-f02b-4495-bfaa-19772bd12531)
![editar arquivo php](https://github.com/Luciogp/Servidor-Linux/assets/38143874/272ad4ed-4a5f-471e-bc62-e91e6b5dfc53)

Agora podemos acessar nosso servidor no endereço 192.168.43.227/php e vemos que está tudo funcionando.

![php](https://github.com/Luciogp/Servidor-Linux/assets/38143874/2834ee47-2586-4e6a-a52a-f5bca15073e1)

Você pode também configurar o php no arquivo de configuração com o código nano /etc/php/VERSÃO/apache2/php.ini

![editando configuração php](https://github.com/Luciogp/Servidor-Linux/assets/38143874/d35042d7-1cdc-4244-b3c2-53ae2aef36bf)

Instalando o MySQL com o comando `apt install mysql-server`

![instalação mysql](https://github.com/Luciogp/Servidor-Linux/assets/38143874/935d650e-dfa0-4c59-95b6-f991a5c6e79d)

Após instalar o MySQL, use o comando `mysql_secure_installation` para fazer as configurações iniciais

![verifiquando isntalação segurar mysql](https://github.com/Luciogp/Servidor-Linux/assets/38143874/a327d26c-4226-4203-9879-71f916e539b2)

Para vermos o se o MySQL está funcionando vamos ver o status do serviço com `systemctl status mysql`

![status mysql](https://github.com/Luciogp/Servidor-Linux/assets/38143874/a402c32e-ee06-4a28-ab00-2d79f7e43cf8)

Vamos instalar também o PhpMyAdmin com o comando `apt install phpmyadmin`, após você terminar a instalação é só reiniciar o apache com `/etc/init.d/apache2 restart` e agora basta acessar o menu de configuração que no meu caso é 192.168.2.101/phpmyadmin

![instalação phpmyadmin](https://github.com/Luciogp/Servidor-Linux/assets/38143874/f8aab6f2-1629-4ce7-8652-4c489f081482)

Reiniciando 

![reiniciando mysqladmin](https://github.com/Luciogp/Servidor-Linux/assets/38143874/63badad9-a4e8-4e2b-a4b9-224da3a0cc22)

abrindo o phpmyadmin

![phpmyadmin](https://github.com/Luciogp/Servidor-Linux/assets/38143874/efcbd35c-34ab-4f4a-9efc-233b9d8ea095)
