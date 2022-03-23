## Cloud Trail 
* Simplifica a análise de segurança
* Rastrear alteração de recursos
* Troubleshooting de aplicação
* CloudTrail entrega eventos para AWS CloudTrail Console, Amazon S3 Bucket e opcionalmente CloudWatch
* CloudWatch Alarme e Cloud WatchEvents podem tomar uma ação quando eventos importantes forem detectados.
* Você pode integrar CloudTrail com CloudWatch Logs para entregar eventos de dados capturados pelo CloudTrail para um fluxo de log CloudWatch Logs.
* O recurso de validação de integridade do arquivo de log do CloudTrail permite que você determine se um arquivo de log do CloudTrail não foi alterado, excluído ou modificado desde que o CloudTrail o entregou ao Amazon S3 bucket especificado.
* Analise de log, se entregue ao S3, pode ser feita com Amazon Athena.
* CloudTrail é por conta AWS.
* Trilhas podem ser habilitadas por região ou uma trilha pode ser aplicada a todas as regiões.
O histórico da API permite análises de segurança, rastreamento de alterações de recursos e auditoria de conformidade.
Registra chamadas de API feitas por meio de:
  * AWS Management Console.
  * SDKs da AWS.
  * Ferramentas de linha de comando.
  * Serviços AWS de nível superior (como CloudFormation).
	
O CloudTrail registra atividades de conta e eventos de serviço da maioria dos serviços AWS e faz os seguintes registro :

   * A identidade do chamador da API.
   * A hora da chamada API.
   * O endereço IP de origem do chamador da API.
   * Os parâmetros do pedido.
   * Os elementos de resposta retornados pelo serviço AWS.

Trilhas podem ser configuradas para registrar eventos de dados e eventos de gerenciamento:
  * Eventos de dados: esses eventos fornecem informações sobre as operações de recursos realizadas em ou dentro de um recurso. Também são conhecidas como operações de plano de dados.
  * Eventos de gerenciamento: os eventos de gerenciamento fornecem informações sobre as operações de gerenciamento realizadas nos recursos da sua conta da AWS. Também são conhecidas como operações de plano de controle. Os eventos de gerenciamento também podem incluir eventos não API que ocorrem em sua conta.
			
### Segurança: 
* Os arquivos de log do CloudTrail são por default criptografados usando S3 Server Side Encryption (SSE).
* Você também pode habilitar a criptografia usando SSE KMS para segurança adicional.
* Uma única chave KMS pode ser usada para criptografar arquivos de log para trilhas aplicadas a todas as regiões.

### Consolidação de Logs
Você pode consolidar registros de várias contas usando um intervalo S3:
* Ligue o CloudTrail na conta de pagamento.
* Crie uma política de intervalo que permite o acesso entre contas.
* Ative o CloudTrail nas outras contas e use o balde na conta de pagamento.

## CloudWatch
Opções de Acesso
* Console do Amazon CloudWatch
* CLI da AWS 
* API do CloudWatch
* AWS SDKs
		
Serviços que são usados com o Cloud Watch
* Amazon Simple Notification Service (Amazon SNS)
* Amazon EC2 Auto Scaling
* O AWS CloudTrail
* AWS Identity and Access Management (IAM)
	
### Cloudwatch Metrics  
São dados sobre o desempenho de seus sistemas (métricas de aplicativo e métricas de recurso da AWS fornecidas por você) 
### Métricas Default 
Fornecida por padrão em muitos serviços, de forma gratuíta	
### Custom Métricas 
São métricas coletadas através do Cloud Watch Agent, uma vez instalado, ele coleta métricas a nível de sistema e envia para o Cloud Watch Logs, essas métricas são cobradas como custom métricas,
				
* Coleta metricas internas a nivel de sistema do EC2 atraves do Sistema Operacional. 
* Coleta métricas a nível de sistema em servidores On premise ou na Cloud, cuja sistemas podem ser Linux ou Windows.
* Recupere métricas personalizadas de seus aplicativos ou serviços usando os protocolos StatsD e CollectD. O StatsD é compatível com os servidores Linux e com os servidores que executam o Windows Server. O CollectD é compatível somente com servidores Linux.
	
### Cloudwatch Logs 
Centraliza os logs de todos os sistemas, aplicativos e serviços da AWS que você usa em um único serviço altamente escalável. Nele é possível fazer pesquisa por padrão ou código de erro, filtros com base em campos específicos etc.
* Tempo : por padrão nunca expiram, mas você pode ajustar a política de retenção para cada grupo de logs, mantendo a retenção indefinida ou 	escolhendo um período de retenção entre um dia e 10 anos.
* Armazena os logs dentro do bucket S3
* O bucket deve ser criptografado com AES-256
* O log pode demorar mais que 12 horas para começar a ser analisados
* A API pode chamar a tarefa CreateExportTask

### Cloudwatch Logs Cross-Account
Uma forma de entralizar o log da companhia para análise de compartamento em tempo real etc é o uso de uma conta centralizada de log (Cross-account log data), para isso Você pode usar um filtro de assinatura com o Kinesis, Lambda ou Kinesis Data Firehose. Portanto, você não pode simplesmente encaminhar o eventos diretamente para o CloudWatch Logs em outra conta. Além disso, o stream do Kinesis Data Firehose não pode se inscrever no CloudWatch Events, para isso use o Data Stream e ele será o source do Firehouse.

		
### Cloudwatch Events 
Observa as alterações nos recursos da Amazon Web Services (AWS). O Eventos do CloudWatch responde a essas alterações operacionais e executa a ação corretiva conforme necessário, enviando mensagens para responder ao ambiente, ativando funções, fazendo alterações e capturando informações de estado. Com regras configurável, é possível associar eventos e roteá-los para um ou mais fluxos ou funções de destino.

### Cloud Watch Alarme
Há duas opções de Alarme no CloudWatch :
			
* Métrica : Olha para uma única métrica e realiza uma ou mais ações com base no valor da métrica ou na expressão relativa a um limite em alguns períodos. A ação pode enviar uma notificação para um Amazon SNS tópico, executar uma ação no Amazon EC2 ou uma ação Auto Scaling ou criar um Systems Manager OpsItem.
			
* Composto : Inclui uma expressão de regra que leva em conta os estados de outros alarmes que você criou. O alarme composto entrará no estado ALARM somente se todas as condições da regra forem atendidas.

#### Recovery de Instancias
Você pode criar um alarme do Amazon CloudWatch que monitore uma instância do Amazon EC2 e recupere-a automaticamente se ocorrer um problema devido a uma falha de hardware subjacente ou um problema que exija o envolvimento da AWS para repará-lo. Instâncias encerradas não podem ser recuperadas.
Uma instância recuperada é idêntica à instância original, incluindo o ID da instância, endereços IP privados, endereços IP elásticos e todos os metadados de instância. Se a instância prejudicada tiver um endereço IPv4 público, ela reterá esse endereço após a recuperação. Se a instância danificada estiver em um placement group, a instância recuperada será executada no placement group.

## X-Ray
O AWS X-Ray ajuda os desenvolvedores a analisar e depurar a produção, aplicativos distribuídos, como aqueles criados usando uma arquitetura de microsserviços. Com o X-Ray, você pode entender o desempenho de seu aplicativo e de seus serviços subjacentes para identificar e solucionar a causa raiz de erros e problemas de desempenho. O X-Ray fornece uma visão ponta a ponta das solicitações conforme elas passam pelo seu aplicativo e mostra um mapa dos componentes subjacentes do seu aplicativo. Você pode usar o X-Ray para coletar dados em contas AWS. O agente do X-Ray pode assumir a função de publicar dados em uma conta diferente daquela em que está sendo executado. Isso permite que você publique dados de vários componentes de seu aplicativo em uma conta central.
Pronto para uso com : 
* Amazon EC2, 
* Amazon EC2 Container Service (Amazon ECS), 
* AWS Lambda, 
* AWS Elastic Beanstalk. 
			
Obs .: Você pode usar o X-Ray com aplicativos escritos em Java, Node.js e .NET que são implantados nesses serviços.

## Dica
CloudWatch		|	Monitoramento de desempenho de recursos, eventos e alertas

CloudTrail		|	Atividades específicas da conta e auditoria

Config			|	Histórico, auditoria e conformidades específicos de recursos