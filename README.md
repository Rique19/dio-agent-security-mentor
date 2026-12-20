# dio-agent-security-mentor

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent)
em cibersegurança: um mentor que analisa vulnerabilidades **perguntando o
contexto antes de agir**. Nenhum modelo foi treinado. Todo o comportamento vem
de arquivos Markdown (uma skill, um arquivo de conhecimento e ajustes na
persona e no `AGENTS.md`).

## Especialização e por quê

Dei ao agente a habilidade de conduzir uma análise de vulnerabilidade como um
profissional de segurança: entender o contexto, avaliar impacto, probabilidade
e severidade, relacionar a falha com a tríade CIA e com o MITRE ATT&CK, e
orientar a correção e a validação.

Escolhi segurança porque o mesmo código ou servidor pode ter riscos muito
diferentes dependendo do contexto (laboratório ou produção, exposto ou não, com
dados reais ou de teste). Um agente que responde direto, sem perguntar, dá
respostas genéricas e até perigosas. Por isso o foco da skill é **perguntar
primeiro**, só atuar em código e servidores do próprio estudante e priorizar a
mitigação, sem entregar exploits prontos.

## Arquivos criados ou alterados

| Arquivo | O que é |
|---------|---------|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro que o agente segue (contexto, risco, correção, validação e relatório) |
| `skills/vulnerability-analysis/README.md` | Explicação da skill para pessoas |
| `agent/knowledge/security-basics.md` | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas |
| `agent/persona.md` | Seção "Em temas de segurança" (mentor que pergunta antes de agir) |
| `AGENTS.md` | Linha na tabela de skills e na base de conhecimento |
| `agent/app_vulneravel.py` | Login de laboratório com SQL Injection, usado no teste |
| `agent/app.py` | Versão corrigida, com consulta parametrizada |
| `prints/` | Evidências dos testes |

## Como rodar

1. Instale o Hermes pela documentação oficial: https://hermes-agent.nousresearch.com/docs
2. Clone este repositório (`git clone https://github.com/Rique19/dio-agent-security-mentor.git`) ou baixe o ZIP e extraia.
3. Abra o terminal **na pasta do projeto** (a que contém o `AGENTS.md`) e rode:

```
hermes
```

4. Peça, por exemplo:
   - `Analise o agent/app_vulneravel.py`
   - `Tenho um servidor Ubuntu de laboratório exposto na internet. O que devo verificar?`

Importante: rode o `hermes` na pasta do projeto. Em outro lugar, ele não
encontra os arquivos do agente.

## Melhoria escolhida: relatório em formato fixo

Toda análise termina no mesmo relatório: ativo, vulnerabilidade, contexto,
tabela com impacto, probabilidade e severidade (Baixa, Média, Alta ou
Crítica), tríade CIA, técnica do MITRE ATT&CK, correção recomendada e como
validar. Assim é possível comparar casos diferentes. O modelo do relatório
está no final do `skills/vulnerability-analysis/SKILL.md`.

## Evidências

### 1. Skill reconhecida (antes e depois)
Antes, com as 6 skills originais:

![Antes](prints/image5.png)

Depois, com "Análise de vulnerabilidades" na lista:

![Depois](prints/image7.png)

### 2. Código de teste
Versão vulnerável (f-string no SQL):

![app vulneravel](prints/image3.png)

Versão corrigida (consulta parametrizada):

![app corrigido](prints/image4.png)

### 3. Sem a skill: o agente vai direto e reescreve o código
Teste feito antes de registrar a skill no `AGENTS.md`. O agente encontrou a
falha, mas já alterou o arquivo sem perguntar nada:

![Sem skill](prints/image6.png)

### 4. Com a skill: o agente pergunta o contexto antes de agir
![Contexto](prints/image8.png)

### 5. Detecção do SQL Injection (CWE-89, T1190)
![Analise](prints/image9.png)

### 6. Arquivos da skill
![SKILL.md](prints/image.png)
![README da skill](prints/image2.png)

### 7. Melhoria: relatório em formato fixo
Relatório com tabela de impacto, probabilidade e severidade, tríade CIA e
MITRE ATT&CK:

![Relatorio](prints/relatorio-tabela.png)

### 8. Correção validada
Nova análise do `app.py` com a consulta parametrizada:

![Validacao](prints/validacao.png)

### 9. Cenário: servidor Ubuntu de laboratório
O agente pergunta o contexto antes de sugerir comandos:

![Servidor contexto](prints/servidor-contexto.png)

Depois, comandos defensivos ajustados ao cenário:

![Servidor comandos](prints/servidor-comandos.png)

## Aviso

Todos os testes usam apenas código e servidores de laboratório próprios. O
`app_vulneravel.py` é vulnerável de propósito e serve só para estudo.