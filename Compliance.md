## AWS Organization
AWS Organization é um serviço de gerenciamento que permite consolidar multiplas contas em uma só "organization" e gerenciar centralizadamente.

## AWS RAM(Resource Access Managemer)
Serviço que habilita de uma forma facil e rapida o compartilhamento de recursos AWS com várias contas AWS de sua Organização
* Você pode compartilhar Transit Gateway, Subnets, Route53, Subnets

VPC Sharing - O compartilhamento de VPC (parte do Resource Access Manager) permite que várias contas da AWS criem seus recursos de aplicativo, como instâncias EC2, bancos de dados RDS, clusters Redshift e funções Lambda, em Amazon Virtual Private Cloud (VPCs) compartilhados e gerenciados centralmente. Para configurar isso, a conta que possui o VPC (proprietário) compartilha uma ou mais sub-redes com outras contas (participantes) que pertencem à mesma organização do AWS Organizations. Depois que uma sub-rede é compartilhada, os participantes podem visualizar, criar, modificar e excluir seus recursos de aplicativo nas sub-redes compartilhadas com eles. Os participantes não podem visualizar, modificar ou excluir recursos que pertencem a outros participantes ou ao proprietário do VPC. Você pode compartilhar Amazon VPCs para aproveitar o roteamento implícito em um VPC para aplicativos que exigem um alto grau de interconectividade e estão dentro dos mesmos limites de confiança. Isso reduz o número de VPCs que você cria e gerencia enquanto usa contas separadas para faturamento e controle de acessos.

## AWS Config
É um serviço totalmente gerenciado que prove uma fonte para inventario de recursos um historico de configuração dos recursos, e notificações de configurações dos recursos de segurança e para compliance. AWS Config automaticamente avalia a alteração na configuração de recursos contra a configuração que você especificou.

## License Manager
License Manager é um serviço que facilita o gerenciamento de licenças de software como Microsoft, SAP, Oracle etc. Fornecendo ontrole e visibilidade sobre o usu das suas licenças permitindo que você limite licenciamento excedentes e reduza o risco de não conformidade. Voce pode economizar custos usando oportunidades como Bring-Your-Own-License (BYOL), ou seja você pode definir suas licenças existentes para uso com recursos na nuvem.

## IAM 
Serviço Universal onde pode ser criado e controlado entidades **(Users, Groups e Roles)** e criação de  **Policies**. É através do IAM que se gerencia a **Root Account (Owner da conta criada)**

* Acces Key e Secret Key: Usado programaticamente para para chamadas de API do IAM
* IAM Query API: Query parameters usado programaticamente para para chamadas de API do IAM
	
Você pode usar a verificação de condição nas políticas do IAM para procurar uma tag específica. O IAM verifica se a tag anexada ao principal que faz a solicitação corresponde ao nome e valor da chave especificados.

Obs.: 
* IAM Groups é exclusivamente para usuários e não para instancias
* Quando um novo usuario é criado via Console Managemente vc deve escolher incluir senha ou acess key, quando vc cria um novo usuario IAM via CLI ou AWS Api nenhum tipo de credencial é setado por default, vc deve criar posteriormente de acordo com as necessidades do seu usuário.

### IAM Database Autentication
Mecanismo de autententicação de databases para MySQL e Postgre, gerenciado pelo IAM. Com esse método de autenticação, você não precisa usar uma senha quando se conectar a uma instância de banco de dados. Em vez disso, você usa um token de autenticação. Um token de autenticação é uma string exclusiva de caracteres que o Amazon RDS gera mediante solicitação. Os tokens de autenticação são gerados usando o Signature Versão 4 da AWS. Cada token tem uma vida útil de 15 minutos. Você não precisa armazenar as credenciais de usuário no banco de dados, porque a autenticação é gerenciada externamente usando o IAM. Você também pode usar a autenticação de banco de dados padrão caso necessite.
			
#### Benefícios :				
* Trafego de rede do IAM para a base de dados é criptografado usando Secure Sockets Layer (SSL).
* Você pode usar o IAM para centralizar o gerenciamento de acesso do seu recurso de database, ao invés de gerenciar cada Data base individualmente.
* Para aplicações rodando no Amazon EC2, voce pode usar perfil de credenciais especificas para a sua instancia para acessar a sua database ao invés de senha para aumentar a segurança.

### IAM Security Tools
			• IAM Credential Report (nível de conta)
				Um report que lista todas as contas de usuário e o status de suas varias credenciais 
			• IAM Access Advisor
				Access Advisor mostra as permissões de serviços concedida a um usuário e quando esses serviços foram acessados pela última vez 
				Você pode usar essa informação para revisar suas policies	