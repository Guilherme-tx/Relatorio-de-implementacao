# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 03 de Maio de 2026  
**Empresa:** Abstergo Industries  
**Responsável:** Guilherme

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Guilherme**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

A Abstergo Industries é uma empresa do ramo farmacêutico que busca modernizar sua infraestrutura tecnológica, migrando processos tradicionais para a nuvem AWS. A adoção de serviços em nuvem permitirá maior escalabilidade, segurança e, principalmente, redução significativa nos custos operacionais.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: Amazon EC2 (Elastic Compute Cloud)

- **Nome da ferramenta:** Amazon EC2
- **Foco da ferramenta:** Hospedagem da plataforma virtual da farmácia e do sistema de gestão de estoque/vendas.
- **Descrição de caso de uso:**  
  A Abstergo Industries mantinha servidores físicos próprios (on-premises) para hospedar seu sistema de gestão de estoque, controle de vendas e a plataforma de e-commerce da farmácia. Esses servidores geravam custos elevados com manutenção de hardware, energia elétrica, refrigeração e equipe de TI dedicada.

  Com a migração para o **Amazon EC2**, a empresa passou a utilizar instâncias sob demanda e instâncias reservadas, dimensionando os recursos computacionais de acordo com a necessidade real. Durante horários de pico (como promoções ou períodos sazonais de maior demanda por medicamentos), a capacidade é escalada automaticamente via **Auto Scaling Groups**. Nos períodos de baixa demanda, as instâncias são reduzidas, evitando gastos desnecessários.

  **Redução de custos estimada:** Até **40%** em relação à manutenção dos servidores físicos, eliminando custos com hardware, espaço físico e equipe de infraestrutura local.

---

### Etapa 2: Amazon S3 (Simple Storage Service)

- **Nome da ferramenta:** Amazon S3
- **Foco da ferramenta:** Armazenamento seguro e econômico de documentos, relatórios, notas fiscais e imagens de produtos.
- **Descrição de caso de uso:**  
  A farmácia Abstergo Industries gera diariamente um grande volume de documentos regulatórios, incluindo notas fiscais eletrônicas (NF-e), receitas médicas digitalizadas, laudos técnicos de medicamentos controlados, relatórios de auditoria da ANVISA e imagens dos produtos para o catálogo online.

  Anteriormente, esses documentos eram armazenados em servidores de arquivos locais com backup em fitas magnéticas — um processo lento, caro e sujeito a falhas. Com a implementação do **Amazon S3**, toda a documentação passou a ser armazenada em buckets organizados por categoria, com políticas de ciclo de vida configuradas:

  - **S3 Standard:** para documentos acessados frequentemente (últimos 30 dias).
  - **S3 Infrequent Access (IA):** para documentos com acesso esporádico (30-90 dias).
  - **S3 Glacier:** para arquivamento de longo prazo de documentos fiscais (obrigatório manter por 5 anos conforme legislação).

  **Redução de custos estimada:** Até **60%** em armazenamento, com a eliminação de servidores de arquivos locais e custos com mídias de backup físico.

---

### Etapa 3: Amazon RDS (Relational Database Service)

- **Nome da ferramenta:** Amazon RDS
- **Foco da ferramenta:** Gerenciamento do banco de dados relacional contendo informações de clientes, estoque de medicamentos e histórico de vendas.
- **Descrição de caso de uso:**  
  O sistema de gestão da Abstergo Industries utiliza um banco de dados relacional que armazena informações críticas: cadastro de clientes, histórico de prescrições, controle de estoque de medicamentos (incluindo lotes, validades e medicamentos controlados), registros de vendas e dados financeiros.

  O banco de dados era mantido em um servidor dedicado on-premises, exigindo um DBA (Administrador de Banco de Dados) em tempo integral para gerenciar backups, atualizações de segurança, tuning de performance e recuperação em caso de falhas.

  Com a migração para o **Amazon RDS** (utilizando o engine MySQL), a empresa passou a contar com:

  - **Backups automatizados** diários com retenção configurável.
  - **Multi-AZ Deployment** para alta disponibilidade e failover automático.
  - **Read Replicas** para distribuir a carga de leitura do sistema de e-commerce.
  - **Patches de segurança automáticos**, reduzindo riscos de vulnerabilidades.
  - **Monitoramento integrado** via Amazon CloudWatch com alertas automáticos.

  **Redução de custos estimada:** Até **35%** em relação ao modelo anterior, considerando a eliminação do servidor dedicado e a redução de horas do DBA, que agora pode focar em otimizações estratégicas ao invés de tarefas operacionais.

---

## Conclusão

A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado os seguintes benefícios:

- **Redução de custos operacionais** com infraestrutura de TI em até 45% na média geral.
- **Maior escalabilidade** para atender picos de demanda sem investimento prévio em hardware.
- **Segurança aprimorada** com criptografia nativa, backups automáticos e conformidade com normas regulatórias do setor farmacêutico (LGPD e ANVISA).
- **Alta disponibilidade** dos sistemas críticos, garantindo que a plataforma da farmácia esteja sempre acessível.
- **Eliminação de custos** com manutenção de hardware, licenças de software de backup e equipe de infraestrutura dedicada.

O que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, tais como:

- **Amazon CloudFront** para distribuição de conteúdo do e-commerce com baixa latência.
- **AWS Lambda** para automação de processos como notificações de validade de medicamentos.
- **Amazon SNS** para envio de alertas automáticos de reposição de estoque.

---

## Anexos

1. [Documentação Amazon EC2](https://docs.aws.amazon.com/ec2/)
2. [Documentação Amazon S3](https://docs.aws.amazon.com/s3/)
3. [Documentação Amazon RDS](https://docs.aws.amazon.com/rds/)
4. [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
5. [Calculadora de Preços AWS](https://calculator.aws/)
6. Planilha de comparação de custos: On-Premises vs. AWS (arquivo interno)
7. Diagrama de arquitetura da solução na AWS (arquivo interno)

---

**Assinatura do Responsável pelo Projeto:**

**Guilherme**  
Abstergo Industries — Projeto de Migração para AWS
