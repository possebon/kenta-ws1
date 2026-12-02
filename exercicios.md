# WS1 — Exercícios do participante

**Workshop 1 · Fundamentos: Secure SDLC e OWASP** · Hands-on de 37 minutos, em duplas.

> Tudo roda na sua máquina, em container. Nada aqui toca ambiente da Kenta.
> Estas técnicas só são permitidas no laboratório. Usar em sistema real sem autorização é crime (Lei 12.737/2012).

---

## Passo 1 — Subir o Juice Shop (3 min)

O OWASP Juice Shop é uma loja online vulnerável de propósito, feita para treino.

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

1. Abra **http://localhost:3000** e feche o aviso de boas-vindas.
2. Em outra aba, abra **http://localhost:3000/#/score-board**. É o placar: cada desafio resolvido fica verde.

---

## Passo 2 — Três falhas (20 min)

Para cada falha, preencha a ficha (`ficha-falhas.md`) antes de ir para a próxima. Salve a ficha com o nome `dupla-<N>.md`, com o número da sua dupla. Você entrega esse arquivo no fim do workshop (veja **Entrega da ficha**).

### Desafio 1 — Entrar como administrador sem saber a senha (~6 min)

- **Onde:** tela de login (Account → Login).
- **Pista:** o que você digita no e-mail vira parte de uma consulta SQL no servidor. Em SQL, `--` transforma o resto da linha em comentário.
- **Pronto quando:** você está logado como `admin@juice-sh.op`.

### Desafio 2 — Fazer o navegador executar um `alert()` (~6 min)

- **Onde:** a lupa de busca, no topo.
- **Pista:** o termo buscado aparece na página de resultados. Teste uma tag HTML simples, como `<b>teste</b>`. Depois tente um `<iframe>` com `src` apontando para `javascript:`.
- **Pronto quando:** aparece uma caixa de alerta do navegador.

### Desafio 3 — Ver o carrinho de outro usuário (~6 min)

- **Onde:** logado, abra o carrinho (Your Basket).
- **Pista:** abra o DevTools (F12) → aba **Application** → **Session Storage**. Que valor identifica o seu carrinho?
- **Pronto quando:** você vê itens que não colocou no carrinho.

---

## Passo 3 — Ferramenta x olho humano (12 min)

O arquivo `legado/RelatorioLegado.cs`, no repositório sandbox, tem **7 falhas de segurança**.

```bash
git clone https://github.com/possebon/kenta-seguranca-sandbox.git
cd kenta-seguranca-sandbox
docker run --rm -v "$PWD:/src" semgrep/semgrep \
  semgrep scan --config p/default --metrics=off /src/legado
```

Semgrep é uma ferramenta de **SAST** (Static Application Security Testing): ela analisa o código sem executá-lo.

Responda em dupla:

1. Quantas falhas o Semgrep encontrou? Quais?
2. Leia o arquivo inteiro. Encontre as outras falhas **sem a ferramenta**.
3. Para cada falha, qual categoria do OWASP Top 10:2025?
4. Por que você acha que a ferramenta não encontrou as outras?

| # | Linha | Falha | Categoria Top 10:2025 | Semgrep achou? |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |

---

## Entrega da ficha (até o fim do dia)

Só uma pessoa da dupla faz a entrega. Troque `<N>` pelo número da dupla.

```bash
cd kenta-seguranca-sandbox
git switch main && git pull
git switch -c dupla-<N>/ws1-ficha
mkdir -p entregas/ws1
cp <caminho-da-sua-ficha> entregas/ws1/dupla-<N>.md
git add entregas
git commit -m "docs: ficha do WS1 da dupla <N>"
git push -u origin dupla-<N>/ws1-ficha
```

Depois, no GitHub, abra um Pull Request de `dupla-<N>/ws1-ficha` para `main`. O facilitador comenta no próprio PR.

O repositório do sandbox é privado. Por isso a ficha vai para lá: ela descreve como a Kenta detectaria cada ataque.

---

## Referência rápida — OWASP Top 10:2025

| # | Categoria |
|---|---|
| A01 | Broken Access Control |
| A02 | Security Misconfiguration |
| A03 | Software Supply Chain Failures |
| A04 | Cryptographic Failures |
| A05 | Injection |
| A06 | Insecure Design |
| A07 | Authentication Failures |
| A08 | Software or Data Integrity Failures |
| A09 | Logging & Alerting Failures |
| A10 | Mishandling of Exceptional Conditions |
