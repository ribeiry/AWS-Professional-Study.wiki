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


## Network Access Control List (NACL)
### Ephemeral ports

O client que inicia a requisição escolhe o range de porta ephemeral. O range varia dependendo do Sistema Operacional do client :

   * Many Linux kernels (including the Amazon Linux kernel) use ports 32768-61000.

   * Requests originating from Elastic Load Balancing use ports 1024-65535.

   * Windows operating systems through Windows Server 2003 use ports 1025-5000.

   * Windows Server 2008 and later versions use ports 49152-65535.

   * A NAT gateway uses ports 1024-65535.

   * AWS Lambda functions use ports 1024-65535.