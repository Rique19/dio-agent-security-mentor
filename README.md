# dio-agent-security-mentor

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent)
em cibersegurança: um mentor que analisa vulnerabilidades perguntando o
contexto antes de agir. Nenhum modelo foi treinado; o comportamento vem só dos
arquivos Markdown.

## Especialização e por quê
O agente conduz a análise como um profissional de segurança: entende o
contexto, avalia impacto, probabilidade e severidade e orienta a correção.
[Escreva 2 ou 3 frases: por que você escolheu segurança e por que perguntar
antes de agir importa.]

## Arquivos criados ou alterados
| Arquivo | O que é |
|---------|---------|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro que o agente segue |
| `skills/vulnerability-analysis/README.md` | Explicação da skill para pessoas |
| `agent/knowledge/security-basics.md` | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas |
| `agent/persona.md` | Seção "Em temas de segurança" |
| `AGENTS.md` | Linha na tabela de skills e na base de conhecimento |
| `agent/app_vulneravel.py` | Login de laboratório com SQL Injection (usado no teste) |
| `agent/app.py` | Versão corrigida com consulta parametrizada |

## Como rodar
1. Instale o Hermes: https://hermes-agent.nousresearch.com/docs
2. Clone este repositório (ou baixe o ZIP e extraia).
3. Abra o terminal **na pasta do projeto** e rode `hermes`.
4. Peça, por exemplo: "Analise o agent/app_vulneravel.py".

## Melhoria escolhida: relatório em formato fixo
Toda análise termina no mesmo relatório (ativo, vulnerabilidade, contexto,
tabela de impacto, probabilidade e severidade, CIA, MITRE, correção e como
validar), para comparar casos. O modelo está no final do `SKILL.md`.

## Evidências
### 1. Skill reconhecida (antes e depois)
![Antes](prints/01-skills-antes.png)
![Depois](prints/02-skills-depois.png)

### 2. Pergunta de contexto antes de agir
![Contexto](prints/03-pergunta-contexto.png)

### 3. Detecção do SQL Injection
![Analise](prints/04-analise-app.png)

### 4. Relatório em formato fixo
![Relatorio](prints/05-relatorio-tabela.png)

### 5. Correção validada
![Validacao](prints/06-validacao.png)

### 6. Cenário: servidor Ubuntu de laboratório
![Servidor 1](prints/07-servidor-contexto.png)
![Servidor 2](prints/08-servidor-comandos.png)

## Aviso
Todos os testes usam apenas código e servidores de laboratório próprios.