# Baixando atualizações
Aqui estarei alterando as configurações da placa de rede do VirtutalBox para pegar a mesma faixa de IP da rede.
![placa](https://github.com/Luciogp/Servidor-Linux/assets/38143874/b461da60-5f88-4e4f-b86e-30f2719efe97)
<br>Aqui Vamos precisar de permissão de administrador para pode fazer atualizações de sistema para isso digitamos `sudo su` é solicitada a senha de administrador e perceba que o nome de usuário agora começa com root <br>
![root](https://github.com/Luciogp/Servidor-Linux/assets/38143874/dc5f62a0-7613-4a81-b27e-6ccdf8c1612b)
<br>Agora vamos atualizar os pacotes para isso usando o comando `apt update && apt upgrade` com usuário root<br>
![VirtualBox_Linux server_30_04_2023_02_45_48](https://github.com/Luciogp/Servidor-Linux/assets/38143874/ae9bf000-d3c4-408f-9fa6-70007c46ca72)
<br>Note que ao apertar enter o mesmo começa a baixar informações sobre pacotes e depois pede permissão para instala-los<br>
![root1](https://github.com/Luciogp/Servidor-Linux/assets/38143874/fea92727-92a8-45ed-b034-42c3582d1c61)
<br> após confirmar ele inicia o download e após instala. Esse é o padrão do Linux sempre que eu instalar um serviço novo não demonstrarei o sistema baixando e instalando só mencionarei o comando!<br>
![root2](https://github.com/Luciogp/Servidor-Linux/assets/38143874/956b96a7-6247-488f-9ff6-3a6a754a1ffb)
# Instalação dos Aplicativos
<br>Agora vamos instalar os programas que usaremos durante a configuração do servidor. Esses aplicativos são frequentemente instalados em sistemas Linux para auxiliar no gerenciamento de rede, segurança, edição de texto e outras tarefas relacionadas ao sistema operacional.

Nano: É um editor de texto simples e fácil de usar no terminal. O Nano permite visualizar, criar e editar arquivos de texto de forma rápida e conveniente.

Inetutils-ping: Fornece o utilitário ping, que é usado para verificar a conectividade de rede entre um dispositivo local e um destino remoto. O ping envia pacotes de teste para o destino e aguarda as respostas para determinar a latência e a disponibilidade da rede.

Net-tools: Inclui um conjunto de utilitários de rede essenciais, como ifconfig (para configurar interfaces de rede), netstat (para visualizar estatísticas e conexões de rede), arp (para visualizar e manipular tabelas ARP) e outros comandos úteis para diagnóstico e gerenciamento de rede.

Ip-tables: É um utilitário para configurar o firewall do Linux. O iptables permite definir regras de filtragem de pacotes, redirecionamento de portas, tradução de endereços de rede (NAT) e outras configurações relacionadas à segurança da rede.

Iptraf-ng: É uma ferramenta de monitoramento de rede interativa que exibe informações detalhadas sobre o tráfego de rede em tempo real. O iptraf-ng oferece estatísticas sobre largura de banda, pacotes transmitidos, interfaces de rede, protocolos utilizados e muito mais.

Man-db: É um sistema de visualização e pesquisa de manuais (man pages) para comandos, bibliotecas e arquivos de configuração no Linux. Ele permite acessar documentação detalhada sobre o uso e a sintaxe dos comandos do sistema.

Openssh-server: É o servidor OpenSSH, que permite a comunicação segura por meio do protocolo SSH (Secure Shell). Ele fornece acesso remoto seguro ao servidor, permitindo a execução de comandos, transferência de arquivos e tunelamento de portas de forma criptografada.

Zip: É uma ferramenta de compactação de arquivos que permite criar, modificar e extrair arquivos ZIP. O zip é amplamente utilizado para compactar e descompactar arquivos e diretórios, facilitando o armazenamento e o compartilhamento de dados.

Instalamos os mesmo usando o comando `apt install nano inetutils-ping net-tools ip-tables iptraf-ng man-db openssh-server zip`
![VirtualBox_Linux server_30_04_2023_02_56_40](https://github.com/Luciogp/Servidor-Linux/assets/38143874/9f096d74-f373-4859-bc4f-54a247ff64cd)
![VirtualBox_Linux server_30_04_2023_02_58_18](https://github.com/Luciogp/Servidor-Linux/assets/38143874/3e0f02f4-cb01-4790-b47c-ae51a3a3ffde)


