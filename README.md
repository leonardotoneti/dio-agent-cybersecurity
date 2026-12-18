# DIO Agent Cybersecurity: especialização documental de AppSec

**Autor:** Leonardo César Toneti Teixeira  
**Modalidade:** implementação de arquivos Markdown, **sem execução de testes**  
**Origem:** [DIO Agent](https://github.com/digitalinnovationone/dio-agent)

## Objetivo
Especializar o DIO Agent para orientar uma análise defensiva de vulnerabilidades, perguntando contexto antes de agir e organizando a resposta em **impacto, probabilidade, severidade, mitigação e validação**. A melhoria escolhida é o **formato padronizado de avaliação de risco**, com atenção adicional a ambientes IT/OT.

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
Este pacote é uma **camada de especialização**; não inclui os arquivos originais do DIO Agent. Para manter as outras skills e conhecimentos, obtenha primeiro o repositório base e copie os arquivos deste pacote para os caminhos correspondentes. **Atenção:** os arquivos `AGENTS.md` e `agent/persona.md` deste pacote são versões adaptadas de referência. Para preservar integralmente as regras do upstream, prefira incorporar apenas a linha de skill e o parágrafo de persona descritos em `docs/integracao-com-base.md`, em vez de substituir os arquivos inteiros.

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
