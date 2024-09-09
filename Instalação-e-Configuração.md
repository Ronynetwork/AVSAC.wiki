# Requisitos do sistema
* **Sistema Operacional:** Ubuntu 22.04.4 LTS
* **Espaço em disco:** 70GB
* **Memória RAM:** 6GB

**Obs:** Os requisitos dizem respeito à configuração utilizada no projeto, juntamente com os requisitos recomendados pelos softwares em questão. Visite as páginas dos softwares para maiores dúvidas [Jenkins](https://www.jenkins.io/doc/book/installing/linux/), [Docker](https://docs.docker.com/desktop/install/linux-install/).

# Passos para instalação
## Criação do Repositório:
* Acesse [GitHub](https://github.com/) para criar sua conta e seu repositório.

## Instalação do Jenkins:
1. **Instalando Java-17:**  
   ![image](https://github.com/user-attachments/assets/c54de67d-527a-4119-9925-2253ed8fdfed)  
   * Link para a instalação do [Java-17](https://www.jenkins.io/doc/book/installing/linux/#installation-of-java).

2. **Instalando a versão Long Term do Jenkins:**  
   ![image](https://github.com/user-attachments/assets/1447d005-997f-4c26-9afe-7337caba8760)  
   * Link para a instalação do [Jenkins](https://www.jenkins.io/doc/book/installing/linux/#long-term-support-release).

3. **Verificação de instalação:**  
   ![image](https://github.com/user-attachments/assets/d8afa916-205c-4052-8b6f-2950c044f71b)  
   * Link para a [verificação](https://www.jenkins.io/doc/book/installing/linux/#start-jenkins).

## Instalação do Docker:
1. **Instalando via Pipeline:**<br>
![image](https://github.com/user-attachments/assets/f110e522-1ceb-4e2d-a39b-69f49e083435)
* Este pacote é instalado via pipeline com arquivo ja configurado no repositório via APT.
* Link da [Instalação do Docker via APT](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).

2. **Verificação:**  
* Para verificação, o Docker disponibiliza uma imagem padrão. Basta rodar `sudo docker run hello-world`. Se o comando for executado com sucesso, a instalação ocorreu com êxito.

## Instalação do Ngrok (Opcional)
1. **Criar conta no [Ngrok](https://dashboard.ngrok.com/signup).**
2. **Instalação após login:** <br>
![image](https://github.com/user-attachments/assets/64542447-7600-446d-a6bc-a4c032099106)
* Após instalação bem sucedida, adicione seu token e realize o teste com algum IP ou DNS.
* Link de instalação [Ngrok install](https://dashboard.ngrok.com/get-started/setup/linux).

**Obs:** A tecnologia foi utilizada apenas para gerenciamento de Webhook. Se já possuir DNS, pode utilizá-lo como webhook normalmente, sem necessidade dessa instalação.

## Instalação do Python
1. Adicionar o repositório do Python:  
   ![image](https://github.com/user-attachments/assets/61b89b2d-a2a3-415a-8b8d-739b9e59bb98)  
* Após adicionar, basta realizar a instalação padrão `sudo apt install python3.10`.

## Instalação do SonarQube e SonarScanner
* Ambos estão configurados nos arquivos docker-compose no repositório. Você apenas precisa clonar o repositório atual e utilizar os arquivos para realizar a instalação. O comando deve ser `sudo docker compose -f /path/para/o/arquivo up -d`, podendo ser executado via pipeline ou terminal.

# Configurações iniciais
## Configuração inicial do Jenkins
1. **Primeiro Login:**  
   ![image](https://github.com/user-attachments/assets/4386ade7-8d32-4843-8236-441add3de59f)  
* Link para verificar a [senha de administrador](https://www.jenkins.io/doc/book/installing/linux/#unlocking-jenkins).  
* Atenção: a senha aparecerá tanto ao iniciar pela primeira vez o Jenkins quanto ao rodar o comando `cat` no arquivo. Ela é **indispensável** para o login.

2. **Criando Job:**  
   ![image](https://github.com/user-attachments/assets/de5dfa30-1ebe-41f9-9c2a-ac35a7186a2d)  
* Clicar em "Nova Tarefa", definir um nome para o projeto e definir como pipeline.  
* Após confirmar a criação, clique no nome do job e vá até configurar. Na parte de pipeline, siga a configuração abaixo, trocando as credenciais desta forma: <br>
![image](https://github.com/user-attachments/assets/61def61d-b906-4a9a-8a4e-df65277e5ed2)  
* Mais abaixo, você deve selecionar o arquivo que vai realizar a construção das configurações do projeto, chamado "Jenkinsfile". Após isso, salve.

3. **Configurando Credenciais:**  
* **Credencial do Git:**  
Siga o caminho "Gerenciar Jenkins > Credenciais > Clicar em global". Selecione o método de autenticação "Username With Password" e insira seu usuário do Git e o token gerado. Siga o caminho "Perfil > Configurações > Ferramentas de Desenvolvedor > Token de Acesso Pessoal > Token Clássico > Gerar Novo Token Clássico". Insira um nome e selecione a opção "repo". Após gerar o token, copie e insira no campo password do Jenkins e depois salve.  <br>
![image](https://github.com/user-attachments/assets/67dd6547-bcf8-4b79-a3e6-b4ec35438565)  

* **Credencial do SonarQube:**  
Recomendamos realizar a construção via terminal para o primeiro login e configuração do projeto no SonarQube. As credenciais primárias são: "user: admin" "senha: admin". Após logar, clique em "create project > Manually > insira um nome > Set Up > Locally > insira nome do seu token > Generate > copiar o token gerado > continue". Com o token, siga o mesmo caminho para credenciais no Jenkins e selecione "Secret Text", insira um nome para seu token e o token no campo "secret".  <br>
![image](https://github.com/user-attachments/assets/c61edf2c-12b3-48a9-b956-6cddd471abec)  
**Obs:** Certifique-se de que o nome da variável (ID) configurada nas credenciais corresponde ao utilizado na pipeline.

# Configurações avançadas:
1. **Instalando Plugins necessários no Jenkins e Configurando:**
Acesse o caminho "Gerenciar Jenkins > Plugins > Disponíveis" e instale os seguintes plugins: HTML Publisher, SonarQube Scanner e Sonar Quality Gates.

2. **Configuração do HTML Publisher:**  <br>
![image](https://github.com/user-attachments/assets/bc15ab95-a342-4fcd-bcc7-e82448d93a5e)  
* Link para a [Configuração do HTML Publisher](https://plugins.jenkins.io/htmlpublisher/#plugin-content-using-with-pipeline-jobs).  

**Obs:** Lembre-se de alterar as variáveis entre aspas para as que se referem à sua aplicação.

3. **Configurando SonarQube Plugins:**  <br>
   ![image](https://github.com/user-attachments/assets/10cb00d1-20d3-4c7a-8820-0a639957120d)  
* Acesse "Gerenciar Jenkins > Tools > SonarQube Scanner Instalações" para construir uma instalação do SonarScanner. Note que o nome pode ser alterado a seu gosto, mas deve ser referenciado na pipeline.

* Acesse "Gerenciar Jenkins > System > SonarQube Servers" para configurar o nome do servidor SonarQube. Este nome será o utilizado na pipeline para buscar o servidor na web. Atenção ao token e à URL que devem corresponder ao que está sendo utilizado no Jenkins e na sua rede.  <br>
![image](https://github.com/user-attachments/assets/ba01bf15-e2d0-46bb-aab5-73c82e446402)  

* Inserção do Jenkins no grupo Docker com o comando `sudo usermod -aG docker jenkins` e concessão de permissões de root executando `sudo visudo`, necessário para execução de comandos sudo sem autenticação. Insira o comando abaixo no **visudo:**  <br>
![image](https://github.com/user-attachments/assets/ba8285bb-6cdf-4677-94ad-e2c0b449091c)
4. **Configurando Webhook :**
* No Terminal: Execute `ngrok http <sua url>` e copie a url que será fornecida com forwarding. <br> 
![image](https://github.com/user-attachments/assets/5f604756-0aaf-4e52-989a-b24d949414cf)

* No GitHub: Projeto > Settings > Webhooks. Defina um nome, insira a url copiada da execução do Ngrok e adicione "/github-webhook/". Siga a configuração abaixo. <br>
![image](https://github.com/user-attachments/assets/fc3af520-775c-4537-9689-db6a07c462bb)

* No SonarQube: Projeto > Project Settings > Webhooks > Create. Defina um nome, insira a url copiada da execução do Ngrok e adicione "/sonarqube-webhook/". <br>
![image](https://github.com/user-attachments/assets/440e0e36-749d-46ea-a9fb-888a950e4012)
**Obs :** Esta etapa é opicional, caso ja possua webhook de outra ferramenta pode desconsiderar.

# Recomendado para execução
## Recomendamos fortemente a utilização do clone de nossa pipeline para a construção. Os únicos pontos a serem alterados são:
1. URL do Git na pipeline:  <br>
![image](https://github.com/user-attachments/assets/e9810366-d193-41ad-86af-3102caececd9)

2. Definir variáveis de ambiente para autenticação no SonarQube pelo python:<br>
![image](https://github.com/user-attachments/assets/0953b711-c07f-4098-9235-776a0979b89d)
* Nesta etapa, siga o caminho no SonarQube "Administration > Security > Users > Tokens", clique nos três traços e adicione um novo token de usuário, copie e siga para a próxima etapa.
* Nesta etapa, siga o caminho no Jenkins "Gerenciar Jenkins > System > Propriedades globais", crie uma variável de ambiente que vai possuir o valor do token de usuário definido no SonarQube. Lembre-se que o nome utilizado deve corresponder a chamada no script.

# Conclusão
Com este guia, você estará preparado para configurar um ambiente eficiente de automação com **Jenkins**, **Docker**, e **SonarQube**, além de outras ferramentas cruciais para pipelines de **CI/CD**. Ao seguir os passos descritos, desde a instalação até a integração de credenciais e variáveis de ambiente, você garante que o Jenkins possa automatizar desde a construção de projetos até a análise de qualidade de código, tudo de forma contínua.

A integração dessas tecnologias permite um fluxo de trabalho mais ágil e seguro, identificando erros no código logo nas primeiras etapas e facilitando a correção rápida, evitando problemas mais à frente. Com a configuração dos plugins e a definição das credenciais necessárias, você terá um sistema capaz de monitorar e reportar a qualidade do software diretamente na interface do Jenkins.

No fim, esse processo traz não apenas automação, mas também confiança de que o código está sendo testado, analisado e melhorado de forma constante. Isso aumenta a produtividade da equipe e garante entregas de maior qualidade, permitindo que você foque no que realmente importa: a evolução e inovação do projeto.