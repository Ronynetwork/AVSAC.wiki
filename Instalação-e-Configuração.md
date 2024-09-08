# Requisitos do sistema
* **Sistema Operacional :** Ubuntu 22.04.4 LTS
* **Espaço em disco :** 70GB
* **Memória RAM :** 6GB<br>

**Obs :** Os requisitos dizem respeito a configuração utilizada no projeto, juntamente com os requisitos recomendados pelos softwares em questão. Visite a página dos softwares para maiores dúvidas [Jenkins](https://www.jenkins.io/doc/book/installing/linux/), [Docker](https://docs.docker.com/desktop/install/linux-install/).

# Passos para instalação
## Criação do Repositório:
* Acesse [GitHub](https://github.com/) para criar sua conta e seu repositório.

## Instalação do Jenkins:
1. **Instalando Java-17:** <br>
![image](https://github.com/user-attachments/assets/c54de67d-527a-4119-9925-2253ed8fdfed)
* Link para a instalação do [Java-17](https://www.jenkins.io/doc/book/installing/linux/#installation-of-java).

2. **Instalando Long Term do Jenkins:** <br>
![image](https://github.com/user-attachments/assets/1447d005-997f-4c26-9afe-7337caba8760) <br>
* Link para a instalação do [Jenkins](https://www.jenkins.io/doc/book/installing/linux/#long-term-support-release).

3. **Verificação de instalação:** <br>
![image](https://github.com/user-attachments/assets/d8afa916-205c-4052-8b6f-2950c044f71b)
* Link para a [verificação](https://www.jenkins.io/doc/book/installing/linux/#start-jenkins)

## Instalação do Docker:
1. **Instalando via APT :** <br>
![image](https://github.com/user-attachments/assets/5cd3f149-9006-42f4-9098-6161244f1711)

* Link da [Instalação do Docker](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

2. **Verificação :**
* Para verificação, o docker disponibiliza uma imagem padrão, basta rodar `sudo docker run hello-world`, se o comando for executado com sucesso, a instalação ocorreu com êxito.

## Instalação do Ngrok (Opcional)
1. **Criar conta no [Ngrok](https://dashboard.ngrok.com/signup)**
2. **Instalação após login :**<br>
![image](https://github.com/user-attachments/assets/71cda4b0-27c3-445a-b5e2-7af42b8ef362)
* Link de instalação [Ngrok install](https://dashboard.ngrok.com/get-started/setup/linux) <br>

**Obs :** A tecnologia foi utilizada apenas para gerenciamento de Webhook, se já possuir DNS pode utilizá-lo como webhook normalmente sem necessidade dessa instalação.

## Instalação do Python
1. Adicionar o repositório do Python: <br>
![image](https://github.com/user-attachments/assets/61b89b2d-a2a3-415a-8b8d-739b9e59bb98)
* Após adicionar precisa apenas realizar a instalação padrão `sudo apt install python3.10` 

# Configurações iniciais
## Configuração inicial do Jenkins
1. **Primeiro Login :** <br>
![image](https://github.com/user-attachments/assets/4386ade7-8d32-4843-8236-441add3de59f)
* Link para verificar a [senha de admninistrador](https://www.jenkins.io/doc/book/installing/linux/#unlocking-jenkins).
* Se atentar que a senha irá aparecer tanto quando iniciar pela primeira vez o Jenkins quanto se der o cat no arquivo, ela é **indispensável** para o login.

2. **Criando Job :** <br>
![image](https://github.com/user-attachments/assets/de5dfa30-1ebe-41f9-9c2a-ac35a7186a2d)
* Clicar em "Nova Tarefa" e depois definir um nome para o projeto e definir como pipeline.
* Após confirmar a criação, clique no nome dele e vá até configurar, lá você irá prosseguir para a parte de pipeline e seguir a configuração abaixo, trocando as credenciais dessa forma:
![image](https://github.com/user-attachments/assets/61def61d-b906-4a9a-8a4e-df65277e5ed2)
* Mais abaixo você deve selecionar o arquivo que vai realizar a construção das configurações do projeto, os chamados "Jenkinsfile", após isso, salve.
