## Criar o banco de dados dcm4chee
Criar e inicializar o banco de dados dcm4chee.<br/>
O arquivo create.mysql pode ser encontrada em <Pasta de instalação>/dcm4chee-<x.xx.x>-mysql/sql/create.mysql,<br/> onde <x.xx.x> é a versão dcm4chee.<p>
## MySql 5.5 ou Superior
$mysql -uroot -p<senha><br/>
mysql> create database pacsdb;<br/>
mysql> grant all on pacsdb.* to 'pacs'@'localhost' identified by 'pacs';<br/>
mysql> \q<br/>
$mysql -upacs -ppacs pacsdb < create.mysql<br/><p>
## Criar o banco de dados ARR
Agora crie o banco de dados repositório de registro de auditoria (ARR).<br/>
$mysql -uroot -p<senha><br/>
mysql> create database arrdb;<br/>
mysql> grant all on arrdb.* to 'arr'@'localhost' identified by 'arr';<br/>
mysql> \q<br/>
As tabelas serão criadas automaticamente quando o repositório de registro de auditoria começa pela primeira vez.
Se desejar, <pasta de implantação> \-dcm4chee-arr 3.0.11-mysql \ sql \ dcm4chee-arr-mysql.ddl pode ser usado para criá-los manualmente agora.<br/>
$mysql -uarr -parr arrdb < dcm4chee-arr-mysql.ddl<br/>
## Ajustar a configuração de DB, se necessário
As informações de configuração de banco de dados está contido dentro dcm4chee-<x.xx.x>-mysql/server/default/deploy/pacs-mysql-ds.xml e arr-mysql-ds.xml.<br/>
Se você estiver usando um nome de banco de dados diferente, nome de usuário, etc., você precisa atualizar esse arquivo.
Você também deve otimizar a configuração de banco de dados em my.cnf ou my.ini.
