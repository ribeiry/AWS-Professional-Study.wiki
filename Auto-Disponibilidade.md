## ELB
### Cross-Zone Load Balancing
Habilitado
 - Cada balancer vai distribuir através de todas as suas instancias por AZ
Desabilitado
- Requisições são distribuidas em instancias de nó do elastic load Balancer

### Application Load Balancer 
- Decisão de roteamento da camada de aplicação (HTTP/HTTPS)
- Cross - Zone Load Balancing ativado por default, pode ser desabilitado
#### Round robin
Application Load Balancer usa exclusivamente um algoritmo round-robin para distribuir solicitações recebidas para destinos de back-end. As solicitações seriam distribuídas entre todos os destinos de um grupo de destino de maneira alternada, sem considerar a capacidade ou a utilização.
#### LOR(Least Outstandig Request)
Para rotear solicitações dentro de um grupo de destino. Com esse algoritmo, à medida que a nova solicitação chega, o load balancer a envia ao destino com o menor número de solicitações pendentes. Os destinos que processam solicitações antigas ou com recursos de processamento mais baixos não são sobrecarregados com mais solicitações e a carga é distribuída igualmente entre os destinos.
#### Tipos de Roteamento
- protocol (http e https)
- hostname
- port
- path
- query

#### Tipos de Target Group	
- Instance ID
- Endereço de IP
- Funções Lambda

#### Health Check
- Verificações dos Target Groups registrados para testar seu status. 
Obs.: ALB não pode usar EC2 based health checks
	
### Network Load Balancer
- Decisão de roteamento na camada de transporte (TCP, UDP e SSL)
- Cross - Zone Laod Balancing desabilitado por default, pode ser habilitado
#### Tipos de Roteamento: 
- flow hash routing algorithm
- dynamic host port mapping
Obs.:  Não tem weidght

#### Tipos de Target Group :
- Instance ID
- Endereço de IP
- ALB	
- Limits
- Os Network Load Balancer não têm security groups associados. Portanto, os security groups para seus destinos devem usar endereços IP para permitir o tráfego.
- Não será possível usar os security groups para os clientes como uma origem nos security groups para os destinos. Portanto, os security groups para seus destinos devem usar os endereços IP dos clientes para permitir o tráfego.				

### Classic Load Balancer
- Legado, decisação de roteamento na camada de transporte (TCP, UDP e SSL) e na camada de aplicação (HTTP e HTTPS)
#### Outras características:
- Feature de acesso aos logs são opcionais e vem desabilitado por default,  to analyze traffic patterns and troubleshoot
- ELB São para balancemento de cargas entre AZ'z, para balancemento de carga entre regiões é utilizado o Route 53
- O Stick Session ou Stickness mantém a sessão de uma determinada requisição para um determinado servidor ativa.
- Posso redirecionar a minha carga para: Instancias, IP's e Lambdas Functions

### Connection Drainning
Para garantir que um Elastic Load Balancer pare de enviar solicitações para instâncias que estão cancelando o registro ou não íntegras enquanto mantém as conexões existentes abertas, use a redução da conexão. Isso permite que o balanceador de carga conclua as solicitações em andamento feitas para instâncias que estão cancelando o registro ou não íntegras. O valor de tempo limite máximo pode ser definido entre 1 e 3.600 segundos (o padrão é 300 segundos). Quando o limite de tempo máximo é atingido, o balanceador de carga fecha à força as conexões com a instância de cancelamento de registro.
	