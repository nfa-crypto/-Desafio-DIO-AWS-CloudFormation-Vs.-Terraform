# 🚀 Desafio DIO — AWS CloudFormation Vs. Terraform

Este laboratório tem como objetivo **implementar uma infraestrutura automatizada utilizando o AWS CloudFormation**.  
O entregável é um **repositório organizado** contendo anotações e insights adquiridos durante a prática, servindo como material de apoio para os seus estudos e futuras implementações.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Aplicar os conceitos aprendidos em um ambiente prático;  
- Documentar processos técnicos de forma clara e estruturada;  
- Utilizar o **GitHub** como ferramenta para compartilhamento de documentação técnica;  
- Compreender o funcionamento do **AWS CloudFormation** e sua aplicação no provisionamento automatizado de recursos.

---

## ☁️ Conceitos Fundamentais

### AWS CloudFormation
O **AWS CloudFormation** é uma ferramenta que automatiza as responsabilidades dentro da nuvem, de forma dinâmica e automatizada. É utilizada também para padronizar os recursos, sendo um facilitador de modelagem e configuração dos recursos na AWS.

**Principais vantagens:**
- Automação completa da infraestrutura;  
- Facilidade de replicação em diferentes regiões;  
- Controle de versão dos templates;  
- Redução de erros humanos e tempo de provisionamento.

---

## Diferença entre CloudFormation e Terraform

AWS CloudFormation e Terraform, embora tenham o mesmo propósito de automatizar a criação, o gerenciamento e a configuração, apresentam algumas diferenças entre eles.

| Característica | **AWS CloudFormation** | **Terraform** |
|----------------|------------------------|----------------|
| **Provedor** | Exclusivo da AWS | Multi-cloud (AWS, Azure, GCP, etc.) |
| **Linguagem** | JSON ou YAML | HCL (HashiCorp Configuration Language) |
| **Gerenciamento de Estado** | Controlado automaticamente pela AWS | Gerenciado via arquivo `terraform.tfstate` |
| **Reutilização de Código** | Suporta StackSets e Macros | Suporta módulos reutilizáveis |
| **Velocidade e Flexibilidade** | Fortemente integrado à AWS, mas menos flexível | Mais flexível e personalizável |
| **Custos** | Gratuito dentro da AWS | Gratuito e open source |
| **Uso Ideal** | Projetos exclusivamente em AWS | Ambientes híbridos ou multi-cloud |

➡️ **Em resumo:**  
- CloudFormation é específico da AWS.  
- Terraform suporta vários provedores de nuvem, o que o torna versátil para um ambiente multicloud.

---

👩‍💻 Desenvolvido como parte do desafio da **Digital Innovation One (DIO)**.

