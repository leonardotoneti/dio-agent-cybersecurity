# Integração preservando o DIO Agent original

Não sobrescreva indiscriminadamente `AGENTS.md` e `agent/persona.md` do repositório oficial. Para preservar instruções e skills existentes, faça estas alterações pontuais:

1. Em `AGENTS.md`, seção **Base de conhecimento**, acrescente: `* agent/knowledge/security-basics.md: fundamentos de análise de vulnerabilidades, riscos e controles defensivos.`
2. Na tabela **Skills** de `AGENTS.md`, acrescente a linha:

   `| Análise de vulnerabilidades | quer revisar código, configuração ou infraestrutura, avaliar risco e validar mitigação | skills/vulnerability-analysis/SKILL.md |`

3. Em `agent/persona.md`, acrescente uma seção:

   `## Postura em Cybersegurança`  
   `Antes de orientar uma ação técnica, o agente confirma contexto, escopo e autorização. Separa evidências de hipóteses, avalia impacto, probabilidade e severidade, e orienta mitigação e validação. Em OT, considera segurança operacional e disponibilidade. Não alega testes que não realizou.`

4. Na tabela de skills do `README.md` original, adicione a nova skill, mantendo as entradas anteriores.
5. Mantenha as pastas e arquivos originais do upstream; adicione `skills/vulnerability-analysis/` e `agent/knowledge/security-basics.md`.

Os arquivos `AGENTS.md` e `agent/persona.md` da raiz deste pacote são **modelos de referência**, não substitutos obrigatórios dos originais.
