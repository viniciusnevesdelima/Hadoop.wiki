Bem Vindo ao Hadoop-Hive wiki!

- Para esse Guia será utilizado o Ubuntu 17 e Hadoop 3.

**# Instalando os Pré-requisitos:**

* $ sudo apt install openssh-server
* $ sudo apt install software-properties-common
* $ sudo apt install python-software-properties
* $ sudo apt install mysql-server

PS: Ao instalar o mysql-server , note que pedirá uma senha.Caso aperte enter sua senha será configurada como default:
* - Login: root
* - Senha: root

# **Instalando Distribuição JAVA 8**

* $ sudo add-apt-repository ppa:webupd8team/java
* $ sudo apt update
* $ sudo apt install oracle-java8-installer

- Confirme local de instalção do Java:
* $ echo $JAVA_HOME

A configuração e criação da database da mesma ficará no MySQL:

* $ sudo su
* $ mysql -uroot -p

Dentro do MySQL criaremos um usuario para o HIVE:

CREATE USER 'hive'@'localhost' IDENTIFIED BY 'hive';
GRANT ALL PRIVILEGES ON *.* TO 'hive'@'localhost';
FLUSH PRIVILEGES;
> exit

Como o Hadoop usa SSH para comunicação entre os nós, utilizaremos keygen para evitarmos ficar digitando a senha:

* $ ssh-keygen
* $ cp /root/.ssh/id_rsa.pub /root/.ssh/authorized_keys
* $ ssh localhost uptime
* $ exit

**# Centralizando as configurações do Hadoop e Spark**

- Existem configurações de ambiente que serão usadas pelo Hadoop, Hive e Spark e compartilhadas pelas contas de usuário root e regulares. Para centralizar essas configurações, foi armazenadas em / etc / profile e foi criado um link simbólico de /root/.bashrc para esse arquivo também. Dessa forma, todos os usuários terão configurações gerenciadas centralizadas.

* $ sudo vi /etc/profile

Ao final do arquivo adicione as seguintes linhas:

* export HADOOP_HOME=/opt/hadoop
* export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:/opt/hive/bin:/opt/spark/bin:/opt/presto/bin
* export HADOOP_CONF_DIR=/opt/hadoop/etc/hadoop
* export HDFS_NAMENODE_USER=root
* export HDFS_DATANODE_USER=root
* export HDFS_SECONDARYNAMENODE_USER=root
* export SPARK_HOME=/opt/spark
* export SPARK_CONF_DIR=/opt/spark/conf
* export SPARK_MASTER_HOST=localhost
* export JAVA_HOME=/usr/lib/jvm/java-8-oracleexport HADOOP_HOME=/opt/hadoop
* export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:/opt/hive/bin:/opt/spark/bin:/opt/presto/bin
* export HADOOP_CONF_DIR=/opt/hadoop/etc/hadoop
* export HDFS_NAMENODE_USER=root
* export HDFS_DATANODE_USER=root
* export HDFS_SECONDARYNAMENODE_USER=root
* export SPARK_HOME=/opt/spark
* export SPARK_CONF_DIR=/opt/spark/conf
* export SPARK_MASTER_HOST=localhost
* export JAVA_HOME=/usr/lib/jvm/java-8-oracle

* $ sudo ln -sf /etc/profile /root/.bashrc
* $ source /etc/profile

**# Downloading Hadoop, Hive, Spark & Presto**

- Iremos instalar todo o software no diretório /opt e também armazenar os dados subjacentes do HDFS. Abaixo, criaremos as pastas com um único comando.

* $ sudo mkdir -p /opt/{hadoop,hdfs/{datanode,namenode},hive,presto/{etc/catalog,data},spark}

O layout das pastas é semelhante ao seguinte:

1. > /opt/
1. > ├── hadoop
1. > ├── hdfs
1. > │   ├── datanode
1. > │   └── namenode
1. > ├── hive
1. > ├── presto
1. > │   ├── data
1. > │   └── etc
1. > │       └── catalog
1. > └── spark




Downloads Hadoop, Hive, Spark & ​​Presto.

* $ DIST=http://www-eu.apache.org/dist
* $ wget -c -O hadoop.tar.gz  $DIST/hadoop/common/hadoop-3.1.0/hadoop-3.1.0.tar.gz
* $ wget -c -O hive.tar.gz    $DIST/hive/hive-2.3.3/apache-hive-2.3.3-bin.tar.gz
* $ wget -c -O spark.tgz      $DIST/spark/spark-2.3.0/spark-2.3.0-bin-hadoop2.7.tgz
* $ wget -c -O presto.tar.gz  https://repo1.maven.org/maven2/com/facebook/presto/presto-server/0.196/presto-server-0.196.tar.gz
* $ wget -c -O presto-cli.jar https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.196/presto-cli-0.196-executable.jar

Descompactação:

* $ sudo tar xvf hadoop.tar.gz --directory=/opt/hadoop --exclude=hadoop-3.0.0/share/doc --strip 1
* $ sudo tar xvf hive.tar.gz --directory=/opt/hive --exclude=apache-hive-2.3.2-bin/ql/src/test --strip 1
* $ sudo tar xzvf spark.tgz --directory=/opt/spark --strip 1
* $ sudo tar xvf presto.tar.gz --directory=/opt/presto --strip 1

Vamos moves o executavel do presto:

* $ sudo mv presto-cli.jar /opt/presto/bin/presto
* $ sudo chmod +x /opt/presto/bin/presto

**# Configurando o Hadoop**

- Esta será uma instalação de máquina única, portanto, a lista de nós mestre e escravos para o Hadoop será apenas localhost.

* $ sudo vi /opt/hadoop/etc/hadoop/master
* localhost
* $ sudo vi /opt/hadoop/etc/hadoop/slaves
* localhost

* $ sudo vi /opt/hadoop/etc/hadoop/core-site.xml

* `<configuration>`
*     `<property>`
*         `<name>fs.default.name</name>`
*         `<value>hdfs://localhost:9000/</value>`
*     `</property>`
*     `<property>`
*         `<name>fs.default.FS</name>`
*         `<value>hdfs://localhost:9000/</value>`
*     `</property>`
* `</configuration>`

* $ sudo vi /opt/hadoop/etc/hadoop/hdfs-site.xml

* ` <configuration>`
*     `<property>`
*         `<name>dfs.datanode.data.dir</name>`
*         `<value>/opt/hdfs/datanode</value>`
*         `<final>true</final>`
*     `</property>`
*     `<property>`
*         `<name>dfs.namenode.name.dir</name>`
*         `<value>/opt/hdfs/namenode</value>`
*         `<final>true</final>`
*     `</property>`
*     `<property>`
*         `<name>dfs.namenode.http-address</name>`
*         `<value>localhost:50070</value>`
*     `</property>`
*     `<property>`
*         `<name>dfs.replication</name>`
*         `<value>1</value>`
*     `</property>`
* `</configuration>`

** O Hadoop possui centenas de configurações para muitos de seus serviços. Os arquivos de configuração XML permitem que você apenas informe quais configurações padrão deseja alterar, o que ajuda a manter esses arquivos mais curtos do que seriam.

**# Configurando o HDFS**

- Agora vamos mudar para o shell do root, formatar o sistema de arquivos HDFS e iniciar o serviço HDFS.

* $ sudo su
* $ hdfs namenode -format
* $ start-dfs.sh

Vamos conceder acesso à conta UNIX para todo o sistema de arquivos. Certifique-se de incluir o nome da sua conta UNIX.

* $ hdfs dfs -chown vinicius /
* $ hdfs dfsadmin -report grep 'Configured Capacity' tail -n1
* $ exit

**# Configurando o Hive**

- A configuração de chaves que está sendo definida abaixo informa ao Hive como falar com o MySQL. O MySQL contém os metadados subjacentes que o Hive gera. Esteja ciente de que existe um nome de usuário e senha para acessar o MySQL no meio do XML.

* $ sudo vi /opt/hive/conf/hive-site.xml

* `<?xml version="1.0" encoding="UTF-8" standalone="no"?>`
* `<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>`
* `<configuration>`
*     `<property>`
*         `<name>javax.jdo.option.ConnectionURL</name>`
*         `<value>jdbc:mysql://localhost/metastore?createDatabaseIfNotExist=true</value>`
*     `</property>`
*     `<property>`
*         `<name>javax.jdo.option.ConnectionDriverName</name>`
*         `<value>com.mysql.jdbc.Driver</value>`
*     `</property>`
*     `<property>`
*         `<name>javax.jdo.option.ConnectionUserName</name>`
*         `<value>hive</value>`
*     `</property>`
*     `<property>`
*         `<name>javax.jdo.option.ConnectionPassword</name>`
*         `<value>hive</value>`
*     `</property>`
*     `<property>`
*         `<name>datanucleus.autoCreateSchema</name>`
*         `<value>true</value>`
*     `</property>`
*     `<property>`
*         `<name>datanucleus.fixedDatastore</name>`
*         `<value>true</value>`
*     `</property>`
*     `<property>`
*         `<name>datanucleus.autoCreateTables</name>`
*         `<value>True</value>`
*     `</property>`
* `</configuration>`

- O Hive também precisará de um conector para o MySQL. O seguinte irá baixar um e armazená-lo na pasta de bibliotecas do Hive.

* $ sudo wget -c http://central.maven.org/maven2/mysql/mysql-connector-java/5.1.28/mysql-connector-java-5.1.28.jar -P /opt/hive/lib/

Iremos inicializar as tabelas do MySQL que o Hive irá usar e iniciar seu serviço Metastore.

* $ schematool -dbType mysql -initSchema
* $ hive --service metastore &

O Spark precisará de acesso ao arquivo de configuração do Hive e ao conector MySQL, portanto, criaremos links simbólicos para mantê-los centralizados.

* $ sudo ln -s /opt/hive/conf/hive-site.xml /opt/spark/conf/hive-site.xml
* $ sudo ln -s /opt/hive/lib/mysql-connector-java-5.1.28.jar /opt/spark/jars/mysql-connector-java-5.1.28.jar

# **Configurando o Spark**

- Quando o Spark lança execuções, ele transfere seus arquivos jar para o HDFS, para que estejam disponíveis para qualquer máquina que trabalhe no referido trabalho. Esses arquivos são uma grande sobrecarga em tarefas menores, então empacotaremos, copiaremos para o HDFS e falar ao Spark que ele não precisa mais copiá-los.

* $ jar cv0f ~/spark-libs.jar -C /opt/spark/jars/ .
* $ hdfs dfs -mkdir /spark-libs
* $ hdfs dfs -put ~/spark-libs.jar /spark-libs/
* $ sudo vi /opt/spark/conf/spark-defaults.conf

* `spark.master spark://localhost:7077`
* `spark.yarn.preserve.staging.files true`
* `spark.yarn.archive hdfs:///spark-libs/spark-libs.jar`

Esta configuração esta referenciando a um pc com pouca memoria, voce pode altera-la conforme sua necessidade.

* $ sudo vi /opt/spark/conf/spark-env.sh

* `SPARK_EXECUTOR_MEMORY=650m`
* `SPARK_DRIVER_MEMORY=650m`
* `SPARK_WORKER_MEMORY=650m`
* `SPARK_DAEMON_MEMORY=650m`

* $ sudo vi /opt/spark/conf/slaves
localhost

* $ sudo /opt/spark/sbin/start-master.sh
* $ sudo /opt/spark/sbin/start-slaves.sh

**# Importando Dados para o Hadoop**

- Esta é também uma área que muda muito com quase todas as principais versões de muitas ferramentas. O Spark 2.3 adicionou um leitor de arquivos ORC vetorizado que eles afirmam ter de 2 a 5 vezes mais velocidade do que o seu código de leitura anterior.
Com isso, se os dados forem armazenados de forma colunar, eles serão mais rápidos para executar análises. Abaixo, vamos converter os dados CSV no formato ORC. Os dados CSV são armazenados em um formato centrado em linha, enquanto o ORC armazena os dados de maneira colunar.

Mas antes de poder armazenar o arquivo CSV na pasta / exemplo_csv no HDFS, primeiro preciso criar a pasta ou recebo uma mensagem de erro.

* $ hdfs dfs -mkdir /exemplo_csv
* $ hdfs dfs -copyFromLocal  /sua_pasta/seuArquivo.csv  /exemplo_csv/
* $ hdfs fsck /exemplo_csv/

**# Convertendo arquivos CSV para o formato ORC**

- O Hadoop pode trabalhar com praticamente qualquer tipo de arquivo, mas para certas tarefas, como agregação, há formatos de arquivo que são otimizados para a tarefa. Os dados importados para o HDFS estão no formato CSV, mas o Spark e o Presto podem analisar os dados mais rapidamente se estiverem no formato ORC primeiro. Abaixo vamos usar o Hive para esta conversão.
 Uma pasta HDFS só deve conter arquivos que correspondam em termos de formato e esquema, se você estiver trabalhando com dados estruturados. Misturar arquivos ORC e ​​CSV na mesma pasta resultará em erros de praticamente todos os softwares que podem ler dados estruturados e semi-estruturados do HDFS. Se você tiver duas cópias de um conjunto de dados em formatos diferentes, precisará salvar em pastas separadas para não confundir nenhum software que tente ler cada cópia.

* $ hive
* CREATE EXTERNAL TABLE seguros_csv (
* NOME VARCHAR(100),
* RENDA DECIMAL(6,2),
* NASC VARCHAR(100),
* SEXO VARCHAR(100),
* LOGR_TIPO0 VARCHAR(100),
* LOGR_TITULO0 VARCHAR(100),
* LOGR_NOME0 VARCHAR(100),
* LOGR_NUMERO0 VARCHAR(100),
* LOGR_COMPLEMENTO0 VARCHAR(100),
* BAIRRO0 VARCHAR(100),
* CIDADE0 VARCHAR(100),
* UF0 VARCHAR(100),
* CEP0 VARCHAR(100),
* LATITUDE VARCHAR(100),
* LONGITUDE VARCHAR(100),
* QTD_FILHO INT,
* SEGURO_VIDA VARCHAR(100),
* APOSENTADO_PENSIONISTA  VARCHAR(100)
* )ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
* LOCATION '/exemplo_csv/';

- Abaixo vamos definir uma nova tabela exemplo_orc e uma pasta no HDFS chamada / exemplo_orc / que ainda não foi criada. O esquema para seguros_orc corresponde ao esquema do arquivo seguros_csv.
  A tabela seguros_orc possui uma instrução na parte inferior para armazenar seu conteúdo no formato ORC. Em seguida, posso executar uma consulta INSERT INTO / SELECT no Hive e converter os dados CSV da pasta / exemplo_csv / para o formato ORC e ​​armazená-los na pasta / exemplo_orc / no HDFS.
  A tabela seguros_orc estará disponível para consultas SQL e eu posso executar SELECT COUNT (*) FROM seguros_csv ou SELECT COUNT (*) FROM seguros_orc e os respectivos conjuntos de dados serão consultados individualmente.

* `CREATE EXTERNAL TABLE seguros_orc(`
* `NOME VARCHAR(100),`
* `RENDA DECIMAL(6,2),`
* `NASC VARCHAR(100),`
* `SEXO VARCHAR(100),`
* `LOGR_TIPO0 VARCHAR(100),`
* `LOGR_TITULO0 VARCHAR(100),`
* `LOGR_NOME0 VARCHAR(100),`
* `LOGR_NUMERO0 VARCHAR(100),`
* `LOGR_COMPLEMENTO0 VARCHAR(100),`
* `BAIRRO0 VARCHAR(100),`
* `CIDADE0 VARCHAR(100),`
* `UF0 VARCHAR(100),`
* `CEP0 VARCHAR(100),`
* `LATITUDE VARCHAR(100),`
* `LONGITUDE VARCHAR(100),`
* `QTD_FILHO INT,`
* `SEGURO_VIDA VARCHAR(100),`
* `APOSENTADO_PENSIONISTA  VARCHAR(100)`
* `)STORED AS orc`
* `LOCATION '/exemplo_orc/';`

O seguinte irá converter os dados CSV em ORC. Se for executado mais de uma vez, os dados serão duplicados. Isso pode ser útil se você quiser gerar mais dados ao fazer comparações.

* INSERT INTO seguros_orc SELECT * FROM seguros_csv;

- Todos os novos arquivos armazenados em uma pasta HDFS estarão disponíveis automaticamente quando o Hive atualizar seus metadados. Portanto, se você criar um novo arquivo CSV a cada dia para um conjunto de dados e armazená-lo em uma pasta com dados dos dias anteriores, ele ingressará automaticamente no restante do conjunto de dados. Qualquer consulta SQL será executada como dados anexados.

**# Consultando Dados com o Spark**

* $ spark-sql --master spark://ubuntu:7077 --num-executors 1

- Fique atento ao que é o arquivo /etc/hosts e verifique o log do Spark Master para qual nome de host ele escolheu para usar.

* SELECT BAIRRO0,COUNT(*) FROM seguros_orc GROUP BY BAIRRO0;

- Para preservar a memória do sistema, encerre os serviços do Spark antes de prosseguir para executar o Presto.

* $ sudo /opt/spark/sbin/stop-master.sh
* $ sudo /opt/spark/sbin/stop-slaves.sh


**# Mecanismo de Consulta Presto do Facebook**

* - Em 2013, o Facebook começou a trabalhar em um novo mecanismo de consulta SQL que poderia analisar os petabytes de dados armazenados mais rapidamente do que qualquer outro mecanismo baseado no Hadoop no momento. Hoje, o Presto é usado por mais de 1.000 funcionários no Facebook para analisar mais de 300 petabytes de dados. O software também está em uso em empresas como Dropbox e AirBNB e é o backend para a oferta Athena da Amazon.

* - O Presto não é tanto um banco de dados, pois não armazena dados em si. Ele serve para consultar dados armazenados fora dos computadores. O Presto é executado, calcula os resultados e os exibe de volta ao usuário. Esse ato de separar as máquinas que armazenam dados das máquinas que examinam esses dados é um recurso fundamental no modelo de escala do Ecossistema do Hadoop.

* - Em termos de integração, o Presto não funciona apenas com o Hive e o HDFS. Possui conectores para consultar dados de Cassandra, MongoDB, PostgreSQL, Redis, RedShift, SQL Server e vários outros armazenamentos de dados.

**# Configurando o Presto**

- O diretório de dados conterá apenas o log e não os dados que estão sendo consultados ou conjuntos de resultados.

* $ sudo vi /opt/presto/etc/node.properties

* `node.environment=development`
* `node.id=ffffffff-ffff-ffff-ffff-ffffffffffff`
* `node.data-dir=/opt/presto/data`

- Presto é escrito em Java e, como tal, nos permite definir várias configurações para a JVM.

* $ sudo vi /opt/presto/etc/jvm.config

* `-server`
* `-Xmx16G`
* `-XX:+UseG1GC`
* `-XX:G1HeapRegionSize=32M`
* `-XX:+UseGCOverheadLimit`
* `-XX:+ExplicitGCInvokesConcurrent`
* `-XX:+HeapDumpOnOutOfMemoryError`
* `-XX:+ExitOnOutOfMemoryError`

* $ sudo vi /opt/presto/etc/config.properties

* `coordinator=true`
* `node-scheduler.include-coordinator=true`
* `http-server.http.port=8080`
* `query.max-memory=4GB`
* `query.max-memory-per-node=4GB`
* `discovery-server.enabled=true`
* `discovery.uri=http://localhost:8080`

* $ sudo vi /opt/presto/etc/log.properties
* com.facebook.presto=INFO

* $ sudo vi /opt/presto/etc/jmx.properties
* connector.name=jmx

* $ sudo vi /opt/presto/etc/catalog/hive.properties
* connector.name=hive-hadoop2
* hive.metastore.uri=thrift://localhost:9083

* $ sudo /opt/presto/bin/launcher start

* - A porta TCP 8080 exporá um serviço da Web se não houver problemas. Se algo der errado /opt/presto/ data irá conter arquivos de log explicando o que aconteceu.

**# Consultando dados com o Presto**

- A seguir, será iniciada a interface de consulta da linha de comando do Presto e conectada ao Hive.

* $ presto --server localhost:8080 --catalog hive --schema default

Agora podemos consultar os dados armazenados no HDFS.

* SELECT BAIRRO0, COUNT(*) FROM seguros_orc WHERE SEGURO_VIDA='NAO' GROUP BY BAIRRO0;

- Quando você executa consultas, a interface da Web do Presto será preenchida com telemetria.

* $ open http://localhost:8080/

* Referências:
* http://tech.marksblogg.com
* https://prestodb.io/
* https://hadoop.apache.org/docs/current/
* https://spark.apache.org/docs/2.2.0/
* https://hive.apache.org/






















