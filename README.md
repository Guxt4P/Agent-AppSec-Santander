DIO Agent — Análise de Vulnerabilidades e Segurança Defensiva (AppSec & Blue Team)
Projeto desenvolvido como atividade prática do Bootcamp de Cibersegurança Santander & DIO.
A proposta consiste em aprimorar o projeto original DIO Agent, transformando-o em um assistente especializado em segurança da informação, com capacidade de identificar vulnerabilidades, avaliar riscos e apresentar recomendações para proteger sistemas e aplicações.
Para isso, foram utilizadas técnicas de engenharia de contexto, organizando instruções, personalidade, conhecimentos técnicos e habilidades específicas do agente.

───

🎯 Objetivo do Projeto
O principal objetivo foi desenvolver uma especialização do DIO Agent voltada para Análise de Vulnerabilidades, Application Security (AppSec) e Blue Team.
O agente foi configurado para trabalhar com uma abordagem educativa e defensiva, seguindo algumas etapas durante suas análises:
1. Análise do ambiente: compreender o sistema, as tecnologias utilizadas e o contexto do problema.
2. Identificação da vulnerabilidade: reconhecer possíveis falhas e explicar como elas podem afetar a segurança.
3. Avaliação de riscos: classificar a gravidade considerando impacto e probabilidade, utilizando os níveis Baixo, Médio, Alto e Crítico.
4. Recomendações de segurança: apresentar medidas para corrigir ou reduzir os riscos identificados.
5. Validação: verificar se as correções propostas atendem aos objetivos de segurança.

───

📂 Estrutura do Projeto
Os arquivos foram organizados para separar as configurações do agente, os materiais de conhecimento e os recursos utilizados nas análises.
text
.
├── agent/
│   ├── persona.md
│   ├── knowledge/
│   │   └── security-basics.md
│   └── skills/
│       └── vulnerability_analysis/
│           ├── SKILL.md
│           └── readme.md
├── AGENTS.md
├── app.py
├── SECURITY-REVIEW.md
├── images/
├── .gitignore
└── README.md

Principais arquivos e modificações
• persona.md: define a personalidade do agente, sua comunicação e sua postura como mentor de segurança.
• security-basics.md: reúne conceitos fundamentais de segurança da informação, incluindo a tríade CIA, classificação de riscos e referências técnicas.
• SKILL.md: apresenta as instruções necessárias para realizar análises de vulnerabilidades de maneira organizada e defensiva.
• readme.md: documenta a finalidade e o funcionamento da habilidade desenvolvida.
• AGENTS.md: registra as orientações para que o agente reconheça quando utilizar sua especialização em segurança.
• app.py: arquivo utilizado para demonstrar uma vulnerabilidade de SQL Injection e sua correção.
• SECURITY-REVIEW.md: relatório com os resultados da análise de segurança e as recomendações de melhoria.

───

🚀 Melhorias Implementadas
Uma das principais melhorias foi o aprimoramento da base de conhecimento do agente, permitindo análises mais completas e fundamentadas.
Entre os conteúdos adicionados e organizados estão:
• Critérios para classificação de vulnerabilidades por nível de gravidade.
• Conceitos de confidencialidade, integridade e disponibilidade (Tríade CIA).
• Aplicação do princípio do menor privilégio (PoLP).
• Conceito de defesa em profundidade.
• Referências ao OWASP Top 10.
• Utilização das classificações CWE e CVE.
• Compreensão do sistema de pontuação CVSS.
• Referência ao framework MITRE ATT&CK.
• Etapas de investigação e análise defensiva.
Essas melhorias ajudam o agente a diferenciar possíveis vulnerabilidades de falhas efetivamente confirmadas.

───

⚙️ Ferramentas Utilizadas
O desenvolvimento e os testes foram realizados utilizando ferramentas de programação e Inteligência Artificial.
• Visual Studio Code: ambiente de desenvolvimento.
• GitHub Copilot Chat: interação com o agente e análise dos arquivos.
• Python: linguagem utilizada no exemplo prático de aplicação.
• Markdown: organização das instruções e documentação.
• Git e GitHub: versionamento e armazenamento do projeto.
Como utilizar o agente
1. Baixar ou clonar o repositório.
2. Abrir a pasta do projeto no Visual Studio Code.
3. Iniciar o GitHub Copilot Chat.
4. Disponibilizar os arquivos de configuração do agente como contexto.
5. Solicitar uma análise de código ou um cenário de segurança.
6. Avaliar as vulnerabilidades identificadas e as recomendações apresentadas.
Arquivos importantes para fornecer como contexto:
text
AGENTS.md
agent/persona.md
agent/knowledge/security-basics.md
agent/skills/vulnerability_analysis/SKILL.md


───

🧪 Testes e Resultados
1. Identificação e correção de SQL Injection
Foi utilizado o arquivo app.py para testar a capacidade do agente de identificar vulnerabilidades em aplicações.
Atividade realizada:
• Análise do código de autenticação.
• Identificação de uma falha relacionada a SQL Injection.
• Avaliação da gravidade do problema.
• Associação da vulnerabilidade à técnica T1190 do MITRE ATT&CK.
• Aplicação de consultas parametrizadas como medida corretiva.
• Elaboração de um relatório técnico com os resultados.
Resultado obtido:
O agente identificou o problema, classificou sua gravidade como crítica e apresentou uma alternativa mais segura para o tratamento das consultas ao banco de dados.
Também apontou a importância de utilizar métodos adequados de armazenamento de senhas, como funções de hash específicas para credenciais.
2. Avaliação de cenário de segurança
Também foi realizado um teste utilizando um cenário fictício de um servidor Ubuntu exposto à internet.
O objetivo foi verificar se o agente seria capaz de solicitar informações sobre o ambiente antes de recomendar procedimentos de segurança.
Essa atividade permitiu avaliar sua capacidade de investigação, interpretação de contexto e orientação defensiva.
Evidências dos testes:
• images/Evidencia1.png
• images/Evidencia2.png

───

🛡️ Importância da Segurança Defensiva
O desenvolvimento deste projeto demonstrou como a Inteligência Artificial pode auxiliar na identificação e compreensão de vulnerabilidades.
Também reforçou a importância de práticas como revisão de código, controle de acesso, proteção de credenciais, atualização de sistemas e monitoramento contínuo.
A combinação de conhecimento técnico e ferramentas inteligentes pode contribuir para tornar os processos de análise de segurança mais organizados e eficientes.

───

⚠️ Aviso Legal e Ético
Este projeto possui finalidade exclusivamente educacional.
As análises e simulações foram destinadas ao estudo de segurança da informação em ambientes controlados. Qualquer teste em sistemas de terceiros deve possuir autorização prévia.

───

👨‍💻 Autor
Gustavo Henrique Peres de Souza
Projeto desenvolvido como parte do Bootcamp de Cibersegurança Santander & DIO.
GitHub: https://github.com/Guxt4P
Área de estudo: Cibersegurança, Análise de Vulnerabilidades, AppSec e Blue Team.
