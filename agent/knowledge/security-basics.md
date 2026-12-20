# Fundamentos de segurança

Conceitos básicos para a skill `vulnerability-analysis`. Explique cada um
em linguagem simples, com exemplos.

## Vulnerabilidade, ameaça e risco
- **Vulnerabilidade:** uma fraqueza em um sistema, código ou configuração.
  Exemplo: uma consulta SQL montada juntando o texto digitado pela pessoa.
- **Ameaça:** algo ou alguém que pode explorar a fraqueza. Exemplo: uma
  pessoa mal-intencionada, ou um erro humano.
- **Risco:** a chance de a ameaça explorar a vulnerabilidade, combinada com o
  estrago que isso causaria. Sem vulnerabilidade ou sem ameaça, o risco cai.

Analogia: uma janela sem trava é a vulnerabilidade, um ladrão é a ameaça, e a
possibilidade de ele entrar e levar algo é o risco.

## Tríade CIA
- **Confidencialidade:** só quem deve ver os dados vê.
- **Integridade:** os dados não são alterados sem autorização.
- **Disponibilidade:** o sistema funciona quando precisa.

Ao analisar uma falha, pergunte qual desses três pilares ela afeta.

## Avaliando o risco
- **Impacto:** o que se perde se a falha for explorada.
- **Probabilidade:** quão fácil e provável é a exploração naquele cenário.
- **Severidade:** a combinação dos dois (Baixa, Média, Alta, Crítica).
O mesmo código pode ter severidade diferente em laboratório e em produção.

## Boas práticas
- **Consultas parametrizadas:** nunca monte SQL juntando texto digitado.
- **Validação de entrada:** trate tudo que vem do usuário como não confiável.
- **Senhas com hash:** use Argon2, bcrypt ou scrypt, nunca texto puro.
- **Menor privilégio:** dê a cada conta só as permissões de que precisa.
- **Atualizações:** mantenha sistemas e dependências em dia.
- **Logs e monitoramento:** registre eventos importantes para detectar abusos.
- **Reduzir a exposição:** deixe acessível pela internet só o necessário.

## Referências úteis
- MITRE ATT&CK: catálogo de técnicas de ataque (por exemplo, T1190).
- CWE: catálogo de tipos de falha (por exemplo, CWE-89, SQL Injection).
- OWASP Top 10: as falhas mais comuns em aplicações web.