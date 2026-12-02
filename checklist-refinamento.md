# Checklist de segurança para refinamento de história

**Entregável do WS1.** Colar no template de história (ou no Definition of Ready) da Kenta.

Tempo esperado: 2 a 5 minutos por história. Se uma resposta preocupar, faça o threat modeling de 4 perguntas.

---

## As 5 perguntas

- [ ] **1. Quem pode usar esta funcionalidade? E quem NÃO pode?**
  Escreva no critério de aceite: "usuário do cliente A não acessa dados do cliente B".

- [ ] **2. Que dado do usuário entra aqui, e onde ele vai parar?**
  SQL, HTML, nome de arquivo, comando, log, outra API. Cada destino tem a sua forma de injeção.

- [ ] **3. Tem dado pessoal ou sensível envolvido?**
  CPF, nome, endereço, gravação de audiência, dado de processo. Se sim: precisa de todo esse dado? Quem vê? Por quanto tempo guardamos? (LGPD)

- [ ] **4. O que acontece se alguém chamar isto mil vezes por minuto?**
  Login, reset de senha, exportação, envio de e-mail, chamada paga a terceiro. Precisa de limite?

- [ ] **5. Como vamos saber se alguém abusar disso?**
  Que evento entra no log? Que alerta dispara? (WS6 aprofunda.)

---

## Threat modeling de 4 perguntas

Use quando alguma resposta acima preocupar, ou em toda funcionalidade nova de autenticação, pagamento, exportação ou dado pessoal.

1. **O que estamos construindo?** Desenhe o fluxo em 3 a 5 caixas.
2. **O que pode dar errado?** Uma linha por ameaça.
3. **O que vamos fazer a respeito?** Cada ameaça vira critério de aceite ou tarefa.
4. **Fizemos um bom trabalho?** Revisar no code review e no teste.

---

## Exemplo preenchido — "Exportar relatório de audiências em PDF"

| Pergunta | Resposta |
|---|---|
| Quem pode | Usuário do cliente, só das audiências do próprio cliente |
| Dado de entrada | Filtros de data e vara → viram consulta SQL (parametrizar) |
| Dado sensível | Nome das partes e número do processo → não incluir CPF no PDF |
| Mil vezes por minuto | Exportação pesada → limite de 10 por minuto por usuário, máximo de 5.000 linhas |
| Como saber | Log de exportação com usuário, cliente e quantidade de linhas |

**Critérios de aceite gerados:**

- Usuário do cliente A recebe 404 ao exportar audiência do cliente B (teste automatizado).
- Exportação acima de 5.000 linhas retorna erro com mensagem clara.
- Cada exportação gera um evento de log `relatorio.exportado`.
