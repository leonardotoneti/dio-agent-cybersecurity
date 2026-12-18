# Fundamentos de segurança para análise de vulnerabilidades

- **Ativo:** sistema, informação ou processo que tem valor e precisa de proteção.
- **Vulnerabilidade:** fraqueza que pode ser explorada para causar impacto.
- **Ameaça:** agente, evento ou condição capaz de explorar uma fraqueza.
- **Risco:** combinação de probabilidade e impacto em um cenário definido, considerando controles existentes.
- **CIA:** confidencialidade (acesso apenas autorizado), integridade (dados corretos e protegidos contra alteração indevida), disponibilidade (acesso e operação quando necessários).
- **Probabilidade:** estimativa qualitativa considerando exposição, facilidade de abuso, pré-requisitos e controles; nunca deduzir apenas do nome da falha.
- **Severidade:** avaliação contextual do impacto e probabilidade; não confundir com CVSS, que requer métricas específicas.
- **CWE:** categoria de fraqueza; **CVE:** identificador de vulnerabilidade divulgada; **MITRE ATT&CK:** técnicas observadas em comportamentos adversários; **OWASP:** guias e categorias de riscos de aplicações.

## SQL Injection (SQLi)
Acontece quando entrada não confiável é incorporada à estrutura de uma consulta SQL, permitindo alterar sua interpretação. Em aplicações Python com SQLite, consultas parametrizadas (`?` e tupla de parâmetros) separam comandos de valores. Também aplicar privilégio mínimo e testes de autenticação com entradas inválidas. Evitar registrar senhas em texto puro; para sistemas reais usar autenticação apropriada e hashes de senha com algoritmos próprios para esse fim.

## Boas práticas
Inventário, atualização, MFA, privilégio mínimo, revisão de código, parametrização, gestão de segredos, backup restaurável, logging e resposta a incidentes. Em OT, planejar mudanças considerando segurança física e continuidade de operação; usar segmentação e referências como IEC 62443 e NIST SP 800-82.

## Fontes de estudo
- https://owasp.org/www-community/attacks/SQL_Injection
- https://cwe.mitre.org/data/definitions/89.html
- https://attack.mitre.org/
- https://docs.python.org/3/library/sqlite3.html
- https://csrc.nist.gov/pubs/sp/800/82/r3/final
