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

# Configurações básicas e avançadas
# Links para recursos de download, scripts ou repositórios