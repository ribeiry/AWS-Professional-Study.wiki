## Security Groups	
É um firewall na camada de instancias aonde voce pode liberar ou negar acessos a determinadas portas
.A AWS removeu o dispositivo de firewall do hub da rede e implementou a funcionalidade de firewall como Statefull no Security Group e Stateless em NACLs
* Regras são stefull (mantém o estado) regra de entrada vale para saída também
* Atua no nível de Interface (Instancia)
* Avalia todas as regras antes de decidir em que momento permitir o trafego
* Suporta apenas regra de permissão "allows"
* Tanto Security Groups quanto NACL são refletidas as alterações imediatamente.

## NACL
* Regras são stateless (Não mantém o estado) regra de entrada não vale para saída
* As regras são executadas imediatamente (e a permissão de uma regra subsequente não contradiz a anterior)
* As regras são executadas do menor para o maior (aconselhável enumera-las de 100 em 100)
* Permite acesso entre subnetes
* As NACL's tem precedencia em cima dos security groups

## Firewall Manager

O AWS Firewall Manager é um serviço de gerenciamento de segurança que permite a configuração e o gerenciamento centralizados de regras do firewall entre todas as contas e aplicações no AWS Organizations. À medida que novos aplicações e recursos são criados, o Firewall Manager facilita a aplicação de conformidade em aplicativos e recursos, forçando um conjunto comum de regras de segurança. Agora, você dispõe de um único serviço para criar e aplicar regras de firewall e políticas de segurança de forma consistente e hierárquica em toda a sua infraestrutura.

Com o AWS Firewall Manager, você pode de forma centralizada configurar regara de AWS Shield Advanced protection, Amazon Virtual Private Cloud (VPC) security groups, AWS Network Firewalls, e Amazon Route 53 Resolver DNS Firewall regras em contas e recursos em sua organização. Ele não oferece suporte a ACLs, GuardDuty e Inspector.

## AWS Inspector

Para CVE assessment, o Amazon Inspector pode ser usado para realizar avaliações de segurança de instâncias do Amazon EC2 usando AWS managed rules packages, como o pacote Common Vulnerabilities and Exposures (CVEs).

## AWS Shield

Ferramenta que ajuda na mitigação de ataques de DDOS

## SSL

Tipo de criptografia somente para transito, juntamente com a sua evolução como por exemplo TLS e o MTLS

## WAF

WAF é o firewall para sua aplicação web ou API que protege contra ataques mais comuns como SQL injection e cross-site scripting, ou pode ainda ter regras espcíficas que você determine.
Conditions
* Cross-Site scripting condition - create one or more cross-site scripting match conditions to identify the parts of web requests
* IP Match Conditions - allow or block web requests based on the IP addresses that the requests originate from
* Geographic Match Conditions - allow or block web requests based on the country that the requests originate from
* Size Constraint Conditions - allow or block web requests based on the length of specified parts of requests
* SQL Inject Match Condition - allow or block web requests that appear to contain malicious SQL code, create one or more SQL injection match conditions.
* String Match Condition - allow or block web requests based on strings that appear in the requests, create one or more string match conditions.
* Regex Match Condition - Web requests based on strings that match a regular expression (regex) pattern that appears in the requests, create one or more regex match conditions.
* Rate Based - Rastre - uma regra que rastreia a taxa de solicitação de cada endereço de IP origem e aciona uma ação da regra nos IPs com taxas que ultrapassam um limite que é definido por um intervalos de tempo de 5 minutos
			
### Utilização
* WAF pode ser utilizado em ALB, API Gateway e CloudFront


## STS 
AWS Security Token Service (AWS STS) é um serviço que habilita a sua requisição temporaria. 
As credenciais temporárias são úteis em cenários que envolvem federação de identidades, delegação, acesso entre contas e funções do IAM.
Suporte a dois tipos de federação :
* Federação de identidades empresariais: 
   Você pode autenticar usuários na rede de sua organização e, em seguida, fornecer aos usuários acesso a AWS sem necessidade de criar novas identidades da AWS para eles e exigindo que eles façam login com outro nome de usuário e senha. Isso é conhecido como a abordagem de logon único (SSO) para acesso temporário

   Obs.: Suporta SAML 2.0 ou Agente de Federação Personalizado
				
* Federação de identidades da Web (Web Identity Provider):
   Você pode permitir que os usuários façam login usando um provedor de identidade de terceiros conhecido, tal como login com Amazon, Facebook, Google ou qualquer provedor compatível com OpenID Connect (OIDC) 2.0. Você pode trocar as credenciais desse provedor por permissões temporárias para usar os recursos em sua conta da AWS

  Obs. : Para dispositivos mobile prefira o Coginito


## Web Identity Federation
Com ele você não tem a necessidade de criar um mecanismo de login, você pode utilizar Identity Providers como Facebook, Google ou Open Connect ID.
Você recebe um token de autenticação que pode ser exportado e gerado credenciais temporarias com roles no IAM para acesso a recursos específicos
Habilita o sign-on(SSO) e habilita também o SAML