DNS (Domain Name System) é um sistema fundamental para a Internet que converte nomes de domínio legíveis por humanos em endereços IP numéricos, permitindo que os computadores se comuniquem e acessem recursos de rede. Em outras palavras, o DNS é responsável por traduzir o nome de um site, como "example.com", em seu endereço IP correspondente, como "192.0.2.1".
Para baixar e instalar basta digitar esse código `apt install bind9 bind9-utils bind9-doc`

![instalação do bind9](https://github.com/Luciogp/Servidor-Linux/assets/38143874/9f35160e-1b0d-41e5-95d6-c24de285b255)
![intalação do bind 9](https://github.com/Luciogp/Servidor-Linux/assets/38143874/baf954af-cf4f-49da-b2b2-c7d62ffbfb67)


bind9 que contém os arquivos necessários para instalar e executar o servidor DNS BIND9. Isso inclui os arquivos de configuração, pacotes e executáveis necessários para executar o servidor.

bind9-utils que contém utilitários e ferramentas adicionais relacionados ao BIND9, como o utilitário "dig" para consultas DNS, o utilitário "nslookup" para resolução de nomes de domínio, entre outros.

bind9-doc que contém documentação e manuais relacionados ao BIND9, incluindo o manual do usuário, manual do administrador e documentação técnica.

Arquivos de configuração

Os arquivos db.0, db.255, db.empty, db.local e db.root são arquivos de zona usados como modelos para criar novas zonas de DNS. Eles contêm informações básicas sobre endereços IP e nomes de domínio.

O arquivo named.conf.default-zones é uma configuração que define as zonas de DNS padrão a serem criadas automaticamente pelo BIND9, o servidor DNS.

O arquivo named.conf.options é uma configuração geral que contém opções de configuração para o servidor BIND9. Ele abrange configurações de cache, limites de consultas, segurança e outras configurações gerais.

O arquivo named.conf.local é uma configuração que contém informações específicas sobre as zonas de DNS que o servidor BIND9 hospedará. Isso inclui nomes de domínio, endereços IP e servidores de nomes autoritativos.

O arquivo named.conf é o arquivo de configuração principal do servidor BIND9. Ele inclui outros arquivos de configuração e define as configurações globais do servidor.

O arquivo named.rfc1912.zones é uma configuração que define as zonas de DNS sugeridas pela RFC 1912 para uso em redes locais.

O arquivo named.conf.local.dpkg-dist é um arquivo de configuração de backup que é criado durante a instalação do BIND9.

O arquivo bind.keys contém chaves de assinatura de zona usadas para validar respostas DNSSEC (DNS Security Extensions) recebidas pelo servidor. Essas chaves ajudam a garantir a autenticidade e integridade das respostas DNS.

Configurando.

Vamos começar copiando o arquivo db.local com o nome de db.lucio.com com o comando cp nome_do_arquivo nome_do_novo_arquivo

![copiando arquivo db](https://github.com/Luciogp/Servidor-Linux/assets/38143874/60075c6c-a7fd-4003-bc3f-928290286379)

O TTL (Time-to-Live) é um valor definido nos registros DNS que determina quanto tempo as informações podem ser armazenadas em cache por outros servidores DNS antes de precisarem ser atualizadas. Essa configuração ajuda a evitar que os dados fiquem desatualizados em cache por um longo período.

No registro SOA (Start of Authority), que está abaixo da linha do TTL, são fornecidas informações de autoridade para a zona. Isso inclui o nome do servidor primário, que atualmente está definido como localhost, e o endereço de e-mail do administrador, que é root.localhost.

Para realizar as modificações necessárias, vamos alterar o valor do servidor primário para servidor.lucio.com e o endereço de e-mail do administrador para root.lucio.com. No entanto, as configurações relacionadas aos valores de serial, refresh, retry, expire e negative cache TTL não serão modificadas neste momento.
Alternando configuração do arquivo db.lucio.com

![alterando configuração](https://github.com/Luciogp/Servidor-Linux/assets/38143874/dc0aee78-85c8-4279-a0cd-b13d358cd9fd)

"@ IN NS lucio.com.", define o nome do servidor DNS como "lucio.com" para o domínio raiz, representado pelo "@".

"IN A 192.168.2.101", define o endereço IPv4 do servidor DNS como "192.168.2.101".

"servidor IN A 192.168.2.101, define um registro A para um host com o nome "servidor" e o endereço IPv4 correspondente "192.168.2.101".

"www IN A 192.168.2.101", define um registro A para um host com o nome "www" e o endereço IPv4 correspondente "192.168.2.101".

Reiniciando

![blind9 status](https://github.com/Luciogp/Servidor-Linux/assets/38143874/3379a72e-f7f6-4e48-b92b-b206c4927276)


gora vamos criar a zona DNS, basta irmos no arquivo `named.conf.local` e iremos adicionar a seguinte configuração.

![modificando arquivo named conf local](https://github.com/Luciogp/Servidor-Linux/assets/38143874/896d8a50-d0a8-450c-8bc3-4fccbe7a1715)

Dentro da seção "zone" do arquivo de configuração, você precisa adicionar o seu domínio, que deve ser o mesmo do arquivo que configuramos anteriormente. Utilize as chaves para definir o tipo como "master" e, em seguida, especifique o caminho correto do arquivo que configuramos anteriormente. É crucial garantir que todas as informações estejam escritas corretamente, pois qualquer detalhe incorreto pode resultar em erros.

salve reinicie o servidor e verifique status  

Agora vamos criar a zona reversa do nosso domínio, para isso vamos copiar o arquivo db.127 com o nome db.seu_ip_ao_contrario.in-addr.arpa que no meu caso ficou db.2.168.192.in-addr.arpa

![zona de domínio reverso](https://github.com/Luciogp/Servidor-Linux/assets/38143874/9e38164d-cac1-42ac-8345-e335d21a4256)

Agora vamos modificar nosso arquivo, faremos o mesmo processo do nosso arquivo db.lucio.com porém agora vamos aplicar de forma inversa, que ficará dessa maneira

![bind reverso](https://github.com/Luciogp/Servidor-Linux/assets/38143874/61b4fb96-963c-4f67-9403-12f1a74cc48e)

Agora voltamos ao arquivo named.conf.local e iremos adicionar a seguinte configuração para a zona reversa.

![zona de domínio reverso 3](https://github.com/Luciogp/Servidor-Linux/assets/38143874/80f4d227-15c5-4bdb-b14b-9d8003207cb0)

 Salve, reinicie e verifique o status

Agora vamos no arquivo named.conf.opition para adicionarmos um servidor de DNS no qual nosso servidor pode perguntar quando ele não souber as respostas.

Para isso é só descomentar a região forwarders e adicionar o IP do servidor de DNS que você quiser.

![ip do dns](https://github.com/Luciogp/Servidor-Linux/assets/38143874/337c8b6f-edb1-4a54-b8a4-ba85b22781ea)

Agora vamos mudar o dns do nosso computador indo em `/etc/resolv.conf` e colocando o IP do nosso servidor.

![editando resolv](https://github.com/Luciogp/Servidor-Linux/assets/38143874/2bf73290-cdcc-4992-b486-59f91c8b92e9)

efetuando teste! esse deu trabalho pois os antivírus não deixa abrir!

![Sem título](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ac10a75b-b815-4028-822c-1b20f244b276)

