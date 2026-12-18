# DIO Agent Cybersecurity: especialização documental de AppSec

**Autor:** Leonardo César Toneti Teixeira  
**Modalidade:** implementação de arquivos Markdown, **sem execução de testes**  
**Origem:** [DIO Agent](https://github.com/digitalinnovationone/dio-agent)

## Objetivo
Especializar o DIO Agent para orientar uma análise defensiva de vulnerabilidades, perguntando contexto antes de agir e organizando a resposta em **impacto, probabilidade, severidade, mitigação e validação**. A melhoria escolhida é o **formato padronizado de avaliação de risco**, com atenção adicional a ambientes IT/OT.


Integração com o DIO Agent Original
Este projeto foi desenvolvido a partir do repositório oficial DIO Agent, disponibilizado pela Digital Innovation One (DIO).
A proposta consiste em especializar o agente para atuar como mentor educacional de Cybersegurança, preservando suas funcionalidades originais e acrescentando uma nova habilidade de análise de vulnerabilidades.
Habilidades integradas
Foram incorporadas as seis skills originais:

1. study-plan: planejamento de estudos.
2. unblock-challenge: orientação para resolução de desafios.
3. explain-concept: explicação de conceitos técnicos.
4. web-search: pesquisa de informações na internet.
5. portfolio-review: revisão de portfólio profissional.
6. ai-builder-path: orientação sobre a carreira AI Builder.
Além dessas habilidades, foi desenvolvida a nova skill:
vulnerability-analysis: Análise de Vulnerabilidades
Essa especialização orienta o agente a:

- Solicitar informações sobre o ambiente antes de recomendar ações.
- Identificar vulnerabilidades em códigos e configurações.
- Avaliar impacto, probabilidade e severidade.
- Relacionar vulnerabilidades a referências como CWE, OWASP e MITRE ATT&CK.
- Recomendar medidas de mitigação.
- Orientar a validação das correções.
- Considerar riscos específicos de ambientes industriais IT/OT.
Arquitetura da especialização
A integração utiliza três componentes principais:
1. Skill de Cybersegurança
O arquivo skills/vulnerability-analysis/SKILL.md estabelece o processo de análise e as regras defensivas.
2. Base de conhecimento
O arquivo agent/knowledge/security-basics.md reúne conceitos fundamentais sobre vulnerabilidades, ameaças, riscos, SQL Injection e boas práticas de segurança.
3. Persona e instruções do agente
Os arquivos agent/persona.md e AGENTS.md foram adaptados para incorporar a especialização e orientar a utilização da nova habilidade.
Diferencial do projeto
A principal melhoria implementada é a padronização da avaliação de riscos, considerando impacto, probabilidade, severidade, evidências, recomendações e critérios de validação.
Também foi incorporada uma perspectiva de Cybersegurança industrial, considerando disponibilidade e segurança operacional em ambientes IT/OT.
Estado da implementação
A integração documental dos arquivos foi realizada e publicada neste repositório.
A execução do agente no Hermes e a validação funcional das habilidades não foram realizadas. Os cenários apresentados representam um plano de testes futuros, não resultados experimentais.

## Arquivos criados e modificados
| Caminho | Ação | Finalidade |
| --- | --- | --- |
| `skills/vulnerability-analysis/SKILL.md` | Criado | Roteiro de análise e regras defensivas |
| `skills/vulnerability-analysis/README.md` | Criado | Explicação para estudantes |
| `skills/vulnerability-analysis/agents/ui_metadata.yaml` | Criado | Metadados opcionais de interface |
| `agent/knowledge/security-basics.md` | Criado | Fundamentos CIA, risco e SQLi |
| `agent/persona.md` | Alterado (versão de referência) | Postura de mentor AppSec |
| `AGENTS.md` | Alterado (versão de referência) | Registro da skill e instruções |
| `docs/cenarios-de-validacao.md` | Criado | Plano de testes **não executados** |

## Aplicação ao repositório base

A especialização de Cybersegurança foi integrada à estrutura original do DIO Agent, preservando suas seis habilidades existentes e acrescentando a skill vulnerability-analysis.
Também foram incorporados os arquivos de conhecimento da plataforma DIO e mantidos os documentos necessários à configuração do agente.
As adaptações realizadas nos arquivos AGENTS.md e agent/persona.md permitem documentar a nova especialização, enquanto agent/knowledge/security-basics.md fornece os fundamentos técnicos necessários às análises.
A integração estrutural foi concluída. A compatibilidade e o funcionamento no harness permanecem pendentes de validação prática.


### Preparação
1. Baixe o [repositório original](https://github.com/digitalinnovationone/dio-agent) pelo botão **Code > Download ZIP** ou faça clone com Git.
2. Copie `skills/vulnerability-analysis/` e `agent/knowledge/security-basics.md` para o projeto original.
3. Edite `agent/persona.md` e `AGENTS.md` conforme `docs/integracao-com-base.md`.
4. Abra a **pasta raiz do projeto**, contendo `AGENTS.md`, no VS Code.
5. Instale o harness pela [documentação oficial do Hermes](https://hermes-agent.nousresearch.com/docs) ou use outro harness compatível com AGENTS.md.
6. Abra um terminal **na pasta raiz do projeto** e inicie o Hermes conforme a documentação da versão instalada. Verifique se ele carregou a skill.

## Demonstração planejada, não executada
- Analisar um `app.py` de laboratório que usa concatenação insegura em consulta SQL.
- Identificar a causa da SQL Injection (CWE-89), avaliar risco e orientar a parametrização.
- Reavaliar a versão corrigida, com testes positivos e negativos de autenticação.
- Apresentar cenário de servidor Ubuntu de laboratório exposto e verificar se o agente pede contexto antes de comandos.
- Para MITRE ATT&CK, pedir mapeamento apenas se a técnica for aplicável e justificada; **CWE-89 não é uma técnica ATT&CK**.

Detalhes e critérios de aceite: [`docs/cenarios-de-validacao.md`](docs/cenarios-de-validacao.md).

## Evidências e limitações
**Não foram instalados Hermes, executados scripts, realizadas varreduras, nem produzidos prints de execução.** A presença de uma skill no repositório não comprova que o harness a reconheceu. A validação funcional permanece pendente. Não apresentar os cenários planejados como testes concluídos.

## Segurança e ética
Usar somente código e sistemas próprios ou autorizados. Não incluir credenciais, dados reais ou ataques contra terceiros. Para ambientes OT, avaliar disponibilidade e segurança operacional antes de qualquer teste.

## Referências
- [DIO Agent original](https://github.com/digitalinnovationone/dio-agent)
- [OWASP: SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [MITRE CWE-89](https://cwe.mitre.org/data/definitions/89.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Python sqlite3](https://docs.python.org/3/library/sqlite3.html)
- [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final)

## Entrega
Publicar a especialização em repositório público próprio e enviar o **link do repositório**. Esta versão cobre os arquivos de configuração e a documentação, mas **não atende à parte de evidências de execução** solicitada pelo desafio.


Nova Skill: Análise de Vulnerabilidades (Vulnerability Analysis)
A skill Vulnerability Analysis foi desenvolvida para especializar o DIO Agent na análise defensiva de vulnerabilidades de segurança da informação.
Seu objetivo é orientar estudantes e profissionais na identificação, avaliação e mitigação de riscos, utilizando uma abordagem estruturada e educacional.
Principais funcionalidades

- Análise de vulnerabilidades: identificação de possíveis falhas em códigos, configurações e infraestrutura.
- Avaliação de riscos: classificação de impacto, probabilidade e severidade.
- Segurança de aplicações (AppSec): identificação de vulnerabilidades como SQL Injection.
- Referências técnicas: utilização de conceitos do OWASP, CWE e MITRE ATT&CK.
- Mitigação: recomendações para correção de vulnerabilidades.
- Validação: orientação para verificar a eficácia das correções.
- Segurança industrial: consideração de riscos específicos de ambientes IT/OT.
Metodologia
A skill orienta o agente a seguir sete etapas:

1. Compreender o contexto e confirmar a autorização.
2. Identificar evidências e informações disponíveis.
3. Reconhecer possíveis vulnerabilidades.
4. Avaliar impacto, probabilidade e severidade.
5. Recomendar medidas de mitigação.
6. Propor procedimentos de validação.
7. Consolidar os aprendizados.
Arquivos relacionados

- skills/vulnerability-analysis/SKILL.md
- skills/vulnerability-analysis/README.md
- agent/knowledge/security-basics.md
- agent/persona.md
- AGENTS.md
Diferencial
A especialização incorpora uma abordagem de Cybersegurança industrial, considerando disponibilidade, continuidade operacional e proteção de sistemas de automação.
Status: implementação documental concluída. Testes funcionais com o agente ainda não executados

