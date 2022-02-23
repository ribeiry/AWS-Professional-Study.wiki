## Estratégia de Desaster Recovery
### Pilot Light
Versão mínima apenas apenas com serviços core do seu negócio sempre ativa.
			
### Warm Standby
Versão reduzida do seu ambiente totalmente funcional em execução. Ele extende o método Pilot Light, é uma solução de espera quente onde alguns serviços estão sempre em execução o que reduz o tempo de recuperação. Essa opção é mais cara, comparado ao Pilot Light
		
### Multi-Site
Uma solução que roda assim como sua infraestrutura atual em uma configuração ativo-ativo. O método de replicação de dados que você emprega será determinado pelo ponto de recuperação que você escolher, RTO ou RPO. Esta opção é mais cara em comparação com o Pilot Light.
	
### Backup and Restore
Esse modelo é aplicado em ambientes tradicionais onde o backup é feito em Fitas, o que aumenta o tempo de Recovery. A AWS permite uma combinação de Glacier e S3 para produzir uma de backup em camadas. Se você usar o método de Backup e Restauração, definitivamente verá uma perda de dados críticos dependendo do RPO.
	

## Medidas de Recovery 
### RTO  
Recovery Time Objective (o tempo máximo de inatividade permitido antes que as operações degradadas sejam restauradas)

### RPO
Recovery Point Objective (a janela de tempo máximo permitida em que você aceitará a perda de transações durante o processo de DR)