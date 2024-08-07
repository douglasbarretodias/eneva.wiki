# Solução Eneva

**Autor:** Douglas Barreto Dias  
**Data:** 07/08/2024

---

## Agenda

1. Apresentação Cenário e Premissas Incorporação
2. Cenário Atual
3. Cenário Proposto
4. Dicas e Conclusões Finais

---

## Cenário e Premissas

### Cenário Atual
A Eneva acabou de fechar a compra e incorporação de uma nova empresa do mercado de energia. No processo de incorporação, todos os softwares, licenças e infraestrutura tecnológica serão absorvidos pela Eneva. O time de arquitetura da Eneva precisa analisar as soluções a serem incorporadas e trazer recomendações arquiteturais e riscos referentes a esta incorporação.

### Premissas
- Incorporação do ambiente de tecnologia da empresa adquirida pela Eneva.
- Necessidade de incorporação no prazo de 90 dias.
- Empresa adquirida possui 100 colaboradores que deverão ser incorporados na Eneva.
- ERP principal da Eneva é o SAP S4/HANA.

---

## Cenário Atual

### Cenário Atual - Stack
*(Detalhamento do stack atual)*
![image](https://github.com/user-attachments/assets/61b15d94-485d-4a9b-b701-eb72102a3d55)


### Cenário Atual - Contexto
*(Contexto adicional do cenário atual)*
![image](https://github.com/user-attachments/assets/6e5ddec1-3152-4af3-98ae-f69ffc049c1f)

---

## Cenário Proposto

### Stack – Fase 1
*(Detalhamento do stack proposto para a fase 1)*
![image](https://github.com/user-attachments/assets/79b70756-0c01-4e02-b403-df04286fbf51)

### Stack – Fase 2
*(Detalhamento do stack proposto para a fase 2)*
![image](https://github.com/user-attachments/assets/77dd45c8-8dad-4b4a-bf19-675b09d2f1bf)

---

## Aderência Artefatos e Requisitos

### Artefatos
- **REDUNDÂNCIA**: Sim
- **ALTA DISPONIBILIDADE**: Sim
- **SEGURANÇA**: Sim
- **MONITORAMENTO / OBSERVABILIDADE**: Sim
- **FINOPS**: Sim
- **DEVOPS**: Sim
- **PRAZO MIGRAÇÃO 90 DIAS**: Sim

| Componente                        | Redundância | Alta Disponibilidade | Segurança | Monitoramento/Observabilidade | FinOps | DevOps | Prazo Migração |
|-----------------------------------|-------------|----------------------|-----------|-------------------------------|--------|--------|----------------|
| Totvs - Instância EC2 Multi-AZ    | Sim         | Sim                  |           |                               |        |        | Sim            |
| Banco ERP - RDS for SQL Server MAZ| Sim         | Sim                  |           |                               |        |        | Sim            |
| File Server - AWS Elastic File Sr | Sim         | Sim                  |           |                               |        |        | Sim            |
| AD - AWS Directory Service        |             |                      | Sim       |                               |        |        | Sim            |
| AWS WAF                           |             |                      | Sim       |                               |        |        | Sim            |
| AWS Transit Gateway               |             |                      | Sim       |                               |        |        | Sim            |
| Terraform                         |             |                      |           |                               |        | Sim    | Sim            |
| AWS CI/CD Stack                   |             |                      |           |                               |        | Sim    | Sim            |
| AWS CloudWatch                    | Sim         | Sim                  | Sim       | Sim                           |        |        | Sim            |
| AWS Grafana                       | Sim         | Sim                  | Sim       | Sim                           |        |        | Sim            |
| AWS Organizations = AWS Accounts  |             |                      |           |                               | Sim    |        |                |
| AWS Direct Connect                |             | Sim                  | Sim       |                               |        |        |                |

---

## Dicas e Conclusões Finais

- **Servidor de Banco RDS**: Proporcionar escalabilidade e alta disponibilidade.
- **Active Directory Eneva e Adquirida**: Criar OU no AD Eneva e importar estrutura de AD da adquirida para manutenção dos atuais acessos da adquirida.

### Fase 1
- Contempla a migração das aplicações através de cópias de Máquina.
- Migração do banco de servidor físico para o RDS for SQL Server copiando um backup para o S3 e realizando o restore no RDS. No momento de virada, sincronizar os dois bancos para evitar perda de dados.

### Fase 2
- Implantação do AWS Direct Connect para melhor performance de comunicação entre ambiente atual Eneva e a AWS.
- Desenvolvimento de IAC do ambiente novo no Terraform e versionamento com o Code Commit e automatização via Code Pipeline.

---

**Obrigado**

Douglas Barreto Dias  
[21 99909-4639](tel:+5521999094639)  
[douglasbarreto@gmail.com](mailto:douglasbarreto@gmail.com)  
[LinkedIn](https://www.linkedin.com/in/douglasbarretodias/)

