## VPC
### Route Table
* Associada por default a uma VPC,
* Não tem por padrão saída para internet

### NAT Gateway e NAT Instance 
* são utilizadas a nível de subnet, e serve primariamente para dar acesso a uma ou mais instancias EC2 da sua subnete privada para a internet ou outros serviços AWS, mas evita que a haja conexão da internet com todas as instancias da sua subnet privada.			
* Necessário Internet Gateway anexado à VPC para que hava saída para internet através do NAT Instance ou NAT Gateway.			
* Trobleshoot steps para resolver problema de falta de conectividade entre uma NAT Instance e a Internet (Desabilitar o Source Destination]

			+------------------------+--------------------------------------+--------------------------------------------------------------+
			|                        | NAT GATEWAY                          |     NAT INSTANCES                                            |
			+------------------------------------------------------------------------------------------------------------------------------+
			|Gerenciamento           |Gerenciado pela AWS                   |Gerenciado por você                                           |
			|Disponibilidade         |Altamente disponivel dentro de uma AZ |Não está altamente disponivel(requer script)                  |
			|Largura da Banda        |Maior para 45 Gbps                    |Dempende da largurada da banda de sua EC2 do tipo selecionado |
			|Manutenção              |Mantido pela AWS                      |Gerenciado por você                                           |
			|Performance             |Otimizado pelo NAT                    |AMI configurado para performance NAT                          |
			|IP Publico              |Elastico IP não pode ser desanexado   |Elastico IP que pode ser desanexado                           |
			|Security Groups         |Não pode associar com um Security Grou|Pode associar com um Security Group                           |
			|Bastion Host            |Não Suportado                         |Pode ser usado como um bastion Host                           |
			|Encaminhamento de porta |Não Suportado                         |Suporta                                                       |
			+------------------------------------------------------------------------------------------------------------------------------+

### VPC Endpoint (PrivateLink)
* Útil para um serviço acessar outro serviço ou recurso na AWS e não tenha que sair para internet, e a conexão fique dentro da rede interna da AWS.
* VPC Gateway Endpoint -> S3 e DynamoDB
* VPC Interface Endpoint -> Para todo o restante.						
    * Para uso de VPC Endpoint entre diferentes regiões é necessário o VPC Peering
    * O EC2 não consegue resolver o DNS Name atrelado a um Interface endpoint, pois ele usa Domain Controller e DCs não tem registro para o interface endpoint. Neste cenário uma solução pode ser alterar o DC para encaminhar consultas não autoritativas para o VPC Resolver, ou modificar o DHCP das as instancias EC2 para usar os servidores de DNS oferecidos pela AWS

### VPC Peering
* É a conexão entre duas VPC					 
* VPC Peering não suporta rota EDGE-TO-EDGE

### Transit Gateway
* O AWS Transit Gateway conecta VPCs e suas redes locais por meio de um hub central simplificando a dificuldade no emparelhamento a medida que sua rede cresce. Ele atua como um roteador de nuvem e cada nova conexão só é feita uma vez. À medida que você se expande globalmente, o emparelhamento entre regiões conecta os AWS Transit Gateways usando a rede global da AWS. Seus dados são automaticamente criptografados e nunca trafegam pela Internet pública. 			
* Suporta Multicast

### Multicast ou broadcast internet
* VPC não suporta multicast ou broadcast, para isso deve ser criado um virtual overlay network running on the OS level of the instance.

### Internet Gateway
* Egress-Only (Somente saída) -  IG somente saída é um componente da VPC horizontalmente escalado, redundante e altamente disponível que permite a comunicação de saída pela IPv6 das instancias na VPC para internet e impede a Internet de iniciar uma conexão IPv6 com suas instancias. 
* Obs.: Para habilitar a comunicação Egress-Only (somente saída pela IPv4), use um NAT gatway

### VPC Flow Logs
* Útil para diagnóstico de restrição de Security Groups, identificar trafego de entrada e saída, O VPC Flow Logs é um recurso Aplicável ao nível de Interface de Rede, Subnet ou VPC. Seus logs podem ser enviados para o S3 ou CloudWatch para posterior análise

### CIDR
* Uma VPC suporta entre um range de IPs entre /16 e /28 
* Um novo bloco de CIDR pode ser adicionado para expandir a VPC, caso a quantidade de IPs disponíveis tenha acabado
			
### Subnets	
* Subnet Publica : É acessível através da internet
* Subnet Privada : Por default, não é acessível através da internet
* DB Subnet Group : Grupo de subnets (tipicamente privadas) que vc destina a sua instancia de DB, e não tem acesso através da internet, mesmo que o grupo seja de subnets publicas.


## Network Access Control List (NACL)
### Ephemeral ports

O client que inicia a requisição escolhe o range de porta ephemeral. O range varia dependendo do Sistema Operacional do client :

   * Many Linux kernels (including the Amazon Linux kernel) use ports 32768-61000.

   * Requests originating from Elastic Load Balancing use ports 1024-65535.

   * Windows operating systems through Windows Server 2003 use ports 1025-5000.

   * Windows Server 2008 and later versions use ports 49152-65535.

   * A NAT gateway uses ports 1024-65535.

   * AWS Lambda functions use ports 1024-65535.