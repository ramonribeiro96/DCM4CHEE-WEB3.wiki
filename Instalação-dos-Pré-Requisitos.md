## Instalação dos Pré-Requisitos<p/>

Logo após a instalação do Debian(Linux), iremos comentar o repositório do CD/DVD de instalação,<br/>
que se encontra em /etc/apt/sources.list
e adicionar os repositórios oficiais do Debian.<p/>

Nesse link terá um gerador de repositórios oficiais:<br/>
[Debian Sources List Generator](https://debgen.simplylinux.ch/)
<p/>

Após adicionar os repositórios atualize utilizando:<br/>
$apt-get update && apt-get upgrade<br/>

Instale o JDK, irei utilizar o OpenJDK 7:<br/>
$apt-get install openjdk-7-jdk<br/>

Instale o MySQL Server:<br/>
$apt-get install mysql-server<br/> <p/>

OBS: Caso não consiga fazer a instalação dos programas acima, instale o "apt-file" para localizar os repositórios dos mesmos.<br/>
$apt-get install apt-file<br/>
e utilize "$apt-file search" para localiza-los.<br/>



