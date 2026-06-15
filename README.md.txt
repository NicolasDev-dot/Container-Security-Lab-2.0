# Container Security Lab

## Objetivo

Este laboratório teve como objetivo aplicar conceitos de Container Security, Hardening e Vulnerability Management utilizando Docker e Trivy.

## Ferramentas Utilizadas

* Docker
* Nginx
* Nginx Alpine
* Trivy

## Atividades Realizadas

### 1. Execução de Container

Foi criado um container Nginx utilizando Docker para análise prática de segurança.

### 2. Inspeção do Container

Foram utilizados comandos como:

* docker inspect
* docker exec
* whoami
* id

para analisar a configuração e os privilégios do container.

### 3. Análise de Privilégios

Foi identificado que o container estava executando como usuário root (UID 0), representando um risco de segurança por violar o princípio do menor privilégio.

### 4. Análise da Imagem

Foi realizada a inspeção da imagem nginx:latest para avaliar tamanho, camadas e boas práticas de versionamento.

### 5. Vulnerability Scanning

Foi utilizado o Trivy para identificar vulnerabilidades presentes na imagem.

#### Resultado Inicial

* Total: 232 vulnerabilidades
* Critical: 2
* High: 33

### 6. Comparação com Imagem Alpine

Foi realizada uma nova análise utilizando nginx:alpine.

#### Resultado

* Total: 31 vulnerabilidades
* Critical: 0
* High: 3

## Conclusões

A utilização de imagens minimalistas reduz significativamente a superfície de ataque e a quantidade de vulnerabilidades presentes no ambiente.

O laboratório demonstrou a importância de:

* Hardening de containers
* Vulnerability Management
* Uso de imagens enxutas
* Princípio do menor privilégio
* Segurança da cadeia de suprimentos (Supply Chain Security)

## Habilidades Desenvolvidas

* Docker
* Container Security
* Vulnerability Assessment
* Trivy
* Hardening
* DevSecOps Fundamentals
* Cloud Security Fundamentals

## Evidências

### Container em execução
![Container](screenshots/docker-ps.png)

### Container executando como root
![Root](screenshots/container-root.png)

### Scan da imagem nginx
![Trivy Nginx](screenshots/trivy-nginx.png)

### Scan da imagem nginx:alpine
![Trivy Alpine](screenshots/trivy-nginx-alpine.png)
