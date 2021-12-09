## Organization
AWS Organization é um serviço de gerenciamento que permite consolidar multiplas contas em uma só "organization" e gerenciar centralizadamente.

## AWS RAM(Resource Access Managemer)
Serviço que habilita de uma forma facil e rapida o compartilhamento de recursos AWS com várias contas AWS de sua Organização
* Você pode compartilhar Transit Gateway, Subnets, Route53, Subnets

VPC Sharing - O compartilhamento de VPC (parte do Resource Access Manager) permite que várias contas da AWS criem seus recursos de aplicativo, como instâncias EC2, bancos de dados RDS, clusters Redshift e funções Lambda, em Amazon Virtual Private Cloud (VPCs) compartilhados e gerenciados centralmente. Para configurar isso, a conta que possui o VPC (proprietário) compartilha uma ou mais sub-redes com outras contas (participantes) que pertencem à mesma organização do AWS Organizations. Depois que uma sub-rede é compartilhada, os participantes podem visualizar, criar, modificar e excluir seus recursos de aplicativo nas sub-redes compartilhadas com eles. Os participantes não podem visualizar, modificar ou excluir recursos que pertencem a outros participantes ou ao proprietário do VPC. Você pode compartilhar Amazon VPCs para aproveitar o roteamento implícito em um VPC para aplicativos que exigem um alto grau de interconectividade e estão dentro dos mesmos limites de confiança. Isso reduz o número de VPCs que você cria e gerencia enquanto usa contas separadas para faturamento e controle de acessos.

## AWS Config
É um serviço totalmente gerenciado que prove uma fonte para inventario de recursos um historico de configuração dos recursos, e notificações de configurações dos recursos de segurança e para compliance. AWS Config automaticamente avalia a alteração na configuração de recursos contra a configuração que você especificou.

