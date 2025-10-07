🚀 Desafio: Executando Tarefas Automatizadas com AWS Lambda e S3
📘 Descrição do Projeto

Este repositório foi desenvolvido como parte do Desafio da DIO com o objetivo de consolidar conhecimentos em tarefas automatizadas utilizando AWS Lambda e Amazon S3.

O desafio propõe aplicar os conceitos aprendidos nas aulas, criar uma automação prática e documentar todo o processo, reforçando o uso de Lambda Functions, armazenamento em nuvem (S3) e documentação técnica com GitHub.

🎯 Objetivos de Aprendizagem

Ao concluir este desafio, desenvolvi as seguintes habilidades:

Aplicar conceitos práticos de funções Lambda integradas com o Amazon S3;

Compreender como automatizar tarefas de forma escalável e sem servidor (serverless);

Documentar processos técnicos de forma clara e organizada;

Utilizar o GitHub como ferramenta para compartilhamento e versionamento de documentação técnica.

⚙️ Tecnologias e Ferramentas Utilizadas

AWS Lambda – para execução automática de funções sem necessidade de servidor;

Amazon S3 – para armazenamento e gerenciamento de objetos;

AWS CloudFormation – para automação de infraestrutura;

Python (ou Node.js, dependendo da linguagem usada no Lambda);

Git e GitHub – para versionamento e documentação do projeto;

Markdown – para formatação do arquivo README.md.

🧠 Conceitos Aplicados

AWS Lambda Function: criação de uma função que é disparada automaticamente a partir de um evento no S3 (como upload de arquivo).

S3 Bucket: configuração de um bucket que armazena os dados e aciona a Lambda Function.

Event Trigger: integração entre S3 e Lambda para execução automática de tarefas.

CloudFormation Template: uso de modelo para provisionar os recursos AWS de forma automatizada.

Logs e Monitoramento: acompanhamento da execução via CloudWatch Logs.

🧾 Passo a Passo Resumido

Criação do bucket S3

Nome definido conforme padrão AWS.

Permissões configuradas corretamente.

Desenvolvimento da Lambda Function

Código escrito para processar arquivos enviados ao bucket.

Teste de execução manual.

Configuração do gatilho (Trigger)

Integração entre o bucket S3 e a Lambda Function.

Evento configurado para acionar automaticamente a função ao receber novos objetos.

Testes e validações

Upload de arquivos para o S3.

Verificação dos logs e resultados da função.

Automação via CloudFormation (opcional)

Template criado para configurar automaticamente o ambiente (Lambda + S3).
🧩 Insights e Aprendizados

Durante o desafio, pude compreender melhor:

O poder da computação serverless e sua eficiência em reduzir custos e esforço operacional.

Como Lambda Functions podem ser facilmente integradas a outros serviços da AWS.

A importância de documentar o processo técnico para futuras implementações.

O uso do GitHub como portfólio técnico, reunindo práticas reais de desenvolvimento em nuvem.

💡 Conclusão

Este desafio reforçou o entendimento dos principais serviços da AWS voltados para automação e escalabilidade.
A experiência prática foi essencial para consolidar a teoria aprendida, criando uma base sólida para futuras aplicações serverless e data-driven.

🧭 Recursos Úteis

Automatizar configuração do S3 Object Lambda com CloudFormation (Documentação AWS)

GitHub Quick Start - DIO

GitBook - Formação GitHub Certification

Guia de Markdown no GitHub

👩‍💻 Autora

Manuela Moreira
💼 Estudante de Análise e Desenvolvimento de Sistemas
💡 Apaixonada por tecnologia, automação e desenvolvimento de soluções práticas.
