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

### Consolidação de Logs : 
Você pode consolidar registros de várias contas usando um intervalo S3:
* Ligue o CloudTrail na conta de pagamento.
* Crie uma política de intervalo que permite o acesso entre contas.
* Ative o CloudTrail nas outras contas e use o balde na conta de pagamento.

## X-Ray
O AWS X-Ray ajuda os desenvolvedores a analisar e depurar a produção, aplicativos distribuídos, como aqueles criados usando uma arquitetura de microsserviços. Com o X-Ray, você pode entender o desempenho de seu aplicativo e de seus serviços subjacentes para identificar e solucionar a causa raiz de erros e problemas de desempenho. O X-Ray fornece uma visão ponta a ponta das solicitações conforme elas passam pelo seu aplicativo e mostra um mapa dos componentes subjacentes do seu aplicativo. Você pode usar o X-Ray para coletar dados em contas AWS. O agente do X-Ray pode assumir a função de publicar dados em uma conta diferente daquela em que está sendo executado. Isso permite que você publique dados de vários componentes de seu aplicativo em uma conta central.
Pronto para uso com : 
* Amazon EC2, 
* Amazon EC2 Container Service (Amazon ECS), 
* AWS Lambda, 
* AWS Elastic Beanstalk. 
			
Obs .: Você pode usar o X-Ray com aplicativos escritos em Java, Node.js e .NET que são implantados nesses serviços.