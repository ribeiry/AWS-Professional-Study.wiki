KMS
		É um serviço que centraliza todas as suas chaves de criptografia. 
		Com ele voce pode:
			- Criar;
			- Rotacionar as chaves;
			- Desabilitar as chaves;
			- Deletar as chaves;
			- Auditar o uso da criptografia
		Não é permitido 
			- Importar chaves default em uma Custom Keys 
			- Migrar de Default Key para Custom Key.
			
		Tipos de Chave do KMS
		
			AWS owned CMKs (Serviço Default Gerenciado pela AWS)
				CMKs de propriedade da AWS são uma coleção de CMKs que um serviço da AWS possui e gerencia para uso em várias contas da AWS. Embora as CMKs de propriedade da AWS não estejam em sua conta da AWS, um serviço da AWS pode usar as CMKs de propriedade da AWS para proteger os recursos em sua conta.
				Não é necessário criar ou gerenciar CMKs de propriedade da AWS. No entanto, não é possível exibi-las, usá-las, rastreá-las ou auditá-las. Não é cobrada taxa mensal nem taxa de uso pelo uso de CMKs de propriedade da AWS e elas não são contabilizadas com base nos Cotas do AWS KMS para sua conta.
		
			AWS managed CMKs (Chave criada pelo usuário no KMS)
				CMKs gerenciadas pela AWS, As CMKs em sua conta que são criadas, gerenciadas e usadas em seu nome por um Serviço da AWS integrado ao AWS KMS. Alguns serviços da AWS são compatíveis apenas com um CMK gerenciado pela AWS. Outros usam um CMK de propriedade da AWS ou oferecem uma escolha de CMKs.
				Você pode Exibir CMKs gerenciadas pela AWS em sua conta,ver suas principais políticas, e auditar seu uso em logs do AWS CloudTrail. No entanto, não é possível gerenciar essas CMKs, alterná-las ou alterar suas políticas de chaves. Além disso, você não pode usar CMKs gerenciadas pela AWS em operações criptográficas de forma direta; o serviço que as cria, usa-as em seu nome.
			
			Customer managed CMKs (Chave importada pelo usuário (deve ser chave simétrica de 256-bit))
				CMKs gerenciadas pelo cliente As CMKs em sua conta da AWS que você as cria, as detém e as gerencia. Você tem controle total sobre esses CMKs, incluindo o estabelecimento e manutenção de suas principais políticas, políticas do IAM e subvenções,Ativação e desativação deles,girando seu material criptográfico,Adição de tags,Criar alias que se referem ao CMK, e agendando os CMKs para exclusão.		
	