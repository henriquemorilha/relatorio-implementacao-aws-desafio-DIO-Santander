# relatorio-implementacao-aws-desafio-DIO-Santander

# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 17/12/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Henrique Morilha  

---

## Introdução

Este relatório apresenta o processo de implementação de serviços AWS na empresa **Abstergo Industries**, realizado por **Henrique Morilha**.  
O objetivo do projeto foi selecionar e implementar **três serviços da AWS** com foco em **redução imediata de custos**, **melhoria de escalabilidade** e **aumento da eficiência operacional**, aproveitando os recursos de computação em nuvem.

---

## Descrição do Projeto

O projeto de implementação foi dividido em **três etapas**, cada uma abordando um problema específico da infraestrutura atual da empresa.

---

### Etapa 1 – Amazon EC2 Auto Scaling

- **Ferramenta:** Amazon EC2 Auto Scaling  
- **Foco:** Escalabilidade automática e redução de custos  
- **Descrição do caso de uso:**  
  A empresa possuía instâncias EC2 dimensionadas para picos de uso, permanecendo ociosas durante grande parte do dia.  
  Com o **EC2 Auto Scaling**, foi possível ajustar automaticamente a quantidade de instâncias conforme a demanda, garantindo alta disponibilidade durante picos e redução de custos em períodos de baixa utilização.

---

### Etapa 2 – Amazon S3

- **Ferramenta:** Amazon Simple Storage Service (S3)  
- **Foco:** Armazenamento escalável e econômico  
- **Descrição do caso de uso:**  
  Arquivos grandes, como vídeos e documentos, eram armazenados em instâncias EC2 e volumes EBS, aumentando os custos operacionais.  
  A migração desses arquivos para o **Amazon S3** permitiu um armazenamento mais barato, altamente durável e escalável, além de facilitar a integração com outros serviços AWS.

---

### Etapa 3 – Amazon RDS

- **Ferramenta:** Amazon Relational Database Service (RDS)  
- **Foco:** Gerenciamento simplificado de banco de dados  
- **Descrição do caso de uso:**  
  O banco de dados da aplicação era gerenciado manualmente, exigindo alto esforço para backups, atualizações e alta disponibilidade.  
  Com o **Amazon RDS**, a empresa passou a contar com backups automáticos, patches gerenciados, redundância Multi-AZ e failover automático, reduzindo riscos operacionais e custos de manutenção.

---

## Conclusão

A implementação dos serviços **Amazon EC2 Auto Scaling**, **Amazon S3** e **Amazon RDS** permitiu à **Abstergo Industries** alcançar uma **redução significativa de custos**, além de maior **confiabilidade**, **escalabilidade** e **simplicidade operacional**.  

Recomenda-se a continuidade da utilização desses serviços e a avaliação constante de novas soluções AWS que possam otimizar ainda mais os processos e a infraestrutura da empresa.

---

## Anexos

- Documentação oficial AWS  
- Diagramas de arquitetura  
- Planilhas de estimativa de custos  

---

**Assinatura do Responsável pelo Projeto:**  

Henrique Morilha
