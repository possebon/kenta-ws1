# Pré-requisitos — Trilha de Segurança (WS1 e WS2)

Leva cerca de 20 minutos.

Se algum passo falhar, avise no canal do workshop **antes** do encontro.

---

## 1. Instalar

| Ferramenta | Versão | Conferir com |
|---|---|---|
| Docker Desktop | qualquer versão recente | `docker --version` |
| Git | 2.40 ou superior | `git --version` |
| .NET SDK | 10 | `dotnet --list-sdks` (deve aparecer `10.0.x`) |
| VS Code | recente, com extensão **C# Dev Kit** | — |
| Navegador | Chrome ou Edge | — |

## 2. Baixar as imagens do laboratório

Faça isso **antes** do encontro: a rede da sala pode ser lenta.

```bash
docker pull bkimminich/juice-shop
docker pull semgrep/semgrep
```

## 3. Testar

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

Abra http://localhost:3000. Se a loja aparecer, está tudo certo. Pare com `Ctrl+C`.

## 4. GitHub

- [ ] Ter uma conta no GitHub com **MFA ativado**.
- [ ] Enviar o seu usuário do GitHub ao facilitador.
- [ ] Aceitar o convite para o repositório `kenta-seguranca-sandbox`.
- [ ] Conseguir clonar: `git clone https://github.com/possebon/kenta-seguranca-sandbox.git`

## 5. No dia

- Notebook carregado e com o Docker Desktop **aberto**.
- Remoto: câmera ligada e compartilhamento de tela liberado.
