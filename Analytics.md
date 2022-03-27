## Athena
Athena é um serviço serveless da AWS, de consultas interativas que facilita a análise de dados no Amazon S3 usando SQL padrão;
Tipos de Formatos suportados :
- Apache ORC 
- Apache Parquet
- JSON
Cobrado por query e por montante de dados analisados
**Athena pode ser usado com Driver ODBC**

## Redshift
Serviço de DataWareHouse colunar na AWS, aonde pode se rodar queries em seus dados, é escalável até  petabyte de informação, útil para workloads OLAP
- Baseado no Postgre
- Tipo Columnar
- Carrega os dados vindo do S3, Kinesis FireHouse, DynamoDB DMS
- Pode ter de 1 nó até 128 nós
- Cada nó pode ter até 160 GB de espaço
- Redshift é provisionado, so que vale a pena quando voce tem um uso sustentado, para uso esporadicos use Athena
- Snapshot e Desaster Recovery
- Os backups são armazenados internamente dentro do S3
- Snapshot são incrementais
- Voce pode restaurar um snapshot dentro de um novo cluster
- Snapshot automatizado:
  - a cada 8 horas
  - a cada 5 GB
  - ou não agendado
  - Precisa configurar o periodo de retenção
### Redshift Spectrum
Efetua a analise de queries executada no Redshift, possível executar consultas e recuperar com eficiência os dados estruturados e semiestruturados dos arquivos no Amazon S3 sem que seja necessário carregar os dados em tabelas do Amazon Redshift. As consultas do Redshift Spectrum usam paralelismo massivo para executar muito rapidamente conjuntos de dados grandes. Grande parte do processamento ocorre na camada do Redshift Spectrum, e a maioria dos dados permanece no Amazon S3. Vários clusters podem executar consultas simultaneamente com o mesmo conjunto de dados no Amazon S3 sem precisar fazer cópias dos dados de cada cluster.
- Suporta o tipo de database colunar.

**OBS.: Voce não pode configurar um RedShift cluster para fazer o uso do Auto Scaling group.**

## SageMaker

Amazon SageMaker é um serviço de Machine Learning totalmente gerenciado. Com o SageMaker, cientistas de dados e desenvolvedores podem criar e treinar modelos de Machine Learning com rapidez e facilidade e, depois, implantá-los diretamente em um ambiente hospedado pronto para produção. O serviço oferece uma instância de notebook de autoria Jupyter integrado para facilitar o acesso a fontes de dados para fins de exploração e análise, sem necessidade de gerenciar servidores. Além disso, oferece algoritmos comuns de Machine Learning que são otimizados para execução eficiente com volumes de dados extremamente altos em um ambiente distribuído. Com suporte nativo para algoritmos e estruturas próprios do usuário, o SageMaker oferece opções flexíveis de treinamento distribuído que se ajustam a fluxos de trabalho específicos. Implante um modelo em um ambiente seguro e escalável, inicie-o com alguns cliques no SageMaker Studio ou no console do SageMaker Studio. O treinamento e a hospedagem são cobrados por minutos de uso, sem taxas mínimas nem compromissos antecipados.