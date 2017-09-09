## Repositórios(Opcional)<p/>
Após a instalação do Debian(Linux), comente o repositório do CD/DVD de instalação,<br/>
que se encontra em /etc/apt/sources.list
e adicione os repositórios oficiais do Debian.<br/>
Link de gerador de repositórios oficiais:<br/>
[Debian Sources List Generator](https://debgen.simplylinux.ch/)<p/>
Atualize:<br/>
$apt-get update && apt-get upgrade<br/>

## OpenJDK 7
Instale o OpenJDK 7:<br/>
$apt-get install openjdk-7-jdk<br/>

## MySQL Server
Instale o MySQL Server:<br/>
$apt-get install mysql-server<br/> <p/>

##
OBS: Caso não consiga fazer a instalação dos programas acima, instale o "apt-file" para localizar os repositórios dos mesmos.<br/>
$apt-get install apt-file<br/>
e utilize "$apt-file search" para localiza-los.<br/>



