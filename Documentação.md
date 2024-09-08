# Descrição
O objetivo geral do projeto é abordar as falhas de segurança presentes em aplicações externas desenvolvidas por empresas, buscando implementar uma cultura organizacional centrada em processos, em que a segurança é considerada uma parte fundamental e integrante das regras de negócio, respeitando a tríade da segurança que são integridade, confiabilidade e disponibilidade.

No nível mais aprofundado, buscamos estabelecer um fluxo que, antes de disponibilizar as aplicações externamente na internet, avalie os riscos de segurança presentes no código. Esse processo será desenvolvido em conjunto com ferramentas de código aberto para construir tal fluxo. Inicialmente, faremos uso do GitHub como repositório para as aplicações e códigos. Em seguida, abordaremos o Jenkins para criar pipelines que automatizem o processo de implantação contínua (CI/CD). Dentro dessas etapas de pipeline, o código será submetido a uma análise pela ferramenta SonarQube, que verificará como os requisitos de segurança estabelecidos pela empresa estão sendo atendidos, a fim de determinar se o código está pronto para ser implantado em produção. Este objetivo visa avaliar o código quanto ao cumprimento das boas práticas definidas pela OWASP, visando evitar vulnerabilidades de segurança que possam ser exploradas por hackers.

# Tecnologias utilizadas
* <a href="https://www.jenkins.io/doc/" target="_blank"><img align="center" alt="Jenkins" src="https://img.shields.io/badge/Jenkins-Pipeline-black?style=for-the-badge&logo=jenkins&logoColor=orange"/></a> : Orquestrador responsável por realizar a manipulação e adesão das demais ferramentas para o bom fluxo de CI/CD;

* <a href="https://docs.sonarqube.org/" target="_blank"><img align="center" alt="SonarQube" src="https://img.shields.io/badge/SonarQube-Análise-black?style=for-the-badge&logo=sonarqube&logoColor=blue"/></a>: Ferramenta de análise de vulnerabilidades de código e possíveis furos de segurança;
* **SonarScanner :** Utilitário do SonarQube que permite a análise mais aprofundada das linguagens analisadas e detalhes;
* **Quality Gates :** Perfis de anaálise do SonarQube que auxiliam a definir as regras inerentes a cada linguagem escaneada e avaliada, podendo sendo bastante maleável e personalisável;
* <img align="center" alt= "Linux" src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>: SO utilizada amplamente dentro do contexto do projeto para configurações e realização de scripts, consultas e inputs;
* <a href="https://hub.docker.com/" target="_blank"><img align="center" alt="Docker" src="https://img.shields.io/badge/Docker-Imagens_Docker-black?style=for-the-badge&logo=docker&logoColor=blue"/></a> : Tecnologia de virtualização em containers que permite uma maior disponibilidade de isolamento de recursos para um ambiente mais organizado; 
* <img align="center" alt= "Ngrok" src="https://img.shields.io/badge/Ngrok-1F1E37?style=for-the-badge&logo=ngrok&logoColor=white"/>: Tecnologia para criação de Webhooks necessária para intercomunicação entre containers e aplicações;
* <img align="center" alt= "Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>: Linguagem utilizada na maioria dos scripts que foram desenvolvidos para cumprir as funções de retorno de análise a auto-correção de código;
* **Biblioteca Requests :** Amplamente utilizada para capturar os logs e análise do SonarQube com os scripts realizados em python.
* <img align="center" alt= "Ngnix" src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=black"/>: Tecnologia utilizada para a demonstração em HTML com uma aplicação WEB;

# Arquitetura
<p align="center">
  <img src="https://github.com/user-attachments/assets/7a9cf138-9720-4bee-9add-b16a592df018" alt="agoravai">
</p>

* **Explicação :** A arquitetura da imagem demonstra um pipeline de CI/CD integrado com SonarQube para análise de qualidade de código. O desenvolvedor realiza o commit do código (back-end ou front-end) em um repositório GitHub. O Jenkins CI/CD dispara a análise de qualidade do código através de um container Docker com o SonarQube. Dependendo da análise de scan e das políticas do Quality Gate, o código pode ser recusado ou aprovado. Caso aprovado, o projeto é colocado no ar usando uma imagem Nginx, completando o ciclo de deploy automatizado.

# Colaboradores

* **[Felipe Sampaio](https://www.linkedin.com/in/felipedantas/) :** Orientador com grande conhecimento na área de Infraestutura e DevOps.
* **[Ronyldo Oliveira](https://www.linkedin.com/in/ronyldo-oliveira/) :** Desenvolvedor com experiência na área de Infraestrutura e entusiasta em DevOps;
* **[Sara Maria](https://www.linkedin.com/in/sara-maria-seguranca/) :** Desenvolvedora com experiência na área de Segurança e entusiasta em DevOps;