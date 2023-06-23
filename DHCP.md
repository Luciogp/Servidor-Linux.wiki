DHCP (Dynamic Host Configuration Protocol) é um protocolo de rede que simplifica e automatiza a atribuição de configurações de rede para dispositivos em uma rede IP. Ele permite que os dispositivos obtenham automaticamente informações de configuração, como endereço IP, máscara de sub-rede, gateway padrão, servidores DNS e outros parâmetros necessários para se conectar e se comunicar em uma rede.
Para baixar e instalar o serviço basta digitar esse código `apt install isc-dhcp-server` que baixará os pacotes

![instalar servidor dhcp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/47588296-9b0c-4ba5-8c26-a7bb82da2488)

Para configurar o arquivo `/etc/default/isc-dhcp-server,` que define as opções de configuração do serviço DHCP, siga estes passos:

    Abra o arquivo de configuração usando o comando: `sudo nano /etc/default/isc-dhcp-server.`

    Procure a linha que contém DHCPDv4_CONF e remova o caractere "#" do início da linha para descomentá-la. Isso indica que você está usando um arquivo de configuração específico para o DHCP.

    Certifique-se de que o caminho para o arquivo de configuração do DHCP esteja correto. Por padrão, o caminho é definido como /etc/dhcp/dhcpd.conf, mas você pode alterá-lo, se necessário.

    Em seguida, localize a linha INTERFACESv4="" e adicione o nome da interface de rede que você deseja usar para o serviço DHCP. No seu caso, se a interface de rede em uso for "enp0s3", a linha ficaria assim: INTERFACESv4="enp0s3".

    Salve as alterações no arquivo pressionando Ctrl + O, em seguida, pressione Enter. Em seguida, saia do editor pressionando Ctrl + X.

![configurando dhcp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/5a56b4ab-b0e1-49a9-b362-9a1137ee8c6c)

Agora vamos seguir para o diretório do serviço DHCP usando o comando `cd /etc/dhcp/` e abrir o arquivo dhcpd.conf. Esse arquivo é responsável pela configuração do servidor DHCP e define as configurações de rede que serão oferecidas aos clientes.

Ao abrir o arquivo, vamos realizar as seguintes configurações:

1. No campo "domain-name", vamos inserir o nome de domínio que foi criado anteriormente, como "lucio.com".

2. No campo "domain-name-servers", vamos definir os endereços IP dos servidores DNS que serão fornecidos aos clientes. Podemos adicionar o endereço IP do nosso servidor de DNS, como "192.168.2.101", e também podemos adicionar outro servidor DNS, como o servidor da CloudFlare com o endereço IP "1.1.1.1".

3. O campo "default lease time" define o tempo em que o cliente pode usar o endereço IP atribuído antes de precisar renovar com o servidor DHCP. Vamos deixar o valor como 86400, que corresponde a 24 horas em segundos.

4. O campo "max lease time" define o tempo máximo que um endereço IP pode ser mantido pelo cliente antes de precisar ser renovado. Vamos definir o valor como 172800, que corresponde a 48 horas em segundos.

5. Por fim, vamos adicionar a opção "ignore client-updates", que impede que o servidor atualize automaticamente o DNS do cliente quando ele solicitar um novo endereço IP.

![dhcp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/b2bb6df4-2a55-44f1-a53f-ab24d8f24b57)


Certifique-se de salvar as alterações feitas no arquivo dhcpd.conf e reiniciar o serviço DHCP para que as configurações entrem em vigor.

Testando Servidor DHCP

![teste do dhcp](https://github.com/Luciogp/Servidor-Linux/assets/38143874/20a79127-cadf-468e-9665-452c779741c6)
![teste do dhcp 2](https://github.com/Luciogp/Servidor-Linux/assets/38143874/8d51b345-d959-4446-8b5b-d6b9408d5bd4)
