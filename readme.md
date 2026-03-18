# Projeto de Monitoramento com AWS (EC2, CloudWatch e SNS)

Projeto prático de monitoramento em nuvem utilizando serviços da AWS como EC2, CloudWatch e SNS. A solução inclui um dashboard web para visualização de métricas, alarmes e eventos em tempo real.

O projeto foi desenvolvido com foco em boas práticas, especialmente no uso do Free Tier, incluindo a finalização adequada dos recursos para evitar custos desnecessários.

---

## Objetivo

Demonstrar na prática a implementação de um sistema de monitoramento em cloud, abordando desde a configuração de infraestrutura até a visualização de dados em tempo real.

---

## Tecnologias e Serviços Utilizados

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS
- IAM (Identity and Access Management)
- Security Groups
- Scripts de automação

---

## Principais Implementações

- Criação e configuração de uma IAM Role
- Configuração de Security Groups
- Provisionamento de instâncias EC2
- Monitoramento de métricas com CloudWatch
- Criação de alarmes automatizados
- Envio de notificações via SNS
- Desenvolvimento de dashboard web para visualização
- Automação de tarefas com scripts

---

## Contexto do Projeto

Este projeto foi desenvolvido como parte de um desafio da comunidade **Run as Cloud - AWS Certified Developer**, criado por Heberton Geovane, com o objetivo de ajudar profissionais que conquistaram a certificação AWS Cloud Practitioner a aplicarem seus conhecimentos na prática.

---

## Arquitetura do Laboratório

![Arquitetura](assets/architecture-monitoring.png)

---

## Desenvolvimento do Projeto

1. Criação e configuração da IAM Role

Passo importante para que a instância possa coletar logs.

![IAM Role](assets/01.png)
![IAM Role](assets/02.png)

2. Configurando Security Group

Configurei um Security Group para que minha instância pudesse ter acesso a internet.

![SG](assets/03.png)

3. Provisionamento de Instância EC2

Nesta etapa eu criei e configurei uma instância EC2, em seguida configurie a Role com a instância criada.

![EC2](assets/04.png)
![EC2](assets/05.png)

4. Página para fazer o teste do monitoramento e validação do desafio

![web](assets/07.png)

5. Conexão com a instância através do CLI

Aqui estão etapas de configuração através do CLI.

![CLI](assets/06.png)
![CLI](assets/08.png)
![CLI](assets/09.png)
![CLI](assets/10.png)
![CLI](assets/11.png)

6. Verificação da criação do log pelo CLI 

![log](assets/12.png)
![log](assets/13.png)

7. Criação de uma métrica

![log](assets/14.png)

8. Criação do alarme HighErrorCount

Nesta parte fiz este alarme para um teste que foi feito pelo CLI, em que após o erro ser notificado seria notificado no meu e-mail.

![log](assets/16.png)
![log](assets/15.png)

9. Testando o alarme

![log](assets/18.png)
![log](assets/17.png)
![log](assets/19.png)

10. Dashboard de monitoramento

![log](assets/20.png)

11. Último passo do projeto

Como último passo, após concluir o projeto eu encerrei os recursos que criei para não gerar custos.

---

Este projeto faz parte de um desafio prático em Cloud: 

- https://github.com/HebertonGeovane/AWS-EC2-Monitoring-Lab/tree/main
- https://github.com/HebertonGeovane/Monitoramento-Logs-Amazon-EC2 