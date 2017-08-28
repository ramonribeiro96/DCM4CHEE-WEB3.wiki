Instalação do Banco de Dados(MySQL) <p>

O Dcm4chee já fornece o Script das tabelas, então só iremos criar a DataBase(DB) e rodar o Script:<br/>
Acesse o Mysql utilizando:<br/>
$mysql -u"usuario" -p"senha"  (sem aspas e junto)<br/>
Agora vamos criar a DB:<br/>
mysql> create database "nome da DB";<br/>
Após criada a DB, vamos criar as tabelas, saia do MySQL, localize o create.mysql que se encontra dentro da pasta do Dcm4chee-2.18.3/sql/ e:<br/>
$mysql -u"usuario" -p"senha" "nome da DB" < create.mysql<br/>


Atualizando...




