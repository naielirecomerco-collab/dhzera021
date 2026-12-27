# Flycode permanente (GitHub Actions + Tailscale)

Resumo do que mantem o PC vivo depois do corte de 6h do runner:

- `.github/workflows/main.yml` (repo publico `dhzera021`):
  - `concurrency: rdp-chain` cancela o job antigo quando o novo comeca.
  - a cada ~5h40m o proprio job chama a API `workflow_dispatch` usando o secret
    `GH_PAT` para iniciar o proximo job (sem depender de schedule do GitHub).
  - etapa final `if: failure()` : se qualquer passo falhar, dispara um substituto
    na hora (sem esperar cron/watchdog).
- `.github/workflows/autoheal.yml`: gatilho por evento `workflow_run` (RDP
  `completed`). Sempre que um job RDP termina por falha, cancelamento ou corte de
  6h, confere se nao ha outro run ativo/enfileirado e dispara um novo `main.yml`.
  E a rede de seguranca principal porque nao depende do cron do GitHub; tem ainda
  um `schedule` a cada 10 min como reserva e backoff apos 3 falhas rapidas.
- `.github/workflows/watchdog.yml`: reserva adicional; a cada 5 min verifica se
  existe run ativo do `main.yml`; se nao existir, dispara um.
- `.github/workflows/selftest.yml`: teste manual do bootstrap/setup sem Tailscale
  (`SELFTEST=1`) em uma VM separada, sem tocar na maquina em producao.
- `persist/bootstrap.ps1` (roda como runneradmin no inicio do job):
  - cria o usuario `Skyro` com a senha fixa do secret `RDP_PASSWORD`;
  - habilita RDP e firewall (3389, 8778), desliga suspensao;
  - clona o repo privado `Rinzler021` e restaura workspace/config/Tailscale/instaladores;
  - reescreve o state do Tailscale para o SID do runneradmin atual (mantem NodeID,
    machinekey e o IP 100.77.1.41), instala WARP e restaura a config;
  - registra a task `FlycodeFirstLogon` (Skyro) e publica `state/current.txt`.
- `persist/setup_user.ps1` (roda como Skyro no primeiro logon da VM):
  - copia workspace, configs, sessoes e perfis de apps;
  - instala OpenCode, OpenCode Infinite Rune, Discord e Visual Studio Code silenciosamente;
  - extrai o backup offline completo das extensoes do VS Code (`persist-vscode`) e
    importa o Kali Linux no WSL a partir da release `persist-kali` (rootfs completo
    descompactado com todas as ferramentas);
  - autentica `gh`, restaura CLI do Rune, sobe os servicos do Flycode e o keepalive.
- `persist/export-kali.ps1`: agendado para ~5h20 de cada job como Skyro; exporta o
  Kali Linux do WSL, comprime com `zstd` e atualiza `kali-rootfs.tar.zst` na release
  `persist-kali` antes do handoff para o proximo runner.
- `persist/sync-private.ps1` (loop de 2 min no runner):
  - espelha o workspace, config OpenCode e state do Tailscale no repo privado;
  - a cada 4 min gera snapshots SQLite (OpenCode + Rune) e um zip dos perfis de
    apps (inclui perfil do VS Code) nas releases `state-db` / `persist-userdata` do
    repo privado.

## Onde ver o estado atual

- Repo privado `naielirecomerco-collab/Rinzler021`: `state/current.txt` (IP, usuario,
  senha, run atual), `work/Default Project`, `state/tailscale/server-state.conf`.
- Releases do repo privado: `state-db` (bancos), `persist-userdata` (perfis de apps),
  `persist-assets` (instaladores), `persist-kali` (rootfs Kali WSL em zstd),
  `persist-vscode` (extensoes do VS Code offline).

## Secrets necessarios no repo `dhzera021`

- `GH_PAT`: token com escopo `repo` (dispara workflows, clona o repo privado
  `Rinzler021`, baixa releases e publica o state). Sem ele o handoff e o
  AutoHeal nao funcionam.
- `RDP_PASSWORD`: senha fixa do usuario `Skyro` (a mesma restaurada a cada boot).
- `TAILSCALE_AUTH_KEY` (opcional): fallback usado apenas se o state persistente do
  Tailscale em `Rinzler021/state/tailscale/server-state.conf` nao conectar.

## Acesso

- RDP: `100.77.1.41:3389` (Tailscale), usuario `Skyro`.
- Se o RDP cair perto do handoff, aguardar ~2-4 min: o proximo job sobe sozinho e
  restaura o mesmo IP/senha. Nao e preciso rodar workflow manualmente.
- Se o job atual for cancelado, falhar ou bater o limite de 6h do runner, o
  `AutoHeal` dispara um novo `main.yml` automaticamente e a maquina volta com o
  ultimo snapshot (workspace + perfis + bancos) restaurado do repo privado.
