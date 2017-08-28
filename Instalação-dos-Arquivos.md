Instalação dos Arquivos<p>
Primeiramente baixaremos todos os arquivos necessários:<br/>
[Releases](https://github.com/ramonribeiro96/DCM4CHEE/releases)<p>
Iremos utilizar o JBOSS(4.2.3.GA), podemos fazer o download no site do SourceForge:<br/>
[SourceForge - JBOSS](https://sourceforge.net/projects/jboss/files/JBoss/JBoss-4.2.3.GA/) <br/>
ou <br/>
$wget https://ufpr.dl.sourceforge.net/project/jboss/JBoss/JBoss-4.2.3.GA/jboss-4.2.3.GA.zip <br/>
para fazer o download direto no linux.<p>
Agora vamos fazer o download do Dcm4chee-arr(Archive), a versão que vou utilizar é a v4.1.0(MySQL): <br/>
[SourceForge - Dcm4chee-arr-4.1.0](https://sourceforge.net/projects/dcm4che/files/dcm4chee-arr/4.1.0/) <br/>
ou<br/>
$wget https://ufpr.dl.sourceforge.net/project/dcm4che/dcm4chee-arr/4.1.0/dcm4chee-arr-4.1.0-mysql.zip <br/>
para fazer o download direto no linux.<p>
Também o download dos arquivos necessários do Dcm4chee, vou usar a versão v2.18.3(MySQL): <br/>
[SourceForge - Dcm4chee-2.18.3](https://sourceforge.net/projects/dcm4che/files/dcm4chee/) <br/>
ou<br/>
$wget https://ufpr.dl.sourceforge.net/project/dcm4che/dcm4chee/2.18.3/dcm4chee-2.18.3-mysql.zip <br/><p>
-------------
A Instalação é simplesmente descompactar os arquivos, eu costumo fazer na pasta "/opt/", mas podem fazer ondem acham melhor. Vamos precisar do Unzip instalado no Debian para descompactar os arquivos, caso não tenha instalado a instalação é feita assim:<br/>
$apt-get install unzip <p>
Agora para descompactar os arquivos:<br/>
Sintax:<br/>
$unzip "nome do arquivo" /"local onde descompactar"/<br/>
o meu ficou assim:<br/>
$unzip dcm4chee-2.18.3-mysql.zip /opt/ <br/>
$unzip dcm4chee-arr-4.1.0-mysql.zip /opt/ <br/>
$unzip jboss-4.2.3.GA.zip /opt/ <br/>

Atualizando...





