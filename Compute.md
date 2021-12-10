## Docker
Produtos que podem rodar o docker Nativamente (Sem a necessidade de instalação)  Fargate, ECS e Elastic BeanStalk
		
## Amazon Workspace 
Desktop Virtual AWS
	
## Appstream
Stream de uma aplicação de Desktop. Voce instala no desktop que tem a aplicação para efetuar o stream da aplicação.
	
## Elastic BeanStalk
* Características do Serviço :
    * Logs de aplicação são armazenados no S3
    * Arquivos de log do servidor podem opcionalmente serem armazenados em um S3 ou em um CloudWatch Logs
    * Permite controle administrativo ao cluster EC2, pode ser acessado via SSH.
    * Composto por três componentes:
        * Aplicação
        * Versão
        * Ambiente
    * Suporte ao Docker

## Serveless
A computação 'sem servidor' não consiste em eliminar servidores, mas em transferir a maior parte da responsabilidade pela infraestrutura e operação da infraestrutura para um fornecedor, para que você possa se concentrar mais nos serviços de negócios.
	
### Lambda : 
* Serviços que acessam : ELB, Kinesys, SQS, API Gateway
* Cobrado por quantidade de memoria e tempo de consumo.
* Tempo máximo de execução de uma função Lambda é de 15 min.
* Maximo de memoria ram que se pode alocar é 10 GB
* As variaveis de ambiente não podem ter mais que 4kbs
* Quando ele é engatilhado por outros serviços AWS você não controla tipo da função (Sincrono ou Assíncrono)
* SAM (Serveless Application Model) Framework de Desenvolvimento Lambda, Dynamo, API Gateway Localmente
* Lambda rastreia automaticamente e reporta através do cloudwatch as seguintes métricas :
    * number of requests, 
    * latency per request, 
    * number of requests resulting in an error.
* Lambda pode acessar recursos em uma subnete privada de uma VPC. Para habilitar o suporte a VPC, você precisa especificar uma ou mais subnets em um único VPC e um grupo de segurança como parte da configuração da função.
			-Lambda Edge
				-Lambda que fica deployado nas Edge location
				-Trabalha junto com o CloudFormation
				-Pode ser usada em diversos cenarios como:
					-Autenticação e Autorização de usuarios;
					-SEO
					-Transformação de Imagens em Tempo Real

### Proxy Lamda :
* Todas a solicitação para o URL do APIGateway é encaminhada direto para o Lambda e a resposta é enviada de Lambda. ou seja, nenhuma modificação no solicitação (parâmetros de consulta, corpo, variáveis) e resposta (código de status, mensagem) são feitas pela APIGateway.


## ECS
### Fargate : 
* O cluster é rodando em cima de uma infraestrurua servelesss, necessidade menor de gerenciamento, menos controle sobre a infraestrurua.
### EC2 : 
* O cluster roda em cima de instancia EC2 que você tem a necessidade de gerenciar, e tem portanto mais controle. Para custo mais efetivo pode ser utilizado fleet de instancias spot.
### Task Definition :
* Para rodar a sua aplicação no ECS, deve ser criado task definition. Task definition é um json que descreve um ou mais containers (até 10), que formam a aplicação. Ele especifica varios parametros da sua aplicação como qual container deve ser usado, qual porta deve ser aberta para aplicação, qual data volume deve ser usado e assim por diante. A task definition pode rodar uma task individual ou tasks dentro de um serviço. Nesse contexto, um serviço é uma configuração que habilita você rodar e gerenciar um numero especifico de tasks simultaneamente em um cluster.
### Roles
Você pode associar uma função do IAM a uma definição de tarefa (task) do ECS ou à operação da API RunTask. Você define a função do IAM a usar em suas definições de tarefa, ou pode usar um cancelamento taskRoleArn ao executar uma tarefa manualmente com a operação da API RunTask
		
## EC2 Instance:
*Tipos de Instancia :
### Spot Instance
Instancia temporária, útil para trabalhos que podem ser interrompidos.
* Tipos de Request :
    * Única : Uma solicitação de Instância spot única permanece ativa até o Amazon EC2 executar a Instância spot, a solicitação expirar ou você cancelar a solicitação.
    * Persistente : Uma solicitação de Instância spot persistente permanecerá ativa até expirar ou até que você a cancele, mesmo se a solicitação tiver sido atendida.
### Spot blocks	
permitem que você solicite instâncias Spot do Amazon EC2 de 1 a 6 horas por vez para evitar ser interrompido enquanto seu trabalho é concluído.
### Spot Fleets 
Conjunto de Spot Instances + (optional) On-Demand Instances
### Documento de identidade da Instancia
* Cada instancia que é iniciada recebe um documento de identidade com informações sobre a instancia que é exposto através do serviço de Metadados da instancia. Os atributos são :			
    * devpayProductCodes	
    * marketplaceProductCodes	
    * availabilityZone	
    * privateIp	
    * version	
    * instanceId	
    * billingProducts	
    * instanceType	
    * accountId	
    * imageId	
    * pendingTime	
    * architecture	
    * kernelId	
    * ramdiskId	
    * region

### Custos
            Estados que são cobrados (Instancia reservada) :
                - stopping
                - terminated/stoped 
            Estado que não são cobrados (Outros)
                - pending
                - stoped
                - terminated

			Opções de Compra de Instancia (do mais caro para o mais barato)
				- Host Dedicada 
				- On-Demand
				- Savings Plans (compromisso de uso específico (medido em USD/hora) por um período de um ou três anos) e exitem três tipos : 
					- Compute Savings Plans (Amazon EC2, AWS Lambda e AWS Fargate), 
					- EC2 Instance Savings Plans (EC2) 
					- Amazon SageMaker Savings Plans (Sage Maker)
				- Reservadas (Exige contrato mínimo de um ou três anos)				
				- Reservada de Capacidade sob Demanda (Não existe tempo de reservada)				
				- Spot (a cobrança é feita do valor no momento que ela se inicia, sendo o valor cobrado pelo tempo que ela ficou em execução)
					Obs.: pode receber avisos de dois minutos antes que a instâncias sejam encerradas, dando a seus aplicativos tempo para se prepararem para um desligamento normal (por exemplo, marcando dados importantes para armazenamento persistente).
							
		Tipos de EC2
			EC2-Classic 
				Instancias EC2 que foram utilizadas até 2013, não havia associação com a VPC
		
			EC2-VPC	
				Plataforma de Instancias EC2 após 2013, há associação com a VPC que pode ser Default ou Custom
		
		
		Tenancy
			Existem os segintes tipos de tenancy de instancias :
			
				Default 
					- É uma instancia executada em um hardware é compartilhado por padrão.
			
				Dedicated
					- Sua instância é executada no hardware de um único usuário.

				Host 
					- Sua instância é executada em um Host dedicado, que é um servidor isolado com configurações que você pode controlar.
	
			Obs.: Não é possível trocar de Tenancy de instancia de Default para Dedicated, de Default para Host ou vice versa. A troca só é permitida de Dedicated para Host ou Host para Dedicated, e não exige tempo de contrato.
		
		Instancias Dedicadas x Hosts Dedidas
			+-----------------------------------------------+----------------------+-----------------+
			|Caracteristicas 								| Instâncias dedicadas | Hosts dedicados |
			+-----------------------------------------------+----------------------+-----------------+
			| Permite o uso de servidores físicos dedicados |  			Sim		   |  		Sim		 |
			+-----------------------------------------------+----------------------+-----------------+
			| Faturamento por instância (sujeito a uma taxa |			Sim		   |				 |
			| de 2¬USD por região) 							|  					   |  				 |
			+-----------------------------------------------+----------------------+-----------------+
			| Faturamento por host							|  					   |  		Sim		 |
			+-----------------------------------------------+----------------------+-----------------+
			| Visibilidade de soquetes, núcleos, IDs de host|  					   |  		Sim		 |
			+-----------------------------------------------+----------------------+-----------------+
			| Afinidade entre um host e uma instância		|  					   |  		Sim		 |
			+-----------------------------------------------+----------------------+-----------------+
			| Inserção de instância específica				|  					   |  		Sim		 |
			+-----------------------------------------------+----------------------+-----------------+
			| Inserção de instância automática				|  			Sim		   |  		Sim		 |
			+-----------------------------------------------+----------------------+-----------------+
			| Adicione capacidade usando uma solicitação de |					   |		Sim		 |
			|alocação										|  					   |				 |
			+-----------------------------------------------+----------------------+-----------------+
			
		Tipos de Instancias
			Storage Optimized Instances
				sequential read and write access to very large data sets on local storage. They are optimized to deliver tens of thousands of low-latency, random I/O operations per second (IOPS) to applications.
			
			Memory Optimized Instances
				are designed to deliver fast performance for workloads that process large data sets in memory
			
			Compute Optimized Instances
				are ideal for compute-bound applications that benefit from high-performance processors, such as batch processing workloads and media transcoding.
			
			General Purpose Instances
				They provide a balance of compute, memory, and networking resources, and can be used for a variety of workloads.
	
			Obs.: 
				- Limite de 20 instancias por região, para cada nova conta. Pode ser requisitado à AWS um formulário para aumento de capacidade.
				- Endereço de IP público não é gerenciável, e é ephemeral
		Placement Group
		
			Cluster
				Um cluster (ou rack ) de servidores no placement group - Mesma AZ, alta performace, menos disponibilidade (jobs que precisam ser completados rapidamente, como de Big Data)
				
			Partition
				Usado em agrupamentos e para sistemas divido entre AZs - Melhor workload distribuído e replicado, mais disponibilidade do que o Cluster (Aplicações que precisam melhorar a disponibilidade)
				
			Spread
				Dividido entre AZs - Instancia separadas, mais disponibilidade, e alta distribuição (HDFS, Kafka) 
			
			Não existe limite para número de instancias alocadas, no entanto se ao adicionar uma instancia ocorrer "insufficient capacity error." você deve reiniciar as instancias do placemente group, restartando as instancias podem migra para um hardware que tenha a capacidade para todas as instancias requisitadas.
	
		Métricas:
			Metricas default de EC2 enviadas ao CloudWatch
				- CPU
				- Disk
				- Network
				- Metadata	

			- Configuração padrão : Enviadas a cada 5 minutos.
			- Configurações Detalhadas : Enviadas a cada 1 minuto.
	
		Tipos de Virtualização
			Hypervisor Nitro - https://aws.amazon.com/pt/ec2/nitro/?nc1=h_ls			
			Hypervisor Xen			
			Obs.: Com o tempo, todos os tipos de instancias usarão Hypervisor Nitro, hoje dependendo do tipo de plataforma ainda é utilizada Hypervisor Xen.
	
		Hosting Instance 
			- Alteração de hospedagem de instancia pode ser feita via CLI,  SDK ou API. Para alterar hospedagem de intancia já existente é necessário pará-la.
	
		Status da Instancia :
			Instancias em Stand by : Standby state pode ser usado para realizar atualizações / alterações / solução de problemas, etc., sem que verificações de saúde sejam realizadas ou instâncias de substituição sejam iniciadas.		
		
		Amazon Machine Image (AMI)
			- Recursos que devem ser copiados manualmente quando copiado um AMI
				- S3 Bucket permission
				- Launch Permission
				- User Defined-Tag

			- Ao definir uma nova imagem uma launch configuration é necessária.
			- Pode ser copiada entre Regiões
			- Pode ser compartilhada entre Contas.
			
		AWS Batch
			AWS Batch é um serviço totalmente gerenciado que habilita voce executar em grande escala workloads de computação sem provisionar fontes ou gerenciamento de agendamento.AWS BATCH diponibiliza desenvolvedores ou cientistas e engenheiros facilmente e eficientemente rodar centenas de milhares batch computacionais na AWS.AWS Batch provisiona dinamicamente e otimiza quantidade e tipos de computadores(por exemplo CPU ou Memoria otimizadas por instancias) baseado no volume e especifico requerimento do job submetido.Esse plano de agendemento e execução de seu batch como EC2 e Spot Instances.Sem a necessidade de instalar ou gerenciar o a computação em batch ou servidor cluster necessario para executar os seus jobs,voce pode analizar resultados e ganho de novos insights.
			AWS Batch é um serviço totalmente gerenciado que habilita voce executar em grande escala workloads de computação sem provisionar fontes ou gerenciamento de agendamento.AWS BATCH diponibiliza desenvolvedores ou cientistas e engenheiros facilmente e eficientemente rodar centenas de milhares batch computacionais na AWS.AWS Batch provisiona dinamicamente e otimiza quantidade e tipos de computadores(por exemplo CPU ou Memoria otimizadas por instancias) baseado no volume e especifico requerimento do job submetido.Esse plano de agendemento e execução de seu batch como EC2 e Spot Instances.Sem a necessidade de instalar ou gerenciar o a computação em batch ou servidor cluster necessario para executar os seus jobs,voce pode analizar resultados e ganho de novos insights.
			Com AWS Batch seu pacote de aplicações em um container especifico ou suas dempendencias são enviados para o seu job usando o AWS Gerenciamento de Console, o CLI ou um SDK. Voce pode especificar a execução de parametros e dempendencia de jobs integrado com uma ampla gama de engines de workflow e linguagens(Como por exemplo Pegasus WMS, Luigi e AWS Step Functions).AWS Batch prove por padrão  jobs e filas e ambientes computacionais definidos quando voce inicia o job.
			- A Orquestração dos Jobs Batch pode ser usado o Step Functions
			- Não precisa de gerenciamento de cluster, totalmente serverless
			- Pode ser usado com instancias spot
			- Batch Multi Node
				- Grande Escala, bom para HPC
				- Não trabalha com instancias spot
			
			
		Metadata e User Data
			- User data is data that is supplied by the user at instance launch in the form of a script.
			- Instance metadata is data about your instance that you can use to configure or manage the running instance.
			- User data is limited to 16KB.
			- User data and metadata are not encrypted.
			- Instance metadata is available at http://169.254.169.254/latest/meta-data/ (the trailing “/” is required).
			- Instance user data is available at: http://169.254.169.254/latest/user-data.
			- The IP address 169.254.169.254 is a link-local address and is valid only from the instance.
			- On Linux you can use the curl command to view metadata and userdata, e.g.
			- “curl http://169.254.169.254/latest/meta-data/”.		
	
		Gerenciamento
			Opswork
				Opsworks é um serviço de gerenciamento de configurações de instancias gerenciadas do Chef e do Puppet, platafomas de automação que permite usar código para automatizar a configuração de servidores.
				
				São três tipos :
					OpsWorks for Chef Automate - Serviço de gerenciamento de configuração que hospeda o Chef Automate (Se vc já for usuário do Chef, escolha o AWS OpsWorks for Chef Automate)
					
					OpsWorks for Puppet Enterprise - Serviço de gerenciamento de configuração que hospeda o Chef Puppet (Se vc já for usuário do Chef, escolha o AWS OpsWorks for Chef Puppet)
				
					OpsWorks Stacks - Serviço de gerenciamento de aplicativos e servidores, com o OpsWorks Stacks você pode modelar o aplicativo como um stack contendo várias layers, como balanceamento de carga e servidor de aplicativo em cada camada, provisionar instancias EC2, habilitar escalabilidade e configurar instancias com receitas do Chef usando o  Chef Solo
				
	
			DML
				- Amazon Data Lifecycle Manager (Amazon DLM) para automatizar a criação, retenção e exclusão de instantâneos tirados para fazer backup de seus volumes do Amazon EBS. Automatizar o gerenciamento de instantâneos ajuda você a:
	
				- Proteja dados valiosos, impondo uma programação de backup regular.
				- Reter backups conforme exigido pelos auditores ou conformidade interna.
				- Reduza os custos de armazenamento excluindo backups desatualizados.
			

			EC2 Config
				- EC2 Config é uma ferramenta de inicialização que executa tarefas durante a inicialização de servidores baseados em Windows. O EC2Launch substituiu o EC2Config nas AMIs do Windows para o Windows Server 2016 e posterior.
	
		Storage :		
		
			Instance Store
				Uma instancia que fornece armazenamento temporário em nível de bloco para a instância. Esse armazenamento está localizado em discos que estão anexados fisicamente ao computador host. O Instance Store é ideal para o armazenamento temporário de informações que são alteradas frequentemente, como buffers, caches, dados de rascunho e outros conteúdos temporários ou para dados replicados em um conjunto de instâncias, como um grupo com balanceamento de carga de servidores Web.
				
				Características chaves de um Instance Store :
					- Você não pode desanexar um volume de armazenamento de instância de uma instância store e anexá-lo a uma instância diferente;
					- Se você criar um AMI a partir de uma instância, os dados em seus volumes de armazenamento de instância não são preservados;
					- Você pode especificar volumes de armazenamento de instância apenas ao iniciá-la;
					- Quando você para, hiberna ou encerra uma instância, todos os blocos de armazenamento no armazenamento da instância são redefinidos. Se ela for for reiniciada (intencionalmente ou acidentalmente), os dados no armazenamento de instância persistirão;
			
			EBS:	
				Criptografia
					- EBS encryptado os dados são encryptados em transito e em repouso
					- EBS não pode encryptar um volume existente
					- EBS não pode criar um volume descriptografado de um snapshot criptografado
					- Suporta apenas criptografia KMS
				
				Custos
				
					- SSDs serão sempre mais caros em relação ao HDDs, 
						- Uteis para radom I/O Operations, 
						- São butáveis,
                        - Otimizado para workload transacional onde envolve grande volume de leitura e escrita e o atributo dominante é o IOPS
				
					- Volumes HDD não podem ser utilizados para boot.
						- Uteis para sequencial I/O Operations, 
                        - Otimizado para grandes processamentos de streaming, onde o atributo dominante é o throuput
					
					- Definição de Preço do Maior para o menor :
						- Volume Provisionado IOPS (IO1) - SSD - $ 0,125 gb/m e $ 0,065 IOPS/m
						- Volume de Proposta Geral(GP2) - SSD - $ 0,10 gb/m
						- Volume Throuput Otimizado (STI) - HDD - $ 0,045 gb/m 
						- Volume Could HDD (SC1) - HDD - $ 0,025 gb/m		
						
					- Caso de Uso:
						- Provisionado IOPS
							- Banco de Dados SQL e NoSql que demanda alta capacidade de IOPS/m
						- General Propouse
							- Para Maquinas virtuais e aplicações interaticas e sensiveis a latencia
							- 3 IOPS para cada 1GB
						- Throuput Otimizado
							- Big Data, WareHouse e processamento de Logs
						- Could HDDs
							- Dados mais frios menos acessados como Backups
				
					- Armazenamento incremental e vc paga apenas pelo bloco alterado
					- IOPS:
						- General Propouse (GP2) minimo 100(aproximadamente 33,33 GiB) IOPS maximo 16,000 (aproximadamente 5,334 GiB) IOPS
						escala  aumenta 3 IOPS por GIB de volume
				Atached
					- Volume não Root, pode ser desanexado e anexado da instancia durante o snapshot
					- RAID0 - Possível juntar multiplos HDs.
					- RAID1 - Possível espelhar multiplos HDs
					- EBS Volume não pode ser desanexado e anexado em uma AZ diferente, para isso é necessário realizar um Snapshot do EBS Volume e criar um outro a partir do Snapshot na outra AZ.
					
				EBS Multi-Attach (Não cai na prova)
				
					O Multi-Attach do Amazon EBS permite anexar um único volume SSD de IOPS provisionadas (io1) a até 16 instâncias baseadas em Nitro que estejam na mesma zona de disponibilidade. Você pode anexar vários volumes habilitados para Multi-Attach a uma instância ou conjunto de instâncias. Cada instância à qual o volume está anexado tem permissão completa de leitura e gravação no volume compartilhado. O Multi-Attach facilita obter maior disponibilidade do aplicativo em aplicativos Linux clusterizados que gerenciam operações de gravação simultâneas.
					
					
				Snapshot
					- O snapshot é uma fotografia no tempo de um EBS Volume
					- Volume root precisa parar a instancia para efetuar o snapshot
					- você não pode criar um snapshot diretamente em outra região, você deve criá-lo na mesma região e fazer a cópia da imagem
					- Ao efetuar uma copia de imagem de uma região para outra é gerado um snapshot automaticamente
					- Através de um snapshot é possivel se criar uma imagem de AMI
					- O Snapshot é salvo automaticamente em um S3
	
			File Store	
				S3
				
					Características do Serviço	
						- SaaS - escala automaticamente
						- Armazenamento baseado em objeto de de chave e valor, sendo o nome e o diretório a chave, e o objeto o valor.
						- O tamanho máximo de upload de objetos por requisição é de 5GB
						- Multipart Upload : Upload de objeto pesado, como melhor throughput, recovery de problemas de rede, consegue pausar e finalizar um upload e o conhece o tamanho do objeto antes de fazer upload (recomendado para arquivos maiores do que 5GB).
						- Tamanho limite de objeto é de 5TB
						- Serviço regional (Você escolhe a região onde será criado o bucket), com visão global (o domínio é global e não pode haver nome de bucket repetidos dentro da AWS)
                        - Melhor custo efetivo entre storage de log					
						- Byte Range Fetches efetua a paralelização do objeto quando é efetuado o download, isso aumenta a velocidade de download dos objetos
						- S3 Transfer Acceleration
							- Somente para Upload ;
							- Aumenta a velocidade de Upload subindo o arquivo atraves de um edge location que irá transferir o arquivo para o S3;
							- Compativel com o Multipart upload
						- S3 CLI de alto (API ) e baixo nivel (Comandos como aws s3 cp) fazem multi part upload automaticamente
						

					Criptografia
						SSE-S3
							SSE-S3 : Encrypt de objetos S3 usando chaves manipuladas e gerenciadas pela a AWS
							Objeto é encryptado do lado do servidor
							Tipo de encryptação : AES-256
							Deve setar o header : "x-amz-server-side-encryption": "AES256"
							
						SSE-KMS
							SS3-KMS : encryptação usando chaves manipuladas e gerenciadas pelo KMS
							Vantagens KMS : Controle sobre quem pode acessar suas chaves e trail de auditoria.
							Objeto é encryptado do lado do servidor 
							Deve setar um header “x-amz-server-side-encryption": ”aws:kms"
							
						SSE-C
							SSE-C : Encryptação do lado do servidor usando chaves gerenciada pelo cliente
							Amazon S3 não armazena a chave que você provê
							HTTPS deve ser usado uma vez que a sua chave é trafegada no header
							Chave de encrypt deve ser provida no HTTP header, para toda requisição HTTP feita
							
						Client Side Encryption
							Biblioteca do client tal como Amazon S3 Encryption Client
							Clients devem encryptar o seu próprio dado antes de enviar para o S3
							Clients devem decryptar seus próprios dados quando leverem do S3
							Clients gerenciam completamente a chave e o ciclo de encryption
							
					Glacier - 
						Criptografia AES-256 nativa
						Não pode ser usado diretamente como destino, deve ser utilizado com política de ciclo de vida inclusive para as opções Snowball

                        Opções de leitura :

                            - Expedited - 1 a 5 minutos, acesso urgente normalmente para arquivo maiores de 250 MB

                            - Standard - 3 a 5 horas, opção default 

                            - Bulk - de 5 a 12 horas, é o menor custo, pode ser para leitura de grandes (até petabyte) de tamanho de objeto.
														
						Glacier Vault
							- O S3 Glacier Vault Lock permite implantar e impor facilmente controles de conformidade para cofres do S3 Glacier individuais com uma política de bloqueio do cofre. Você pode especificar controles como "Write Once Read Many" (WORM – Uma gravação e muitas leituras) em uma política de bloqueio do cofre e bloquear a política de edições futuras. Depois de bloqueada, a política não poderá mais ser alterada.

					S3 Object Lock
						- Com o S3 Object Lock, você pode armazenar objetos usando um modelo write-once-read-many (WORM). O Bloqueio de objeto pode ajudar a evitar que objetos sejam excluídos ou substituídos por um período de tempo fixo ou indefinidamente. Você pode usar o Object Lock para ajudar a atender aos requisitos regulamentares que exigem armazenamento WORM ou simplesmente adicionar outra camada de proteção contra alterações e exclusão de objetos.
							
							Retention Períod - Especifica um período fixo de tempo que um objeto ou bucket se mantém bloqueado. Durante esse período o objeto é WORM, e não pode ser alterado ou deletado.
							
							Legal hold - Prove a mesma proteção do Retention Períod mas não tem data de expiração, pelo contrário, ele se mantém até que explicitamente seja removido.
							
							Obs.: Principais pontos de diferença entre o S3 Object Lock e o Glacier Vault https://awscert1.mrdeveloper2000.com/s3-object-lock-glacier-vault-lock.html
							
					Integrações suportadas 
						- SNS
						- SQS
						- Lambda Functions
									
					Lifecycle
						- Os objetos podem ser elencados por tags ou prefixos para serem movidos.
						- O lifeciclye pode levar em consideração apenas para a versão corrente ou para versões anteriores.
						- O período mínimo de retenção de um objeto para transitar para um S3-Standard-IA e S3-IA-One Zone é de 30 dias. Para Glacier Archive e Deeep Archive não existe período mínimo de retenção 
						- O período mínimo de retenção de armazenamento para um Glacier Archive é de 90 dias e do Glacier Deep Archive é de 180 dias
						- A avaliação da regra do ciclo de vida é feita na ordem em que ela é inserida.
						- Você pode setar a limpeza (quantidade de dias parametrizável) de objetos que não concluiram o upload via multipart upload com sucesso.
					
					Replication
						- Mantem o metadados do objeto de origem
						- O owner se mantém, porém você pode configurar a regra de replicação para alteração do owner
						- A réplica pode ser feita para bucket de da mesma conta ou diferente conta AWS,
						- Você pode escolher a chave KMS ou SSE-S3 de encrypt de dados da réplica.
						- Voce pode determinar quais objetos replicar por prefixo ou tags ou ambos
						- A replicação acontece apenas de novos objetos a patir do momento que a replicação foi configurado
						
					Analitics
						- Analisa o comportamento de utilização dos objetos e sugere um período de lifeciclye rule
										
					Consistencia Forte
						- S3 possui consistencia forte para leitura após escrita ou sobrescrita, trazendo sempre a versão mais atualizada do objeto
				
        			Resiliencia
						- Projetado para 11 noves de durabilidade (99,999999999%) independente do tipo de classe
				
					Disponibilidade
						- Projetado para 99,99 para todos os tipos de classe, exceto Standard IA (99,9) e IA One Zone (99,5)
						
					Reduced Reduncy 
						- Reduced Reduncy é uma opção de armazenamento com níveis de redundância mais baixos do que o armazenamento padrão do Amazon S3. Utéis para armazenamento de objetos facilmente reproduzidos. No entanto a sua durabilidade é 400 vezes maior que a de uma unidade comum de disco, mas não replica objetos tantas vezes quanto o armazenamento padrão do Amazon S3.
						Projetado para fornecer 99,99% de durabilidade e 99,99% de disponibilidade 
						
					S3 Signed URL					
						- Emite uma requisição como usuário do IAM que cria uma URL Pré assinada
						- Tempo de vida limitada
						- Utilizado quando não é utilizado cloud front para entrega de conteúdo.
						- Validade default é 3600 segundos, voce pode alterar no parametro --expires-in-time_by_seconds
						
					Event Notification
						O recurso de notificação do Amazon S3 permite que você receba notificações quando certos eventos acontecem em seu bucket. Para habilitar notificações, você deve primeiro adicionar uma configuração de notificação que identifica os eventos que você deseja que o Amazon S3 publique e os destinos para onde deseja que o Amazon S3 envie as notificações.
						
						O Amazon S3 oferece suporte aos seguintes destinos onde pode publicar eventos:
							- Tópico do Amazon Simple Notification Service (Amazon SNS) 
							- Fila do Amazon Simple Queue Service (Amazon SQS) (Atualmente, a fila SQS padrão só é permitida como destino de notificação de evento do Amazon S3, enquanto a fila SQS FIFO não é permitida.)
							- AWS Lambda
					
					S3 Metadata
						- O metadata não é encryptado portanto a AWS não recomenda que seja armazenado dados sensíveis no metadata do objeto.
						
					S3 sync command
						The sync command uses the CopyObject APIs to copy objects between S3 buckets. The sync command lists the source and target buckets to identify objects that are in the source bucket but that aren't in the target bucket. The command also identifies objects in the source bucket that have different LastModified dates than the objects that are in the target bucket. When you use the sync command on a versioned bucket, only the current version of the object is copied—previous versions are not copied. By default, this behavior preserves object metadata, although the access control lists (ACLs) are set to FULL_CONTROL for your AWS account, which removes any additional ACLs. If the operation fails, you can run the sync command again without duplicating previously copied objects
					
					S3 pattern de URL (Site Static)
						Dependendo da sua região, os endpoints do seu site Amazon S3 seguem um desses dois formatos.
							s3-website dash (-) Região - http://bucket-name.s3-website.Region.amazonaws.com
							s3-website dot (.) Region - http://bucket-name.s3-website-Region.amazonaws.com
							
					S3 Byte Range Fetch
						
						Usando o cabeçalho Range HTTP em uma solicitação GET Object, você pode buscar um intervalo de bytes de um objeto, transferindo apenas a parte especificada. Você pode usar conexões simultâneas com o Amazon S3 para buscar diferentes intervalos de bytes de dentro do mesmo objeto. Isso ajuda você a obter maior rendimento agregado em comparação a uma única solicitação de objeto inteiro. Buscar intervalos menores de um objeto grande também permite que seu aplicativo melhore os tempos de repetição quando as solicitações são interrompidas.
						Uma solicitação de intervalo de bytes é uma maneira perfeita de obter o início de um arquivo que contém metadados e garantir que permaneçamos eficientes durante a verificação do bucket.
					
					S3 Select 
						S3 Select é um novo recurso do Amazon S3 projetado para extrair apenas os dados de que você precisa de um objeto, o que pode melhorar drasticamente o desempenho e reduzir o custo dos aplicativos que precisam acessar dados no S3. Você não pode usar o parâmetro Byte Range Fetch com S3 Select para percorrer o bucket S3 e obter os primeiros bytes de um arquivo.

						- Alerta de exame:
							Observe que, com o Amazon S3 Select, você pode verificar um subconjunto de um objeto especificando um intervalo de bytes para consultar usando o parâmetro ScanRange. Esse recurso permite paralelizar a varredura de todo o objeto, dividindo o trabalho em solicitações separadas do Amazon S3 Select para uma série de intervalos de varredura não sobrepostos. Use o parâmetro Select ScanRange do Amazon S3 e Iniciar em (Byte) e Terminar em (Byte).
					S3 Anti Pattern
						- Cheio de Arquivos Pequenos
						- Arquivos no sistema POSIX
						- WebSite com conteudos Dinamicos
						- Features de buscas e queries, rapidamente alterando o dado
				
				Amazon EFS	
					- Elastic File System (Utilizado para Linux NFS)
					- Compatível com POSIX (Uma sigla, que significa Portable System Operation Unix)
					- Precisa estar na mesma zona de disponibilidade que as instancias
					- Posso montar em mais de uma zona de disponibilidade
					- Não é possivel efetuar uma transferencia cross-region com EFS sem o uso do DataSync, para isso é preciso instalar o DataSync dentro de uma instancia EC2
					- O EFS possui um Lifecicyle com período específico de até 90 dias.
						Classes
							Standard
							Infrequently Accessed
							
					- É possivel aumentar a performance:
						General Propouse 
							- O uso geral fornece a menor latência por operação do sistema de arquivos e pode conseguir isso por padrões de E/S aleatórios ou sequenciais.
							
						MAX I/O
							- Max I/O pode ser escalonada para níveis superiores de taxa de transferência agregada e operações agregadas por segundo e é ideal para aplicativos altamente paralelizados que podem ser escalados para milhares de instâncias do Amazon EC2. O modo de desempenho de E/S máxima só está disponível em sistemas de arquivos do Amazon EFS usando classes de armazenamento Standard.
							
					- Throuput Mode
						Bursting(Throuput escalavel) - Default
						Provisioned(Throuput fixo) 
							- Para aplicações com altas taxas de transferência para armazenamento (MiB / s por TiB) ou com requisitos maiores do que aqueles permitidos pelo modo Bursting Throughput (default).
							- Você pode diminuir a taxa de transferência do sistema de arquivos no modo Provisioned Throughput, desde que tenham se passado mais de 24 horas desde a última redução
							- Você pode alterar entre o modo Provisioned Throughput e o modo Bursting Throughput padrão, desde que tenham se passado mais de 24 horas desde a última alteração do modo de throughput. 
						
					- É necessário ter acesso ao security group do EFS
                    - Pode ser acessado do On Premise via Direct Connect
                    - Trabalha com Shared Files permitindo centenas de acesso simultaneo tanto da cloud como do on-premise
					Você define quando transferir arquivos do EFS para a classe de armazenamento IA, definindo uma política de ciclo de vida. Um sistema de arquivos tem uma política de ciclo de vida que se aplica a todo o sistema de arquivos. Se um arquivo não for acessado pelo período definido na política de ciclo de vida que você escolher, o Amazon EFS mudará o arquivo para a classe de armazenamento IA. Você pode especificar uma das seguintes políticas de ciclo de vida para o sistema de arquivos do Amazon EFS:

					AFTER_7_DAYS
					AFTER_14_DAYS
					AFTER_30_DAYS
					AFTER_60_DAYS
					AFTER_90_DAYS
					
				Amzon FSx
					- FSx - File Server para Windows, mesmas capacidades do EFS, exceto que nele eu tenho a opção de escolher single AZ enquanto o EFS é multi AZ por default.
					- É necessario efetuar o provisionamento de capacidade
					
				Amazon FSx for Lustre
					- Serviço de Armazenamento de Arquivo de alta performace computacional como workload de Machine Learning reinderização de vídeos etc. - - - - Compatível com linux e que pode ser vinculado ao S3
					- É necessario efetuar o provisionamento de capacidade
					- A Capacidade de throughput é diretamente ligada ao tamanho da capacidade provisionada do Fsx
		

