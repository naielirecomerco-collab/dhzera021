# dhzera021 — PC permanente na nuvem (GitHub Actions + Tailscale + RDP)

Este repo mantem uma maquina Windows na nuvem sempre acessivel por RDP pela
Tailscale (`100.77.1.41:3389`, usuario `Skyro`). O estado (workspace, configs,
perfis de apps e bancos de sessoes) fica no repo privado
[`naielirecomerco-collab/Rinzler021`](https://github.com/naielirecomerco-collab/Rinzler021).

## Como a permanencia funciona

| Camada | Arquivo | O que faz |
|---|---|---|
| Handoff | `.github/workflows/main.yml` | A cada ~5h40m o proprio job dispara o proximo via `workflow_dispatch` (secret `GH_PAT`). `concurrency: rdp-chain` cancela o job antigo quando o novo sobe. |
| AutoHeal | `.github/workflows/autoheal.yml` | `workflow_run` (RDP `completed`): se um job termina por falha, cancelamento ou corte de 6h, dispara um novo `main.yml` na hora, sem depender do cron. `schedule` a cada 10 min como reserva e backoff apos 3 falhas rapidas. |
| Falha no job | `.github/workflows/main.yml` (etapa `Auto-restart em caso de falha`) | `if: failure()`: qualquer passo que falhe dispara um substituto antes de encerrar. |
| Watchdog | `.github/workflows/watchdog.yml` | Reserva: a cada 5 min confere se existe run ativo do `main.yml`; se nao existir, dispara. |
| Boot | `persist/bootstrap.ps1` | Cria/atualiza o usuario `Skyro` com a senha do secret `RDP_PASSWORD`, habilita RDP/firewall, clona o `Rinzler021`, restaura Tailscale (mesma identidade/IP), baixa instaladores e delega o perfil do usuario. |
| Perfil | `persist/setup_user.ps1` | Task `FlycodeFirstLogon` (como `Skyro`): materializa workspace, configs, apps, VS Code, Kali WSL, `gh`, servicos e keepalive. |
| Snapshot | `persist/sync-private.ps1` | Loop de 2 min: espelha workspace/config/state no `Rinzler021` e a cada 4 min publica bancos SQLite (`state-db`) e perfis de apps (`persist-userdata`). Roda tambem antes do handoff. |
| Kali | `persist/export-kali.ps1` | Exporta o Kali WSL para a release `persist-kali` antes do handoff. |
| Teste | `.github/workflows/selftest.yml` | Execucao manual em VM separada (`SELFTEST=1`, sem mexer no Tailscale de producao). |

## Secrets do repo

- `GH_PAT` — token com escopo `repo` (dispara workflows, clona `Rinzler021`, baixa/publica releases e grava `state/current.txt`). **Obrigatorio.**
- `RDP_PASSWORD` — senha fixa do usuario `Skyro`. **Obrigatorio.**
- `TAILSCALE_AUTH_KEY` — opcional; usado so como fallback se o state persistente do Tailscale nao conectar.

## Fluxo de recuperacao (o que acontece se cair)

1. Job atual e cancelado, falha ou bate 6h do GitHub-hosted runner.
2. `AutoHeal` recebe `workflow_run: completed`, confirma que nao ha run ativo/enfileirado e dispara `main.yml`.
3. O novo runner roda `bootstrap.ps1`, restaura workspace + Tailscale no mesmo IP + perfis/bancos e registra a task do `Skyro`.
4. `setup_user.ps1` sobe apps e servicos; o loop de sync recomeca.
5. Em ~2-4 min o RDP volta em `100.77.1.41:3389` com usuario `Skyro` e a senha do secret `RDP_PASSWORD`.

O PC local nao e afetado: tudo roda isolado em runners do GitHub Actions.

## Disparo manual

```powershell
gh workflow run main.yml -R naielirecomerco-collab/dhzera021
gh run list -R naielirecomerco-collab/dhzera021 -L 5
```

Detalhes completos em [`persist/README-PERSIST.md`](persist/README-PERSIST.md).
