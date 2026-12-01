# Arena Launcher — referência de APIs

## Visão geral

O app tem três camadas de API:

| Camada | Quem chama | Onde fica | Quantidade |
|---|---|---|---|
| **Ponte IPC `window.arenaAPI`** | renderer → processo principal | [preload.js](../electron/preload.js) expõe; handlers em [main.js](../electron/main.js) e [recomps.js](../electron/recomps.js) | 123 métodos `invoke`, 19 eventos `on` |
| **Backend Supabase** | renderer direto (e o main só para o manifest de emuladores) | projeto `yqdzgzhgrnduweoidgfa` | 92 RPCs, 16 edge functions, 15 tabelas lidas, 1 bucket de storage |
| **Serviços externos** | quase sempre o main (evita CORS no renderer) | Steam, SteamGridDB, YouTube, GitHub, RetroAchievements, Discord, R2, hosters de arquivo | ver [Serviços externos](#serviços-externos) |

Regra geral do desenho: **o main não tem cliente Supabase**. A identidade (chave da licença) mora no renderer. Quando o main precisa de algo gated (renovar link assinado, presign do Cloud, upload de bug report), ele pede ao renderer por evento, ou recebe a URL pré-assinada já pronta.

**Índice**
1. [Como o app se autentica](#como-o-app-se-autentica)
2. [Chaves e credenciais](#chaves-e-credenciais)
3. [Serviços externos](#serviços-externos)
4. [Sistema, janela, arquivos e serviços do app](#sistema-janela-arquivos-e-serviços-do-app) (IPC)
5. [Downloads e instalação de jogos](#downloads-e-instalação-de-jogos) (IPC + RPCs de download)
6. [Emuladores, jogos, controle, saves e conquistas](#emuladores-jogos-controle-saves-e-conquistas) (IPC + RPCs de conquistas e controle)
7. [Backend — licença, conta, loja e pagamentos](#backend--licença-conta-loja-e-pagamentos) (Supabase)
8. [Backend — perfil, catálogo, analytics, suporte e admin](#backend--perfil-catálogo-analytics-suporte-e-admin) (Supabase)
9. [Bugs e inconsistências encontrados](#bugs-e-inconsistências-encontrados)

Inconsistências encontradas no levantamento mecânico:
- `fs:recommended-install-root` tem handler ([main.js:2647](../electron/main.js#L2647)) mas não está no `preload.js`, então o renderer não tem como chamá-lo.
- `gamepad:colecao-atualizar/capturar/substituir/ativar/apagar` não aparecem numa busca por `ipcMain.handle('…')` porque são registrados em loop ([main.js:3104](../electron/main.js#L3104)).

## Como o app se autentica

Não há login do Supabase Auth nem segredo no cliente. São duas chaves, com papéis diferentes:

1. **Publishable key do Supabase**: gerada pelo Supabase para o projeto (painel → *Project Settings → API Keys*) e colada no código. Vai fixa no bundle e não é buscada em lugar nenhum durante o uso. O cliente é criado em [profileApi.js:104](../src/lib/api/profileApi.js#L104) com `persistSession: false` e um `fetch` próprio (`m7`, [profileApi.js:85](../src/lib/api/profileApi.js#L85)) que só detecta HTTP 429 para mostrar o aviso de rate limit. Toda requisição chega ao banco com o papel público.
2. **Chave da licença**: a identidade do usuário. Quem a cria é o backend (venda ou painel); o app só a recebe.
   - A pessoa digita a chave em [LoginScreen.jsx](../src/components/license/LoginScreen.jsx), e o app chama `validate_license(p_key, p_hwid, p_ip)`, com HWID e IP vindos do main por `arenaAPI.hwid()` e `arenaAPI.ip()` ([licenseGate.js:46](../src/lib/api/licenseGate.js#L46)).
   - A chave fica em memória no store. Em disco só vai a `lastLicenseKey` ([arenaStore.js:367](../src/store/arenaStore.js#L367)), usada para preencher o campo no próximo boot. Não há login automático.
   - Daí em diante, quase toda RPC recebe a chave como `p_license_key` ou `p_key`, muitas vezes junto do `p_hwid`. A autorização real acontece dentro de cada RPC/edge function e no RLS, no servidor, e esse código não está no app.
3. **Segredos de verdade** (tokens Vega e Mercado Pago, credenciais do R2, `service_role`) ficam como *secrets* das edge functions, no servidor. O app nunca os vê: recebe URLs pré-assinadas prontas (`get_store_download`, `arena-cloud-presign`, `bug-report-presign`).

## Chaves e credenciais

| Chave | Valor | Tipo | Onde está definida | Observação |
|---|---|---|---|---|
| URL do Supabase | `https://yqdzgzhgrnduweoidgfa.supabase.co` | endpoint | [profileApi.js:81](../src/lib/api/profileApi.js#L81), [emulator-manager.js:51](../electron/emulator-manager.js#L51) (override: env `ARENA_SUPABASE_URL`) | Edge functions em `/functions/v1/<nome>`; também fixado em [PcSwapScreen.jsx:24](../src/components/license/PcSwapScreen.jsx#L24) e [CheckoutPix.jsx:14](../src/components/store/CheckoutPix.jsx#L14) |
| Supabase publishable key | `sb_publishable_jDL8jJpwDpjgIigGkx2_7Q_tYtMsKBq` | chave pública do cliente | [profileApi.js:83](../src/lib/api/profileApi.js#L83), [emulator-manager.js:53](../electron/emulator-manager.js#L53) (override: env `ARENA_SUPABASE_ANON_KEY`) | Repetida como `apikey` + `Authorization: Bearer` nos `fetch` diretos: [PcSwapScreen.jsx:28](../src/components/license/PcSwapScreen.jsx#L28), [EmailConfirmModal.jsx:17](../src/components/onboarding/EmailConfirmModal.jsx#L17), [CheckoutPage.jsx:266](../src/components/store/CheckoutPage.jsx#L266), [CheckoutPix.jsx:224](../src/components/store/CheckoutPix.jsx#L224), [PurchaseModal.jsx:281](../src/components/store/PurchaseModal.jsx#L281). É pública por design: a proteção real tem de estar no RLS e nas checagens dentro de cada RPC/edge function. |
| SteamGridDB API key | **não está no build** | segredo | lida de env `STEAMGRIDDB_API_KEY` ou `VITE_STEAMGRIDDB_KEY` em [main.js:2700](../electron/main.js#L2700) | No app instalado a env fica vazia e todo `sgdb:*` falha com `SteamGridDB não configurado` ([main.js:2706](../electron/main.js#L2706)). Em dev, vem do `.env` na raiz, carregado por `dotenv` em [main.js:8](../electron/main.js#L8). O `.env` original não veio no pacote: a chave tem de sair da sua conta no SteamGridDB. |
| Gofile website-token salt | `5d4f7g8sd45fsd` | constante do site do Gofile | `WEBSITE_TOKEN_SECRET` em [gofile.js:21](../electron/hosters/gofile.js#L21) | Não é da Arena: é o valor que o front do gofile.io usa para assinar o `X-Website-Token`. Se o Gofile trocar, o resolver quebra até atualizar a constante. |
| Gofile token | **não está no build** | segredo opcional | env `GOFILE_TOKEN` em [gofile.js:32](../electron/hosters/gofile.js#L32) | Sem ele, usa token de convidado (`authorize()`), que o Gofile limita em parte do conteúdo. |
| Discord client ID | `1524625145371820072` | ID público | [main.js:275](../electron/main.js#L275) | Rich Presence via IPC local do Discord; não é segredo. |
| Senha RPC do libtorrent | gerada a cada sessão | local | [libtorrent-manager.js:61](../electron/libtorrent-manager.js#L61) | `randomBytes(16)`; só protege o RPC local com o processo de torrent. |
| Token RetroAchievements | do usuário | credencial do usuário | obtido em [retroachievements.js:32](../electron/retroachievements.js#L32) e gravado na config do RetroBat (`global.retroachievements.token`, [main.js:1794](../electron/main.js#L1794)) | Não é chave do app: é o login de cada pessoa. |

Endpoints públicos sem chave (buckets R2 e afins):

| Uso | URL | Onde |
|---|---|---|
| Auto-update (electron-updater, provider `generic`, canal `latest`) | `https://pub-7b2c9f84ebb840e49793c4c956b5cf22.r2.dev` | [electron-builder.yml](../electron-builder.yml), `resources/app-update.yml` do app instalado |
| Manifest e pacotes de emuladores | `https://pub-9e461268a43f49258d69108935a032ac.r2.dev` (override: env `ARENA_EMULATOR_BASE_URL`) | [main.js:79](../electron/main.js#L79) |
| Bucket `arenabox` | `https://pub-a98eb68af17d4b5bb3d1efdd011571a1.r2.dev` | [profileApi.js:118](../src/lib/api/profileApi.js#L118) |
| Bucket `retro` | `https://pub-c0f5aa25be3c4e009712d4b93ad25767.r2.dev` | [profileApi.js:118](../src/lib/api/profileApi.js#L118) |
| Bucket `arenaboxmobile` | `https://pub-470c8cdb7f03449ab05dc6e996308a68.r2.dev` | [profileApi.js:118](../src/lib/api/profileApi.js#L118) |
| Banco de mapeamentos SDL | `https://raw.githubusercontent.com/mdqinc/SDL_GameControllerDB/master/gamecontrollerdb.txt` | [main.js:735](../electron/main.js#L735) |

Variáveis de ambiente que o main lê:

| Variável | Efeito | Onde |
|---|---|---|
| `NODE_ENV=development` | carrega `http://localhost:5173` em vez de `dist/index.html`; definida pelo [dev-launcher.js](../electron/dev-launcher.js) | [main.js:83](../electron/main.js#L83) |
| `ARENA_SUPABASE_URL`, `ARENA_SUPABASE_ANON_KEY` | outro projeto Supabase para o manifest de emuladores | [emulator-manager.js:51](../electron/emulator-manager.js#L51) |
| `ARENA_EMULATOR_BASE_URL` | outro CDN para emuladores | [main.js:79](../electron/main.js#L79) |
| `STEAMGRIDDB_API_KEY` / `VITE_STEAMGRIDDB_KEY` | habilita `sgdb:*` | [main.js:2700](../electron/main.js#L2700) |
| `GOFILE_TOKEN` | conta própria do Gofile | [gofile.js:32](../electron/hosters/gofile.js#L32) |
| `ARENA_DL_SINGLE_CONN` | força 1 conexão por download | [download-manager.js:55](../electron/download-manager.js#L55) |
| `ARENA_EXTRACT_IDLE_MS` | timeout de inatividade da extração | [extractor.js:255](../electron/extractor.js#L255) |

Para rodar em dev com tudo ligado, um `.env` na raiz de `source-reconstruido/` (já está no `.gitignore`):

```env
STEAMGRIDDB_API_KEY=<sua chave do SteamGridDB>
# opcionais
# GOFILE_TOKEN=<token da conta Gofile>
# ARENA_EMULATOR_BASE_URL=https://pub-9e461268a43f49258d69108935a032ac.r2.dev
```

## Serviços externos

| Serviço | Para quê | Chamado por | Onde |
|---|---|---|---|
| Steam Store API (`store.steampowered.com/api/appdetails`, `/storesearch`) | capa, descrição, requisitos | main (`steam:*`), cache de 6 h | [main.js:2685](../electron/main.js#L2685), [main.js:2829](../electron/main.js#L2829) |
| Steam Web API (`IStoreBrowseService/GetItems`) + CDN `shared.fastly.steamstatic.com` | capas dos jogos da biblioteca Steam | main (`lojas:capas-steam`) | [lojas-pc.js:427](../electron/lojas-pc.js#L427), [lojas-pc.js:456](../electron/lojas-pc.js#L456) |
| Steam OpenID (`steamcommunity.com/openid/login`) | conectar a conta Steam (SteamID) | main (`lojas:steam-conectar`), retorno num servidor local `127.0.0.1` | [lojas-pc.js:522](../electron/lojas-pc.js#L522) |
| SteamGridDB API v2 | grids, logos, heroes, ícones | main (`sgdb:*`) | [main.js:2701](../electron/main.js#L2701) |
| YouTube (página de busca) | achar o trailer oficial | main (`youtube:official-trailer`) | [main.js:2880](../electron/main.js#L2880) |
| GitHub Releases API | baixar os recompilados (`recomp:*`) | main | [recomps.js:87](../electron/recomps.js#L87) |
| RetroAchievements (`dorequest.php`) | login e token do RA | main (`ra:conectar`) | [retroachievements.js:32](../electron/retroachievements.js#L32) |
| ipify (`api.ipify.org`) | IP público (`identity:ip`), enviado no `validate_license` | main | [main.js:932](../electron/main.js#L932) |
| Microsoft (`aka.ms`, `download.microsoft.com`) | VC++ e DirectX (`runtime:*`) | main | [runtime-checker.js:54](../electron/runtime-checker.js#L54) |
| Discord (IPC local) | Rich Presence | main (`presence:*`) | [discord-presence.js](../electron/discord-presence.js) |
| Hosters de arquivo | resolver link direto do download | main (`dl:start`, `hoster:resolve`) | [hosters/](../electron/hosters/) (detalhes na seção de downloads) |


## Sistema, janela, arquivos e serviços do app

Esta seção cobre os canais IPC que não pertencem a downloads, emuladores, controle nem launch de ROM: janela, identidade da máquina, sistema de arquivos, auto-update, antivírus, jogos de PC (fluxo "PS5"), tema, runtimes do Windows, gráficos, Discord, metadados (Steam, SteamGridDB, YouTube) e lojas de PC. O renderer chama tudo por `window.arenaAPI` ([preload.js](../electron/preload.js)), e cada método é um `ipcRenderer.invoke` atendido em `electron/main.js`, que costuma delegar a um módulo de `electron/`. Os números de linha abaixo valem para o `main.js` como ele está hoje.

### Ciclo de vida do processo principal

**Antes do `app.ready`** (topo do `main.js`, em ordem):

| O quê | Onde | Detalhe |
|---|---|---|
| `.env` só fora do pacote | [main.js:7](../electron/main.js#L7) | `dotenv` é carregado só com `!app.isPackaged`. No instalado, só valem as variáveis de ambiente do Windows. |
| Esquema `arena-theme` privilegiado | [main.js:27](../electron/main.js#L27) | `standard, secure, supportFetchAPI, stream, bypassCSP`. Precisa ser feito antes do ready. O handler é registrado depois (ver abaixo). |
| Bucket R2 dos emuladores | [main.js:78](../electron/main.js#L78) | URL pública `pub-9e46…r2.dev` (bucket *arena-emulators*), trocável por `ARENA_EMULATOR_BASE_URL`. O `emulator-manager` lê dali `emulators_manifest.json` (plano B quando o catálogo do Supabase falha, [emulator-manager.js:228](../electron/emulator-manager.js#L228)) e os zips `emulators/<nome>.zip` ([emulator-manager.js:252](../electron/emulator-manager.js#L252)). Não confundir com o bucket do auto-update ([electron-builder.yml:35](../electron-builder.yml#L35)). |
| `isDev` | [main.js:83](../electron/main.js#L83) | `NODE_ENV === 'development'`, que é setado por `npm run dev:electron` ([dev-launcher.js:11](../electron/dev-launcher.js#L11), que também apaga `ELECTRON_RUN_AS_NODE`). |
| Log persistente | [main.js:96](../electron/main.js#L96) | `%USERPROFILE%\arena-launcher.log`, **zerado a cada boot** ([main.js:113](../electron/main.js#L113)). |
| Rede de segurança | [main.js:120](../electron/main.js#L120) | `uncaughtException` e `unhandledRejection` vão para o log em vez de derrubar o app. |
| Instância única | [main.js:132](../electron/main.js#L132) | `requestSingleInstanceLock()`. A 2ª instância sai com `process.exit(0)`, e a 1ª restaura, mostra e foca a janela (`second-instance`). |
| Discord Rich Presence | [main.js:275](../electron/main.js#L275) | Cria o `DiscordPresence` com o Client ID público definido nessa linha. |
| `before-quit` | [main.js:280](../electron/main.js#L280) | Faz a última foto dos downloads, solta a ponte de controle, limpa a presença do Discord e para o sidecar de torrent. |

**`app.whenReady`** ([main.js:826](../electron/main.js#L826)):

1. Grava no log uma linha de aviso legal ([main.js:831](../electron/main.js#L831)).
2. `controle.ponte.aoAbrirLauncher` recupera uma ponte de controle que ficou da sessão anterior.
3. **SDL GameControllerDB**: `seedSdlDb` copia `electron/gamecontrollerdb.txt` para `userData` (o jogo não lê de dentro do asar). Em seguida, `refreshSdlDb` baixa sem bloquear o boot `raw.githubusercontent.com/mdqinc/SDL_GameControllerDB/master/gamecontrollerdb.txt` ([main.js:735](../electron/main.js#L735)), com timeout de 8 s e uma checagem de sanidade (mais de 20 000 caracteres e presença de `platform:Windows`). A gravação é atômica (tmp + rename). O arquivo é injetado em todo launch como `SDL_GAMECONTROLLERCONFIG_FILE` por `withSdlDb` ([main.js:790](../electron/main.js#L790)).
4. Os downloads da sessão anterior voltam pausados, `config-downloads.json` é apagado, um checkpoint roda a cada 10 s e a varredura de `_arena-staging-*` órfãos roda 5 s depois ([main.js:851](../electron/main.js#L851)).
5. Registra o handler do `arena-theme://` ([main.js:858](../electron/main.js#L858)). Ver [Tema](#tema--arenaapitheme--protocolo-arena-theme).
6. `createWindow()` e `presence.start()`.

**Janela** (`createWindow`, [main.js:594](../electron/main.js#L594)):

- Tamanho: até 2560×1200, limitado à área útil da tela. Mínimo de 1100×720, nunca maior que a tela ([main.js:571](../electron/main.js#L571)). A janela abre com `frame: false`, `titleBarStyle: 'hidden'` e `show: false` até o `ready-to-show`.
- `webPreferences`: `contextIsolation: true`, `nodeIntegration: false`, `sandbox: false`, `backgroundThrottling: true`.
- **Interceptação de headers** ([main.js:626](../electron/main.js#L626)): todo pedido para `*.youtube.com`, `*.youtube-nocookie.com` e `*.ytimg.com` sai com `Referer: https://arenalauncher.com.br/`. Em produção a UI vem de `file://` e sem esse Referer o player embutido dá erro 152/153.
- **Dev x produção** ([main.js:635](../electron/main.js#L635)): em dev usa `loadURL('http://localhost:5173')` (servidor do Vite, `strictPort`) e abre o DevTools destacado. Em produção usa `loadFile('../dist/index.html')` (saída do `vite build`, com `base: './'`).
- F12 e Ctrl+Shift+I abrem o DevTools **também em produção** ([main.js:643](../electron/main.js#L643)).
- No `did-finish-load`: `updater.init` + `check()` + `startPeriodic()` ([main.js:660](../electron/main.js#L660)).
- `window-all-closed` chama `app.quit()`, e `activate` recria a janela ([main.js:899](../electron/main.js#L899)).
- A janela não define `setWindowOpenHandler` nem `will-navigate`. O renderer usa `window.open` só como plano B de `openExternal`.

**Serviços externos que o main contata** (fora os de download e emuladores):

| Serviço | Onde | Para quê |
|---|---|---|
| `api.ipify.org` | [main.js:932](../electron/main.js#L932) | IP público, só sob demanda (`identity:ip`). Usado na validação de licença ([licenseGate.js:46](../src/lib/api/licenseGate.js#L46)) e em Configurações ([SettingsPage.jsx:104](../src/pages/SettingsPage.jsx#L104)). Não é chamado no boot. |
| R2 `pub-7b2c…r2.dev` | [electron-builder.yml:35](../electron-builder.yml#L35) | Feed `generic` do electron-updater (`latest.yml` + instalador). |
| GitHub raw (SDL_GameControllerDB) | [main.js:735](../electron/main.js#L735) | Mapeamentos de controle, no boot. |
| Steam Store e Steam Web API | [main.js:2685](../electron/main.js#L2685), [lojas-pc.js:456](../electron/lojas-pc.js#L456) | Metadados e capas. |
| Steam OpenID | [lojas-pc.js:522](../electron/lojas-pc.js#L522) | Login para conectar a conta Steam. |
| SteamGridDB API v2 | [main.js:2701](../electron/main.js#L2701) | Artes (hero, logo, grid, ícone). |
| YouTube (página de busca) | [main.js:2880](../electron/main.js#L2880) | Trailer oficial. |
| Microsoft (aka.ms / download.microsoft.com) | [runtime-checker.js:51](../electron/runtime-checker.js#L51) | Instaladores de VC++ e DirectX. |
| URL pré-assinada do R2 | [main.js:4596](../electron/main.js#L4596) | Upload de foto do Reportar Bug. |
| Pipe local `\\?\pipe\discord-ipc-N` | [discord-presence.js:22](../electron/discord-presence.js#L22) | Rich Presence. Não usa rede. |

**Eventos que o main manda ao renderer por conta própria** (todos via `mainWindow.webContents.send`):

| Evento | Quando | Origem | Assinado em |
|---|---|---|---|
| `update:status` | Cada fase do auto-update | [updater.js:51](../electron/updater.js#L51) | `updater.onStatus` |
| `runtime:install-progress` / `runtime:install-done` / `runtime:status` | Durante e no fim de um lote de runtimes | [main.js:2983](../electron/main.js#L2983) | `runtime.onProgress` / `onDone` / `onStatus` |
| `dl:progress` / `dl:done` / `dl:canceled` / `dl:start-status` | Downloads, e também `ps5:install-from-archive` | ver seção de downloads; [main.js:4680](../electron/main.js#L4680) | `download.on*` |
| `dl:need-refresh` / `dl:need-steamrip` / `dl:need-romdepot` | O main pede ao renderer um link ou cookie novo (ticket com timeout) | [main.js:160](../electron/main.js#L160) | `download.onNeed*` |
| `gamepad:suspend` / `gamepad:resume` | Jogo abre / jogo fecha | [main.js:1591](../electron/main.js#L1591), [main.js:1251](../electron/main.js#L1251) | `gamepad.onSuspend` / `onResume` |
| `rom:closed` / `rom:error` / `rom:diagnostico` | Fim de qualquer jogo rastreado (ROM, nativo, recomp) | [main.js:1252](../electron/main.js#L1252) | `rom.on*` |
| `emulator:update-state` | Atualização automática de emulador | [main.js:2011](../electron/main.js#L2011) | `emulator.onUpdateState` |
| `conquistas:novas` | Conquista desbloqueada com jogo aberto | [main.js:1692](../electron/main.js#L1692) | `conquistas.onNovas` |
| `recomp:progresso` | Instalação de recompilado | [recomps.js:297](../electron/recomps.js#L297) | `recomp.onProgresso` |

Além dos eventos, o main abre **diálogos nativos** por conta própria: a oferta de liberar a pasta no antivírus quando um download é bloqueado (`oferecerLiberacao`, [main.js:3199](../electron/main.js#L3199)) e o `showErrorBox` de falha de instalação de jogo de PC ([main.js:4749](../electron/main.js#L4749)).

### Janela — `arenaAPI` (raiz)

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `minimize()` | `window:minimize` | `()` → `undefined` | Minimiza a janela. | [main.js:908](../electron/main.js#L908) |
| `toggleMaximize()` | `window:toggle-maximize` | `()` → `undefined` | Alterna entre maximizar e restaurar. A janela não tem moldura, então este é o botão de maximizar. | [main.js:909](../electron/main.js#L909) |
| `close()` | `window:close` | `()` → `undefined` | Fecha a janela, o que encerra o app (`window-all-closed` → `before-quit`). | [main.js:914](../electron/main.js#L914) |
| `setFullScreen(ligar)` | `window:set-fullscreen` | `(boolean)` → `boolean` (`isFullScreen()`; `false` se não houver janela) | Tela cheia real do Big Picture. O renderer sai dela ao receber `gamepad:suspend`. | [main.js:918](../electron/main.js#L918) |

### Identidade — `arenaAPI.hwid` / `arenaAPI.ip`

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `hwid()` | `identity:hwid` | `()` → `string` | `machineId(true)` do `node-machine-id`: o MachineGuid **cru**, sem hash. Se falhar, devolve `<hostname>-<platform>-<arch>`. Usado na validação de licença ([licenseGate.js:46](../src/lib/api/licenseGate.js#L46)) e no analytics ([App.jsx:210](../src/components/layout/App.jsx#L210)). | [main.js:925](../electron/main.js#L925) |
| `ip()` | `identity:ip` | `()` → `string \| null` | GET `https://api.ipify.org?format=json`, com timeout de 5 s. Devolve `null` em qualquer erro. | [main.js:930](../electron/main.js#L930) |

### Arquivos e instalação — `arenaAPI` (raiz)

Os caminhos de jogo são sempre relativos a `<installRoot>\Arena Launcher\sistema` (`SYSTEM_DIR_NAME`, [system-dir.js](../electron/system-dir.js)).

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `pickFolder(opts)` | `fs:pick-folder` | `({ title?, defaultPath? })` → `string \| null` | Diálogo nativo de pasta (`openDirectory`, `createDirectory`). Título padrão: "Onde instalar o Arena Launcher". | [main.js:945](../electron/main.js#L945) |
| `exists(p)` | `fs:exists` | `(string)` → `boolean` | `fsp.access`. | [main.js:954](../electron/main.js#L954) |
| `openPath(p)` | `fs:open` | `(string)` → `undefined` | `shell.openPath`: abre a pasta ou o arquivo no app padrão. O erro do `openPath` é ignorado. | [main.js:958](../electron/main.js#L958) |
| `defaultInstallRoot()` | `fs:default-install-root` | `()` → `string` | Primeiro destino gravável entre `C:\`, `D:\`, `E:\`, `F:\` e a home. Testa criando e apagando `_arena-writetest-<ts>`. Devolve o pai, e o sistema cria `Arena Launcher` dentro. | [main.js:2646](../electron/main.js#L2646) |
| — (fora do preload) | `fs:recommended-install-root` | `()` → `string` | Duplicata exata do anterior (mesma `recommendedInstallRoot`). **Não está no preload e nada em `src/` o usa**: com `contextIsolation` e sem `invoke` genérico exposto, o renderer não consegue chamá-lo. É código morto. | [main.js:2647](../electron/main.js#L2647) |
| `canWrite(p)` | `fs:can-write` | `(string)` → `{ ok: true } \| { ok: false, error }` | Cria, grava e apaga `_arena-writetest-<ts>` dentro de `p`. `error` traz o `code` do Node (ex.: `EPERM`). | [main.js:2648](../electron/main.js#L2648) |
| `diskSpace(p)` | `fs:disk-space` | `(string)` → `{ ok: true, total, free, used, drive } \| { ok: false, error }` | `fsp.statfs` do volume. `drive` é `"C:"` etc. no Windows. Bytes em `Number`. | [main.js:2459](../electron/main.js#L2459) |
| `listConsoles(root)` | `fs:list-consoles` | `(root)` → `{ [slug]: { count } }` | Lê `sistema\roms`. Oculta `windows`, `ports`, `system` e `bios`, pastas de mídia e arquivos de save, cfg e xml. | [main.js:2223](../electron/main.js#L2223) |
| `readConsole(root, slug, max)` | `fs:read-console` | `(root, slug, max = 500)` → `{ exists, count, items: [{ name, type: 'file' \| 'folder' }] }` | Lista o conteúdo útil de `roms\<slug>`, arquivos primeiro. **Sem uso no renderer.** | [main.js:2481](../electron/main.js#L2481) |
| `checkGameFiles(root, keys)` | `fs:check-game-files` | `(root, string[])` → `{ [key]: boolean }` | Busca cada `roms/<key>` pelo caminho exato. Para `.zip`, `.7z` e `.rar` também aceita um arquivo ou pasta com o mesmo "fingerprint" (20 primeiros caracteres alfanuméricos). | [main.js:2443](../electron/main.js#L2443) |
| `installStatus(root, pedidos)` | `install:estado` | `(root, [{ gameId, tipo: 'rom' \| 'exe', chaves?, pastaJogo?, console?, nome? }])` → `{ [gameId]: { instalado, caminho \| null } }` | Responde pelo índice `sistema\.arena-instalados.json`. Se faltar a entrada, faz a varredura legada (1 PowerShell para todos os `.lnk`) e **grava** no índice o que achar. | [main.js:2438](../electron/main.js#L2438) |
| `desinstalarJogo(root, gameId)` | `fs:desinstalar-jogo` | `(root, gameId)` → `{ ok: true, apagados } \| { ok: false, error }` | Apaga cada caminho que o índice registrou, só dentro de `sistema`. Depois tira o jogo do índice. Caminho que já não existe conta como apagado. | [main.js:2517](../electron/main.js#L2517) |
| `deleteGameItem(root, slug, name)` | `fs:delete-game-item` | `(root, slug, name)` → `{ ok: true, alreadyGone? } \| { ok: false, error }` | Apaga **sem lixeira** `roms\<slug>\<name>`, resolvido pelo mesmo fuzzy do `checkGameFiles`. Recusa `/`, `\` e `..`. | [main.js:2569](../electron/main.js#L2569) |
| `pickArchive()` | `fs:pick-archive` | `()` → `string \| null` | Diálogo para escolher `.zip`, `.7z` ou `.rar`. **Sem uso no renderer.** | [main.js:4561](../electron/main.js#L4561) |
| `pickImages()` | `fs:pick-images` | `()` → `[{ path, name, size }]` | Seleção múltipla de imagens (png, jpg, gif, webp, bmp) para o Reportar Bug. | [main.js:4574](../electron/main.js#L4574) |

### Sistema e shell — `launchSystem`, `system`, `openExternal`, `appVersion`

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `launchSystem(exePath, cwd)` | `system:launch` | `(string, string?)` → `{ pid }` | `spawn` desanexado (`detached` + `unref`) com CWD explícito, `HOME=<cwd>\emulationstation` e a env da SDL. Se o exe fica em `sistema\emulators\X`, aplica antes os ajustes do emulador. Ver erros abaixo. | [main.js:971](../electron/main.js#L971) |
| `system.specs()` | `system:specs` | `()` → `{ cpu, cores, ramGB, arch, os, gpu \| null }` | CPU, RAM e SO via `os`. GPU via PowerShell `Get-CimInstance Win32_VideoController`, com teto de 4,5 s. Fica em cache na sessão. Usado pelo Agente Arena. | [main.js:4860](../electron/main.js#L4860) |
| `openExternal(url)` | `shell:open-external` | `(string)` → `{ ok: boolean }` | `shell.openExternal` só para `https:`, `http:` e `mailto:`. Outros esquemas vão para o log e devolvem `ok: false`. | [main.js:4812](../electron/main.js#L4812) |
| `appVersion()` | `app:version` | `()` → `string` | `app.getVersion()`, que é o `version` do `package.json`. | [main.js:4828](../electron/main.js#L4828) |

Erros que o `system:launch` pode lançar:
- `exePath required`
- `EMULATOR_UPDATING|<nome>`: o emulador está sendo atualizado
- `exe not found: <caminho>`

### Updater — `arenaAPI.updater`

Wrapper sobre `electron-updater` em [updater.js](../electron/updater.js). O feed é o provider `generic` do [electron-builder.yml:34](../electron-builder.yml#L34).

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `updater.check()` | `updater:check` | `()` → `undefined` | `autoUpdater.checkForUpdates()`. O resultado chega por `update:status`. Fora do pacote, emite `not-available` na hora. | [main.js:671](../electron/main.js#L671) → [updater.js:179](../electron/updater.js#L179) |
| `updater.setMaintenance(ligada)` | `updater:maintenance` | `(boolean)` → `undefined` | Manutenção ligada: checa agora e a cada 2 min, e instala assim que baixar. Se já havia versão baixada, instala na hora. | [main.js:674](../electron/main.js#L674) → [updater.js:162](../electron/updater.js#L162) |
| `updater.install()` | `updater:install` | `()` → `{ ok: false } \| { ok: true, versao, esperandoJogo }` | "Atualizar agora": `quitAndInstall` em 1,5 s. Com jogo aberto, tenta de novo a cada 30 s. | [main.js:677](../electron/main.js#L677) → [updater.js:150](../electron/updater.js#L150) |
| `updater.state()` | `updater:state` | `()` → `{ baixada: string \| null, baixando: boolean }` | Estado para quem montou depois do evento `downloaded`. | [main.js:678](../electron/main.js#L678) → [updater.js:158](../electron/updater.js#L158) |
| `updater.onStatus(cb)` | evento `update:status` | `cb(payload)` → função para cancelar | Payloads possíveis: `{phase:'checking'}`, `{phase:'available', info:{version}}`, `{phase:'not-available', currentVersion}`, `{phase:'downloading', percent, bytesPerSecond, transferred, total}`, `{phase:'downloaded', info:{version}}` e `{phase:'error', message}`. | [updater.js:49](../electron/updater.js#L49) |

**Como funciona:**
1. No `did-finish-load` da janela, o main chama `init`, depois `check()` e `startPeriodic()`, que checa a cada 60 s ([updater.js:32](../electron/updater.js#L32)) e pula enquanto há download em curso ou versão já baixada.
2. `autoDownload = true`: achou versão, baixa sozinho e emite `downloading`.
3. **Boot**: enquanto nenhum check respondeu `not-available`, `installOnDownload` fica `true`. Update achado nesse período é aplicado ao terminar de baixar (`quitAndInstall(silent, forceRunAfter)`), com o `UpdateGate` bloqueando a UI.
4. **Meio da sessão**: o update só é anotado (`baixadoVersao`) e instalado quando a pessoa fecha o app (`autoInstallOnAppQuit`) ou clica em `updater.install()`.
5. **Manutenção**: força checagem a cada 2 min e instala na hora, esperando o jogo aberto fechar (`temJogoAberto` = `runningGames.size > 0`).
6. Qualquer `error` zera `installOnDownload`, para não entrar em loop de instalação.

### Antivírus — `arenaAPI.antivirus`

Lógica em [antivirus.js](../electron/antivirus.js).

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `antivirus.liberarPasta(pasta)` | `av:liberar-pasta` | `(string \| string[])` (até 6) → ver abaixo | Adiciona as pastas às exclusões do Defender com **um único UAC**. Recusa raiz de disco, Windows, Arquivos de Programas, ProgramData, Usuários e home. | [main.js:3275](../electron/main.js#L3275) → [antivirus.js:290](../electron/antivirus.js#L290) |
| `antivirus.abrirConfig()` | `av:abrir-config` | `()` → `boolean` | Abre `windowsdefender://threat`, ou `ms-settings:windowsdefender` se o primeiro não estiver registrado. | [main.js:3290](../electron/main.js#L3290) → [main.js:3176](../electron/main.js#L3176) |

Retornos do `liberarPasta`:
- Sucesso: `{ ok: true, jaExistia, pasta, pastas: [{ pasta, ok, jaExistia, erro }] }`
- Falha: `{ ok: false, motivo, pasta?, pastas, erro? }`, com `motivo` em `cancelado`, `sem-elevacao`, `defender-nao-aplicou`, `pasta-vazia` ou `plataforma`

**Como funciona:**
1. O handler normaliza a lista, tira duplicadas e descarta pastas proibidas (`pastaPodeSerLiberada`, [main.js:3259](../electron/main.js#L3259)).
2. `_construirComando` ([antivirus.js:234](../electron/antivirus.js#L234)) monta o script interno em texto puro, sem base64: `Add-MpPreference -ExclusionPath`, releitura de `Get-MpPreference` e gravação do veredito em `%TEMP%\arena-av-<ts>-<pid>.json`.
3. Um PowerShell sem elevação roda `Start-Process powershell -Verb RunAs -Wait`, que dispara o UAC. Se a pessoa recusar, sai com o código 10 (`cancelado`). O teto é de 5 min.
4. O main lê o arquivo sentinela (tirando o BOM), apaga o arquivo e monta o resultado. Sem sentinela, o resultado é `cancelado` ou `sem-elevacao`. Com o Defender passivo ou bloqueado por política, é `defender-nao-aplicou`.

### Reportar bug — `arenaAPI.bugReport`

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `bugReport.putFile(args)` | `bugreport:put-file` | `({ filePath, uploadUrl, contentType? })` → `{ ok: true }` | Lê o arquivo e dá `PUT` na URL pré-assinada do R2, gerada pela edge function `bug-report-presign` no renderer ([bugReportApi.js:43](../src/lib/api/bugReportApi.js#L43)). Passa pelo main para fugir do CORS. Ver erros abaixo. | [main.js:4592](../electron/main.js#L4592) |

Erros que o `putFile` pode lançar:
- `missing args`
- `Imagem maior que 20MB.`
- `R2 PUT <status>`

### Jogos de PC ("PS5") — `arenaAPI.ps5`

"ps5" é o nome do pipeline de jogo **nativo** (repack `.exe`), não do console. Cada jogo instalado ganha um atalho `sistema\roms\ps5\<gameId>.lnk` apontando para o exe, e a lista de instalados sai desses atalhos ([ps5-installer.js](../electron/ps5-installer.js)).

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `ps5.listInstalled(root)` | `ps5:list-installed` | `(root)` → `{ [nomeDoLnk]: { shortcutPath, targetPath \| null, exists } }` | Resolve todos os `.lnk` em um único PowerShell (`WScript.Shell`). Chamadas simultâneas compartilham a mesma varredura. | [main.js:4554](../electron/main.js#L4554) → [ps5-installer.js:296](../electron/ps5-installer.js#L296) |
| `ps5.defaultInstallPath()` | `ps5:default-install-path` | `()` → `string` | `<D\|E\|F\|C>:\Games Arena`, usando o primeiro drive que existe, ou `<home>\Games Arena`. Não confere espaço livre nem permissão de escrita. | [main.js:4797](../electron/main.js#L4797) |
| `ps5.installFromArchive(args)` | `ps5:install-from-archive` | ver abaixo → `{ ok: true, id } \| { ok: false, error }` | Extrai e finaliza a partir de um arquivo que já está no disco, emitindo `dl:progress` e `dl:done`. Em erro, mostra `showErrorBox`. **Sem uso no renderer** ([main.js:4706](../electron/main.js#L4706)). | [main.js:4652](../electron/main.js#L4652) |
| `ps5.uninstall(args)` | `ps5:uninstall` | `({ arenaInstallRoot, name, exePath?, alsoDeleteGameFolder? })` → `{ ok: true, atalhoRemovido, pastaRemovida, pasta \| null }` | Lê o alvo do `.lnk`, apaga a pasta do jogo (sobe um nível por segmento de `exePath`), depois o atalho, e tira o jogo do índice. **Lança** se algo falhar. | [main.js:4759](../electron/main.js#L4759) → [ps5-installer.js:411](../electron/ps5-installer.js#L411) |
| `ps5.launch(opts)` | `ps5:launch` | `({ exePath, gameId?, gameName?, consoleSlug?, steamAppId? })` → `{ runId, pid }` | Envia `gamepad:suspend`, sobe a ponte de controle (XInput falso ou ViGEm) e faz o `spawn` com a env da SDL (`.bat`/`.cmd` via `cmd.exe /c`). Rastreia o jogo (`rom:closed`) e as conquistas. | [main.js:1572](../electron/main.js#L1572) |

Argumentos do `installFromArchive`: `{ archivePath, installPath, romsPs5Dir, gameFolder?, exePath, gameId, gameName, archiveSize?, consoleSlug?, password? }`.

Erros que o `ps5.launch` pode lançar:
- `exePath required`
- `NATIVE_EXE_NOT_FOUND:<exe>`

**Como funciona** (instalação, `installFromArchive` + `finalizePs5Install`; o fluxo normal via `dl:start` usa o mesmo `finalizePs5Install`):
1. Gera o `id` e emite `dl:progress` com `state: 'extracting'`.
2. Escolhe o staging: se o arquivo já está em `_arena-staging-*`, extrai ali mesmo, para não dobrar o espaço em disco. Senão, cria `<installPath>\_arena-staging-<id8>`.
3. `correctArchiveExtension` corrige o caso de um `.zip` que na verdade é `.rar`. Depois, `extractArchive` extrai sem `*.url`, `*.txt`, `*.nfo` e `*.htm(l)`, repassando `password`.
4. `finalizePs5Install` ([ps5-installer.js:162](../electron/ps5-installer.js#L162)) classifica a raiz:
   - **Embrulhado** (há pastas): apaga os arquivos soltos e move as pastas para `installPath`.
   - **Plano** (só arquivos): cria `<installPath>\<gameFolder|gameId>` e move os arquivos úteis.
   - Antes de qualquer `rm`, `conferirDestinos` aborta com `PASTA_DE_OUTRO_JOGO` se o destino contém o exe de outro jogo.
5. Acha o exe pelo `exePath` relativo, cria `romsPs5Dir\<gameId>.lnk` via PowerShell e apaga o staging.
6. Emite `dl:done` e devolve `{ ok: true, id }`. Em erro, limpa só o staging que o próprio handler criou (o arquivo do usuário fica), emite `dl:progress` com `state: 'error'` e mostra o diálogo nativo.

### Tema — `arenaAPI.theme` + protocolo `arena-theme://`

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `theme.setRoot(root)` | `theme:set-root` | `(string \| null)` → `true` | Define `activeInstallRoot`, usado pelo protocolo e como padrão dos `cloud:*`. Também registra no extrator o `7z.exe` completo do RetroBat (`sistema\emulationstation\7z.exe`, que abre RAR). Chamado pelo `App.jsx` a cada troca de installRoot. | [main.js:683](../electron/main.js#L683) |
| `theme.getRoot()` | `theme:get-root` | `()` → `string \| null` | Devolve o `activeInstallRoot`. **Sem uso no renderer.** | [main.js:699](../electron/main.js#L699) |
| `theme.listAvailable()` | `theme:list-available` | `()` → `{ [slug]: { hasBackground, hasCharacter, hasSystem } }` (ou `[]` sem root) | Varre `…\themes\Hypermax-Plus-PixN\<slug>\_inc`. **Sem uso no renderer.** | [main.js:703](../electron/main.js#L703) |
| `theme.urlFor(slug, file)` | — (sem IPC) | `(slug, file)` → `"arena-theme://asset/<slug>/<file>"` | Só monta a URL. **Sem uso no renderer.** | [preload.js:263](../electron/preload.js#L263) |

**Protocolo `arena-theme://`** ([main.js:858](../electron/main.js#L858)): o host (`asset`) é ignorado e o pathname é mapeado para `<root>\Arena Launcher\sistema\emulationstation\.emulationstation\themes\Hypermax-Plus-PixN\`:

| Forma do pathname | Arquivo servido |
|---|---|
| `<slug>/<file>` | `<slug>\_inc\<file>` |
| `<slug>/_inc/<file>` | o mesmo caminho |
| `common/<file>` | `_inc\<file>` |

Respostas de erro: 404 sem root, 400 se o caminho tem `..` ou `\`, 403 se escapar do tema e 500 em exceção. O arquivo é servido com `net.fetch(file://…)`. Nenhum código em `src/` usa esse esquema hoje.

### Runtimes (VC++ / DirectX) — `arenaAPI.runtime`

Catálogo em [runtime-checker.js:51](../electron/runtime-checker.js#L51). Tipos válidos: `vcx64`, `vcx86`, `vc2010x64`, `vc2010x86`, `vc2008x64`, `vc2008x86` e `directx`.

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `runtime.check()` | `runtime:check` | `()` → `{ vcx64, vcx86, vc2010x64, vc2010x86, vc2008x64, vc2008x86, directx, allOk, fromCache }` | Só lê, sem executar instalador. Detalhes abaixo. Cache de 5 min. | [main.js:2958](../electron/main.js#L2958) → [runtime-checker.js:182](../electron/runtime-checker.js#L182) |
| `runtime.install(type)` | `runtime:install` | `(tipo)` (o preload envia `{ type }`) → `{ ok: true, reinicio, status }` | Lote de um item só. **Lança** com a mensagem do item se falhar. | [main.js:2998](../electron/main.js#L2998) |
| `runtime.installMany(types)` | `runtime:install-many` | `(tipo[])` → `{ ok, resultados: { [tipo]: { ok, code?, error?, reinicio? } }, reinicio, status }` | Baixa os instaladores, roda todos com **um UAC** e rechecha no fim. Lança se já há instalação em curso ou se a lista é vazia ou inválida. | [main.js:3005](../electron/main.js#L3005) → [main.js:2974](../electron/main.js#L2974) |
| `runtime.onProgress(cb)` | evento `runtime:install-progress` | `{ type, pct (0–1), phase: 'downloading' \| 'installing' }` | Download vai de 0 a 0,75, "rodando" é 0,9 e o fim é 1. | [main.js:2983](../electron/main.js#L2983) |
| `runtime.onDone(cb)` | evento `runtime:install-done` | `{ type, ok, error \| null, reinicio }` | Um evento por item, quando o script registra a saída dele. | [main.js:2986](../electron/main.js#L2986) |
| `runtime.onStatus(cb)` | evento `runtime:status` | `{ vcx64, …, allOk }` | Rechecagem completa depois do lote. | [main.js:2991](../electron/main.js#L2991) |

Como o `runtime.check()` detecta cada item:
- VC 2015-2022: chave `Installed` em `HKLM\…\VisualStudio\14.0\VC\Runtimes`.
- VC 2008 e 2010: nome do programa no Uninstall.
- DirectX: versão no registro e presença de `d3dx9_43.dll` e `xinput1_3.dll` em System32 e SysWOW64.

**Como funciona** (instalação com UAC, `installRuntimes`, [runtime-checker.js:357](../electron/runtime-checker.js#L357)):
1. O main trava `rtInstalando` e invalida o cache.
2. Baixa, em sequência, cada instalador da Microsoft para `%TEMP%\arena-runtimes`, com 3 tentativas, 20 s para conectar e 30 s de conexão parada.
3. Escreve `instala.cmd` com um bloco por item, que registra `START` e `EXIT <tipo> <código>` em `instala.log` e usa só `%~dp0`, por causa de acentos no nome do usuário. O DirectX é extraído com `/Q /T:` e roda `DXSETUP /silent`.
4. Roda `Start-Process cmd /c instala.cmd -Verb RunAs -Wait`: **um pedido de UAC para o lote inteiro**, com teto de 20 min.
5. Lê o log a cada 500 ms e emite `install-progress` e `install-done` por item. Códigos 0, 3010, 1641 e 1638 contam como ok, e 3010 e 1641 também marcam `reinicio`.
6. Item que não aparece no log recebe o motivo pela saída do PowerShell: 1223 (UAC cancelado), 740 (sem admin) ou 9002 (passou do teto).
7. Rechecha o registro, emite `runtime:status`, apaga os instaladores e devolve o resultado.

### Gráficos por plano — `arenaAPI.graficos`

Estado em `userData\graficos.json` ([graficos.js](../electron/graficos.js)). Nenhum destes canais mexe na config dos emuladores: o preset só é gravado no **próximo launch** daquele emulador (`graficos.aplicarNoLaunch`, chamado em [main.js:1439](../electron/main.js#L1439)). Cada handler chama `graficos.configurar({ userData })` antes.

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `graficos.setComfort(ativo)` | `graficos:comfort` | `(boolean \| null)` → `boolean \| null` | Diz se a licença tem Comfort. Fica só em memória. `null` significa "licença carregando": nesse estado nenhum preset é gravado. | [main.js:3303](../electron/main.js#L3303) → [graficos.js:645](../electron/graficos.js#L645) |
| `graficos.setCrt(crt)` | `graficos:crt` | (`'crt-royale' \| 'curvature' \| 'zfast' \| 'none'`) → `crt \| null` | Filtro de TV dos retrô, só aplicado com Comfort. Grava em `graficos.json`. | [main.js:3307](../electron/main.js#L3307) → [graficos.js:655](../electron/graficos.js#L655) |
| `graficos.setNivel(id, nivel)` | `graficos:nivel` | (`id`, `'baixo' \| 'medio' \| 'alto' \| 'ultra' \| 'personalizado'`) → `nivel \| null` | Só com `comfort === true` e `id` suportado. Ao entrar em Personalizado, parte do nível atual. | [main.js:3311](../electron/main.js#L3311) → [graficos.js:664](../electron/graficos.js#L664) |
| `graficos.setBackendRyujinx(v)` | `graficos:backend-ryujinx` | (`'Vulkan' \| 'OpenGL'`) → `v \| null` | Renderizador do Ryujinx. Vale para todos, com ou sem Comfort. | [main.js:3315](../electron/main.js#L3315) → [graficos.js:648](../electron/graficos.js#L648) |
| `graficos.setAjuste(id, linha, coluna)` | `graficos:ajuste` | `(id, linhaDoEspecs, 0–4)` → `{ [linha]: coluna } \| null` | Ajuste de uma linha no nível Personalizado. Devolve `null` fora dele ou com argumentos inválidos. | [main.js:3319](../electron/main.js#L3319) → [graficos.js:674](../electron/graficos.js#L674) |
| `graficos.estado()` | `graficos:estado` | `()` → `{ comfort, crt, crts, niveis, suportados, especs, backendRyujinx, ajustaveis, custom, base }` | Tudo que a tela de Emuladores precisa: níveis por emulador, tabela `ESPECS` e linhas ajustáveis. | [main.js:3333](../electron/main.js#L3333) → [graficos.js:682](../electron/graficos.js#L682) |

Quem não tem Comfort joga no nível `baixo` (`BASE_SEM_COMFORT`, [graficos.js:40](../electron/graficos.js#L40)). Com Comfort, o padrão é `alto`.

### Discord Rich Presence — `arenaAPI.presence`

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `presence.update(activity)` | `presence:update` | `({ details?, state?, largeImageKey?, largeImageText?, smallImageKey?, smallImageText?, buttons? })` → `undefined` | Envia `SET_ACTIVITY` pelo pipe local do Discord, no máximo uma vez a cada 2 s, com até 2 botões. Chamado a cada troca de tela ([guidedTour.js:115](../src/hooks/guidedTour.js#L115)). | [main.js:277](../electron/main.js#L277) → [discord-presence.js:101](../electron/discord-presence.js#L101) |
| `presence.clear()` | `presence:clear` | `()` → `undefined` | Envia uma activity `null`. **Sem uso no renderer.** | [main.js:278](../electron/main.js#L278) |

A conexão ([discord-presence.js:46](../electron/discord-presence.js#L46)) tenta os pipes `discord-ipc-0` a `9`. Se nenhum responder, espera 15 s e recomeça. O handshake usa o Client ID de [main.js:275](../electron/main.js#L275). O contador de tempo da presença começa na abertura do launcher. Erros são engolidos.

### Steam Store e YouTube — `arenaAPI.steam`, `arenaAPI.youtube`

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `steam.appdetails(appId, lang, cc)` | `steam:appdetails` | `(appId, 'portuguese', 'BR')` → `{ ok: true, fromCache, data } \| { ok: false, error }` | `store.steampowered.com/api/appdetails`. `data` é o objeto `data` cru da Steam. Cache em memória de 6 h por `appId:lang:cc`. | [main.js:2678](../electron/main.js#L2678) |
| `steam.searchDetails(query, lang, cc)` | `steam:search-details` | `(nome, lang, cc)` → `{ ok: true, appId, match, fromCache, data } \| { ok: false, error }` | Busca em `storesearch` e só aceita título **idêntico** depois de normalizar (sem acento nem pontuação). Depois chama `appdetails` com o mesmo cache. | [main.js:2826](../electron/main.js#L2826) |
| `youtube.officialTrailer(gameName)` | `youtube:official-trailer` | `(string)` → `{ ok: true, videoId, title, channel, fromCache } \| { ok: false, error }` | Baixa o HTML de `youtube.com/results`, lê `ytInitialData` e pontua os títulos (por exemplo, "official trailer" e canal de publisher). Cache de 24 h. | [main.js:2873](../electron/main.js#L2873) |

### SteamGridDB — `arenaAPI.sgdb`

Todas as chamadas passam por `sgdbFetch` ([main.js:2705](../electron/main.js#L2705)), com `Authorization: Bearer <chave>` e cache de 24 h por path. A chave vem **só** de `STEAMGRIDDB_API_KEY` ou `VITE_STEAMGRIDDB_KEY` no ambiente ([main.js:2700](../electron/main.js#L2700)). Sem ela, todo canal devolve `ok: false` com o erro `SteamGridDB não configurado`. As listas são ordenadas por `score` e depois por `upvotes`, e todas pedem `nsfw=false&humor=false`.

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `sgdb.grids(gameId)` | `sgdb:grids` | (envia `{ gameId }`) → `{ ok, grids: [...], error? }` | Grids de 600×900 do jogo na SGDB. **Sem uso no renderer.** | [main.js:2719](../electron/main.js#L2719) |
| `sgdb.logo(gameId)` | `sgdb:logo` | (envia `{ gameId }`) → `{ ok, url \| null, error? }` | Melhor logo. Usado para os logos dos emuladores ([emulatorArtwork.js:86](../src/lib/emulatorArtwork.js#L86)). | [main.js:2735](../electron/main.js#L2735) |
| `sgdb.icon({ steamAppId, query, gameId })` | `sgdb:icon` | → `{ ok, url \| null, sgdbId?, error? }` | Resolve o id (`gameId`, depois `/games/steam/<appid>`, depois autocomplete) e escolhe o melhor ícone, descartando `.ico`. **Sem uso no renderer.** | [main.js:2755](../electron/main.js#L2755) |
| `sgdb.hero({ steamAppId, query })` | `sgdb:hero` | → `{ ok, url \| null, error? }` | Banner de 1920×620 ou 3840×1240, só estático. Dá preferência a resultado `verified` na busca por nome. Usado no banner de Downloads ([DownloadsPage.jsx:25](../src/pages/DownloadsPage.jsx#L25)). | [main.js:2783](../electron/main.js#L2783) |
| `sgdb.search(query)` | `sgdb:search` | (envia `{ query }`) → `{ ok, gameId \| null, error? }` | Autocomplete, preferindo `verified`. **Sem uso no renderer.** | [main.js:2810](../electron/main.js#L2810) |
| `sgdb.gameAssets({ steamAppId, query })` | `sgdb:game-assets` | → `{ ok: true, gameId, game, hero, logo, cover }` (os três valores `null` se não achar) `\| { ok: false, hero: null, logo: null, cover: null, error }` | Busca hero, logo e grid em paralelo (`allSettled`). **Sem uso no renderer.** | [main.js:2919](../electron/main.js#L2919) |

### Lojas de PC — `arenaAPI.lojas`

Steam, Epic, EA, Ubisoft, Battle.net e Xbox tratados como "consoles" ([lojas-pc.js](../electron/lojas-pc.js)). O launcher só **lê** o que os clientes das lojas guardam no PC. Para jogar ou instalar, chama o link do próprio cliente. Estado em `userData\lojas-pc.json` (`{ steamId }`).

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `lojas.listar(loja)` | `lojas:listar` | (`'steam' \| 'epic' \| 'ea' \| 'ubisoft' \| 'battlenet' \| 'xbox'`) → `{ disponivel, jogos }` (formatos abaixo); loja desconhecida dá `{ disponivel: false, jogos: [] }` | Lê registro, manifestos ou PowerShell conforme a loja. Fontes abaixo. | [main.js:2661](../electron/main.js#L2661) → [lojas-pc.js:410](../electron/lojas-pc.js#L410) |
| `lojas.abrir(pedido)` | `lojas:abrir` | (`{ loja, acao: 'jogar' \| 'instalar', id }`) → `{ ok: boolean }` | Valida o `id` pelo formato de cada loja e abre o link do cliente (lista abaixo). | [main.js:2662](../electron/main.js#L2662) → [lojas-pc.js:500](../electron/lojas-pc.js#L500) |
| `lojas.capasSteam(ids)` | `lojas:capas-steam` | `(appid[])` → `{ [appid]: { capas: [url], banners: [url] } }` | `IStoreBrowseService/GetItems` em lotes de 100 (capa 2x e normal). Descarta a `portrait.*` que a Steam gera sozinha. | [main.js:2670](../electron/main.js#L2670) → [lojas-pc.js:446](../electron/lojas-pc.js#L446) |
| `lojas.steamConectar()` | `lojas:steam-conectar` | `()` → `{ ok: true, steamId } \| { ok: false, motivo }` | Login Steam via OpenID no navegador, com retorno em servidor local. Ver fluxo e valores de `motivo` abaixo. | [main.js:2671](../electron/main.js#L2671) → [lojas-pc.js:561](../electron/lojas-pc.js#L561) |
| `lojas.steamDesconectar()` | `lojas:steam-desconectar` | `()` → `{ ok: true }` | Grava `{}` em `lojas-pc.json`. | [main.js:2672](../electron/main.js#L2672) → [lojas-pc.js:629](../electron/lojas-pc.js#L629) |

Formato de `jogos` no `listar`, por loja:

| Loja | Resposta | Cada item de `jogos` |
|---|---|---|
| `steam` | `{ disponivel, steamId, jogos }` | `{ id, nome, instalado, baixando, tamanho }` |
| `epic` | `{ disponivel, jogos }` | `{ id: 'ns:item:app', itemId, nome, capa, instalado, baixando }` |
| `ea`, `ubisoft`, `battlenet`, `xbox` | `{ disponivel, jogos }` | `{ id, nome, instalado: true, baixando: null }` |

De onde o `listar` lê:
- Steam: `libraryfolders.vdf` e `appmanifest_*.acf`. Sem conta conectada, devolve a lista vazia.
- Epic: `Manifests\*.item` e `Catalog\catcache.bin`.
- EA, Ubisoft, Battle.net e Xbox: só o que está instalado (Uninstall/registro, `product.db`, `Get-AppxPackage`), com cache de 20 s.

Como o `abrir` chama cada cliente:
- Links `steam://`, `com.epicgames.launcher://`, `origin2://`, `uplay://` e `battlenet://`.
- Battle.net: `Battle.net.exe --exec="launch X"`.
- Xbox: `explorer shell:AppsFolder\<AUMID>`.

**Como funciona** (login Steam via OpenID num servidor local):
1. `conectarSteam` encerra um login anterior ainda aberto (`motivo: 'substituido'`) e gera `estado = randomUUID()`.
2. Sobe um `http.createServer` em `127.0.0.1` numa porta aleatória (`listen(0)`). Ele só responde a `/steam?estado=<uuid>`, e o resto recebe 404.
3. Abre no navegador (via `shell.openExternal`) `steamcommunity.com/openid/login` com `return_to=http://127.0.0.1:<porta>/steam?estado=<uuid>` e `realm=http://127.0.0.1:<porta>/`. A senha nunca passa pelo launcher.
4. Na volta, `openid.mode=cancel` dá `cancelado`. Senão, `confirmarNaSteam` ([lojas-pc.js:539](../electron/lojas-pc.js#L539)) exige `mode=id_res`, um `return_to` idêntico e um `claimed_id` com SteamID de 17 dígitos. Depois reenvia os parâmetros à Steam com `check_authentication` e só aceita `is_valid:true`.
5. Grava o `steamId` em `lojas-pc.json`, responde uma página HTML ("Steam conectada"), traz a janela do launcher para a frente (`aoVoltar`) e fecha o servidor.
6. Valores de `motivo` na falha:
   - `cancelado`: a pessoa cancelou na Steam.
   - `nao_confirmado`: a Steam não confirmou a assinatura.
   - `tempo`: passaram 5 min sem resposta.
   - `servidor`: o servidor local deu erro.
   - `navegador`: o navegador não abriu.
   - `substituido`: um novo login começou antes deste terminar.


## Downloads e instalação de jogos

O renderer decide **o que** baixar: consulta o catálogo por RPC no Supabase, monta as opções e chama `window.arenaAPI.download.start(opts)`. O main faz o resto. Valida o disco, troca o link de página de hoster por um link direto, baixa por HTTP com várias conexões Range (ou por torrent, num sidecar libtorrent), mantém a fila viva entre reinícios e, no fim, extrai com 7-Zip e instala: ROM em `roms/<console>`, jogo de PC na pasta escolhida com atalho `.lnk`. O progresso volta por eventos `dl:*`. Quando o main precisa de algo que só a licença consegue pedir (link renovado, link novo da SteamRIP, cookie do ROM Depot), ele manda um evento com ticket e espera a resposta por `dl:provide-refresh`.

### Métodos

Bridge em [preload.js:106](../electron/preload.js#L106) (`download`) e [preload.js:170](../electron/preload.js#L170) (`hoster`).

| Método (`arenaAPI.download…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `start(opts)` | `dl:start` | `opts` → snapshot do job, ou objeto de erro/cancelado (ver [Formatos](#formatos)) | Valida destino e espaço, resolve o hoster, cria o job HTTP ou torrent, registra o pós-processo e a entrada em downloads-pendentes | [main.js:3371](../electron/main.js#L3371) → `iniciarDownload` [main.js:3383](../electron/main.js#L3383) |
| `cancelStart(inicioId)` | `dl:cancel-start` | `string` → `boolean` (`false` = esse começo já acabou) | Aborta um `start` que ainda está resolvendo o servidor (linha "Começando download…") | [main.js:247](../electron/main.js#L247) |
| `onStartStatus(cb)` | evento `dl:start-status` | `cb({ id, texto })` → unsubscribe | Texto da linha provisória enquanto o `start` não volta | emitido em [main.js:241](../electron/main.js#L241) |
| `setComfort(ativo)` | `dl:comfort` | `boolean` → `boolean` | Liga/desliga o modo Comfort (conexões em dobro em alguns hosters) e repassa a `controle.perfis.setComfort` | [main.js:3295](../electron/main.js#L3295) |
| `pause(id)` | `dl:pause` | `id` → `undefined` | Torrent → `tdl.pause`; HTTP → `dl.pause` + checkpoint imediato em downloads-pendentes | [main.js:3865](../electron/main.js#L3865) |
| `resume(id)` | `dl:resume` | `id` → `undefined` | Retoma, ou devolve à fila se o slot estiver ocupado | [main.js:3873](../electron/main.js#L3873) |
| `cancel(id)` | `dl:cancel` | `id` → `undefined` | Aborta os workers, fecha e apaga o `.part` e emite `dl:canceled` | [main.js:3874](../electron/main.js#L3874) |
| `clear(id)` | `dl:clear` | `id` → `boolean` | Tira da memória um job encerrado; recusa `active`/`paused`/`queued`; emite `dl:canceled` | [main.js:3875](../electron/main.js#L3875) |
| `list()` | `dl:list` | — → `snapshot[]` | Jobs HTTP + torrent em memória, incluindo os restaurados da sessão anterior | [main.js:3876](../electron/main.js#L3876) |
| `onProgress` / `onDone` / `onCanceled` | eventos | `cb(snapshot)` → unsubscribe | Ver [eventos](#eventos) | — |
| `onNeedRefresh` / `onNeedSteamrip` / `onNeedRomdepot` | eventos | `cb(pedido)` → unsubscribe | Pedidos com ticket (ver [renovação](#como-funciona-renovação-de-link-ticket)) | — |
| `provideRefresh(ticket, resultado)` | `dl:provide-refresh` | `(string, {url} ou {cookie,userAgent} ou null)` → `boolean` (`false` = ticket vencido) | Entrega a resposta de um `dl:need-*` | [main.js:255](../electron/main.js#L255) |
| `arenaAPI.hoster.resolve(url)` | `hoster:resolve` | `url` → `{ ok:true, ...resultado do resolver }` ou `{ ok:false, error }` | Só para debug ([DevTestDownloads.jsx:56](../src/components/settings/DevTestDownloads.jsx#L56)). No fluxo normal a resolução acontece dentro do `dl:start` | [main.js:3162](../electron/main.js#L3162) |

Quem chama `start`: [GameDetailsModal.jsx:453](../src/components/modals/GameDetailsModal.jsx#L453) (jogo de PC/"PS5"), [GamesModal.jsx:1375](../src/components/library/GamesModal.jsx#L1375) (jogo de console da loja externa), [GamesModal.jsx:1466](../src/components/library/GamesModal.jsx#L1466) (jogo de console do catálogo), [SystemInstallPage.jsx:316](../src/pages/SystemInstallPage.jsx#L316) (pacote base, `kind:'core'`) e [DevTestDownloads.jsx:73](../src/components/settings/DevTestDownloads.jsx#L73) (`kind:'test'`). Download de emulador não passa por `dl:start`: `emulator:download` chama `dl.enqueue` direto ([main.js:1949](../electron/main.js#L1949)), mas usa os mesmos eventos.

### Eventos

Os três `dl:need-*` não aparecem numa busca por `.send('dl:need-…')` porque saem do helper `pedeAoRenderer(evento, contexto)` ([main.js:160](../electron/main.js#L160)), que faz `mainWindow.webContents.send(evento, { ticket, ...contexto })` na [linha 172](../electron/main.js#L172).

| Evento | Quando é emitido | Payload | Emitido em |
|---|---|---|---|
| `dl:progress` | A cada 200 ms com o job ativo e em toda mudança de estado (fila, pausa, espera de 429, erro). Torrent: a cada 1 s (poll). Também nas fases do pós-processo: `state:'extracting'` com o `percent` do 7z e `state:'finalizing'` com `statusMessage` | snapshot | [main.js:3878](../electron/main.js#L3878) (HTTP), [3885](../electron/main.js#L3885) (torrent), [3968](../electron/main.js#L3968) (extraindo), [4312](../electron/main.js#L4312) / [4327](../electron/main.js#L4327) / [4345](../electron/main.js#L4345) (finalizando), [4437](../electron/main.js#L4437) / [4498](../electron/main.js#L4498) / [4524](../electron/main.js#L4524) (erro) |
| `dl:done` | Fim visível. Pós-processo concluído (`state:'done'`) ou falha de download, extração ou instalação (`state:'error'`). Não sai quando os bytes terminam, só depois do `handleFinished` | snapshot (+ `errorRaw`, `antivirus` na falha HTTP) | [main.js:3941](../electron/main.js#L3941) (sem pós-processo), [4424](../electron/main.js#L4424) (sucesso), [4442](../electron/main.js#L4442) (erro no pós-processo), [4499](../electron/main.js#L4499) (falha HTTP), [4525](../electron/main.js#L4525) (falha torrent), [4169](../electron/main.js#L4169) / [4194](../electron/main.js#L4194) (emulador) |
| `dl:canceled` | `cancel`, `clear`, cancelamento de job ainda na fila, e quando o fallback anti-corrupção troca o job por outro | snapshot | [main.js:4548](../electron/main.js#L4548) (HTTP), [3893](../electron/main.js#L3893) (torrent), [4281](../electron/main.js#L4281) (fallback) |
| `dl:start-status` | Durante o `dl:start`, quando o link da SteamRIP é trocado | `{ id: inicioId, texto }` | [main.js:241](../electron/main.js#L241), chamado em [3621](../electron/main.js#L3621) e [3626](../electron/main.js#L3626) |
| `dl:need-refresh` | Link assinado `dl.arenalauncher.com.br` vencendo ou vencido, ou link da loja com `renovavel.storeGameId` | `{ ticket, linkAssinado }` ou `{ ticket, storeGameId }` | `pedeAoRenderer` via [main.js:175](../electron/main.js#L175); chamadores [181](../electron/main.js#L181), [425](../electron/main.js#L425), [3743](../electron/main.js#L3743). Timeout 20 s |
| `dl:need-steamrip` | Jogo com `opts.steamrip`: o hoster não resolveu, ou o arquivo deu 404/410 ou 429 em série antes do 1º byte | `{ ticket, storeGameId, falhou: string[], evitar: string[] }` | [main.js:3595](../electron/main.js#L3595). Timeout 60 s |
| `dl:need-romdepot` | Link `theromdepot.com/api/download/…`: no start, na retomada e em 401/403 | `{ ticket, gameId, renovar: true }` | [main.js:196](../electron/main.js#L196). Timeout 30 s |

O renderer escuta tudo num `useEffect` só, em [App.jsx:658](../src/components/layout/App.jsx#L658). `onProgress` faz upsert no `useDownloadJobsStore` ([downloadJobsStore.js:4](../src/store/downloadJobsStore.js#L4)). `onDone` gera a notificação, `trackEvent('download_completed'|'download_failed')`, `upsertDownloadJob` e, em erro, `reportBrokenLink`. `onCanceled` remove a linha e registra `download_canceled`. Na montagem, o `list()` recupera os jobs que já estavam no main. `RD()` registra os três provedores de renovação.

### Formatos

**`opts` do `dl:start`.** Lido em `iniciarDownload` ([main.js:3383](../electron/main.js#L3383)):

```js
{
  url: string,              // http(s)://, magnet:?xt=… ou URL terminando em .torrent
  destPath: string,         // ABSOLUTO e obrigatório; arquivo final (o .part fica ao lado)
  label: string,
  meta: {                   // volta intacto em todo snapshot
    kind: 'game' | 'ps5' | 'core' | 'test',   // 'emulator' vem do emulator:download
    gameId, gameName, consoleSlug, size,      // size = total_size do catálogo (checagem de espaço)
    thumbUrl, romsConsoleDir, source: 'http' | 'r2' | 'torrent', hoster, analyticsJobId,
    sourceKind?, sourceLabel?,                // só no modal de PC
  },
  headers?: object,         // headers extras do GET (nenhum caller do src/ manda)
  extractTo?: string,       // existe = há pós-processo (extrair + instalar)
  deleteArchive?: boolean,  // padrão true
  password?: string,        // senha do pacote → 7z -p
  romInstall?: { romsConsoleDir, consoleSlug, expectedName, extensions? },
  ps5Install?: { installPath, romsPs5Dir, gameId, gameFolder, exePath },
  swap?: { from, to },      // aceito (main.js:4302), nenhum caller no src/
  renovavel?: { storeGameId },  // link da loja, renovável por get_store_download
  steamrip?:  { storeGameId },  // pode pedir link novo à SteamRIP se o hoster falhar
  inicioId?: string,        // id da linha provisória (cancelStart / dl:start-status)
}
```

O main acrescenta ao `meta`: `storageKind` (`'system'|'secondary'|'network'`), `storageDrive`, `storageBus?`, `diskParallelLimit?`, `extractedSize?` (medido no zip), `linkSteamrip`/`hoster` (quando o link foi trocado) e `romdepot?`.

**Retorno do `dl:start`.**
- Sucesso: snapshot do job, quase sempre com `state:'queued'`, porque o `start()` do job ainda está sondando quando o `enqueue` devolve. O `active` chega depois, por `dl:progress`. Torrent também volta em `queued`.
- Erro sem job criado: `{ id, state:'error', error, errorCode?, espaco?, label, meta }`, com `id` ∈ `storage-path-error`, `storage-write-error`, `install-path-error` (`errorCode:'PASTA_DE_OUTRO_JOGO'`), `storage-volume-error`, `disk-space-error`, `hoster-error`, `romdepot-error`. `espaco = { freeBytes, neededBytes, packageBytes, extractedBytes, totalBytes, drive }` ([main.js:3507](../electron/main.js#L3507)) abre o modal de espaço ([GamesModal.jsx:1207](../src/components/library/GamesModal.jsx#L1207)).
- Cancelado por `cancelStart`: `{ id: inicioId || 'start-cancelled', state:'cancelled', label, meta }` ([main.js:3377](../electron/main.js#L3377)).

**Snapshot** (`dl:progress`, `dl:done`, `dl:canceled`, `dl:list`). Montado em `DownloadJob.snapshot()` ([download-manager.js:616](../electron/download-manager.js#L616)):

```js
{
  id, label, meta,
  state: 'queued' | 'active' | 'paused' | 'done' | 'error' | 'canceled',
         // o main sobrepõe 'extracting' | 'finalizing' nos eventos do pós-processo
  size, bytes, percent /* 0..1 */, speed /* B/s, janela de 8 s */, eta /* s */,
  startedAt, error, errorCode, destPath, tempPath,
  bloqueioAntivirus,   // decidido no instante da falha
  pausadoAoFechar,     // job restaurado de outra sessão, ainda pausado
  avisoRetomada,       // "Não deu pra continuar agora…" quando a retomada é adiada
  aguardandoServidor,  // dentro de uma pausa de 429
  // só nos eventos do main:
  statusMessage?, errorRaw?, antivirus?
}
```

O snapshot de torrent é menor: `{ id, label, meta, state, size, bytes, percent, speed, eta, error, startedAt, destPath }` ([libtorrent-manager.js:274](../electron/libtorrent-manager.js#L274)).

**Pedido e resposta de renovação.**
- Pedidos: `{ ticket: 'rnv-<n>', linkAssinado }` ou `{ ticket, storeGameId }` (`dl:need-refresh`); `{ ticket, storeGameId, falhou, evitar }` (`dl:need-steamrip`, onde `evitar` hoje só pode conter `'gofile'`); `{ ticket, gameId, renovar: true }` (`dl:need-romdepot`).
- Resposta: `provideRefresh(ticket, { url })`, `provideRefresh(ticket, { cookie, userAgent })` ou `provideRefresh(ticket, null)`. O main só aceita objeto com `url` ou `cookie`; qualquer outra coisa vira `null` ([main.js:261](../electron/main.js#L261)).
- Dentro do motor, o `refreshUrl()` devolve `{ url, urlsExtras?, headers }`.

**Resultado de um resolver** (`resolveDownloadUrl`, [hosters/index.js:75](../electron/hosters/index.js#L75); é o que `hoster:resolve` devolve com `ok:true`):

```js
{ hoster, url, urlsExtras: [], rodizioMs?, segmentoBytes?, headers: {},
  maxParallel?, adaptive: bool, minParallel?, startParallel?, stallTimeoutMs?,
  streamStart: bool, streamFallback: bool, transporte: 'chromium' | null }
```

URL sem resolver vira passthrough (`hoster:'cloudflare'` para os domínios de [index.js:45](../electron/hosters/index.js#L45), `'direct'` para o resto).

### Como funciona: do clique ao `dl:done`

1. **Clique → RPC que devolve o link.**
   - *Jogo de PC/"PS5"* ([GameDetailsModal.jsx](../src/components/modals/GameDetailsModal.jsx)): ao abrir o modal, `supabase.rpc('get_store_download', { p_license_key, p_store_game_id })` ([GameDetailsModal.jsx:280](../src/components/modals/GameDetailsModal.jsx#L280)). `unwrapSignedLink` ([analytics.js:377](../src/lib/analytics.js#L377)) achata `data.assinado`. A lista de servidores sai de `sources[]` ordenado por `priority`, com `download_url` como "Padrão" ([GameDetailsModal.jsx:244](../src/components/modals/GameDetailsModal.jsx#L244)). No "Baixar" ([:363](../src/components/modals/GameDetailsModal.jsx#L363)) o modal libera a pasta no antivírus, monta o staging `<installPath>/_arena-staging-<rand>/<arquivo>.zip` e opts com `renovavel`, `steamrip`, `extractTo`, `password` e `ps5Install` ([:427](../src/components/modals/GameDetailsModal.jsx#L427)), e chama `startDownloadFlow` ([downloadStarter.js:55](../src/lib/downloadStarter.js#L55)). Esse helper cria a linha provisória `iniciando-<rand>` ("Começando download…"), passa o id como `inicioId`, remove a linha quando o `start` volta e, se o `start` devolver erro, gera a notificação `download_failed`.
   - *Jogo de console da loja externa* (`D._isExternalStoreGame`, [GamesModal.jsx:1314](../src/components/library/GamesModal.jsx#L1314)): `get_store_download` → `download_url`. O staging é `.arena-tmp/_arena-staging-<rand>/pacote.<ext>`. Opts com `renovavel`, `extractTo`, `romInstall` e `password` ([:1375](../src/components/library/GamesModal.jsx#L1375)).
   - *Jogo de console do catálogo*: `get_console_download({ p_license_key, p_game_id })` ([GamesModal.jsx:1264](../src/components/library/GamesModal.jsx#L1264)), com cache por jogo enquanto o modal está aberto. Um `start` por item de `files[]`. A URL é `download_url`, depois `files[i].url`, depois `buildBucketUrl(bucket, key)`. Se a URL/chave tem extensão de pacote (`zip|rar|7z|tar|gz`) ou há senha, vai para staging com `extractTo` + `romInstall`. Senão baixa direto em `roms/<console>/<nome>` sem pós-processo ([:1408-1496](../src/components/library/GamesModal.jsx#L1408)). Esse caminho não usa `startDownloadFlow`, `renovavel` nem `inicioId`.
   - Antes do `start`, o renderer emite `trackEvent('download_started')` + `upsertDownloadJob(id, { status:'started', … })` (RPC `download_job_upsert`, [analytics.js:225](../src/lib/analytics.js#L225)). Link ausente ou inválido (`isInvalidDownloadUrl`) → `reportBrokenLink` (RPC `report_broken_link`, [analytics.js:359](../src/lib/analytics.js#L359)) e o modal de "em atualização".
2. **`dl:start` abre um "começo" cancelável** (`abreInicio`, [main.js:214](../electron/main.js#L214)). Cada espera longa passa por `inicio.esperar(p, teto)` (teto padrão de 3 min, [main.js:212](../electron/main.js#L212)), que larga na hora se chegar `dl:cancel-start`.
3. **Validações antes de falar com o servidor** ([main.js:3401-3546](../electron/main.js#L3401)): `destPath` absoluto; `canWriteDir` em cada destino (pasta do arquivo, `extractTo`, `installPath`, `romsPs5Dir`); pasta de instalação dentro de outro jogo instalado (`PASTA_DE_OUTRO_JOGO`); classificação do volume (`system`/`secondary`/`network`); `statfs` com piso de `meta.size × 1,05`.
4. **Torrent ou HTTP.** `isTorrentURL` (magnet ou `.torrent`) → `tdl.enqueue({ magnetURI, destDir: dirname(destPath) })` ([main.js:3550](../electron/main.js#L3550)). O `LibtorrentManager` sobe o sidecar `hydra-python-rpc.exe` (JSON-RPC por stdio, porta livre, senha aleatória por sessão) e faz poll de `status` a cada 1 s, um torrent por vez ([libtorrent-manager.js:194](../electron/libtorrent-manager.js#L194)). O caminho HTTP segue abaixo.
5. **Resolução do hoster.** `detectHoster(url)` ([hosters/index.js:67](../electron/hosters/index.js#L67)) → `resolveDownloadUrl` ([main.js:3611](../electron/main.js#L3611)). Se falhar e o jogo tiver `opts.steamrip`, o main pede até 2 links novos por `dl:need-steamrip` ([main.js:3619](../electron/main.js#L3619)), atualiza o texto da linha por `dl:start-status` e troca `opts.url` pelo link novo. Daí em diante renovação, retomada e re-download partem dele. Falha definitiva → `{ id:'hoster-error' }`.
6. **`refreshUrl` do job**, em ordem de prioridade: hoster → re-resolve a página de origem (e tenta a SteamRIP se `morto`) ([main.js:3669](../electron/main.js#L3669)); ROM Depot → cookie novo, máx. 2 conexões ([3707](../electron/main.js#L3707)); link assinado `dl.arenalauncher.com.br` → `dl:need-refresh {linkAssinado}`, renovado na hora se faltam menos de 5 min ([3727](../electron/main.js#L3727)); `renovavel.storeGameId` → `dl:need-refresh {storeGameId}` ([3740](../electron/main.js#L3740)). Link direto comum fica sem `refreshUrl`.
7. **Ajustes de paralelismo:** Comfort ([3753](../electron/main.js#L3753), ver abaixo). Disco secundário que não é interno: o barramento é lido por PowerShell `Get-Partition | Get-Disk` ([3346](../electron/main.js#L3346)); se não for NVMe/SATA/SAS/…, limita a 4 workers e desliga a rampa adaptativa ([3770](../electron/main.js#L3770)).
8. **Checagem precisa de espaço:** se o pacote será extraído e não há folga de 20× ([3793](../electron/main.js#L3793)), `tamanhoDescompactado` ([zip-size.js:149](../electron/zip-size.js#L149)) lê só o diretório central do zip por Range (EOCD/ZIP64) e soma o tamanho descompactado. Necessário = (pacote + extraído) × 1,03; sem medição, 2× o pacote.
9. **Enfileira** com `dl.enqueue` ([main.js:3812](../electron/main.js#L3812)). O `DownloadManager` roda **1 download por vez** (`maxConcurrent = 1`, [download-manager.js:1607](../electron/download-manager.js#L1607)); os outros ficam `queued`. Com `extractTo`, grava `postProcess[id]`: `extractTo`, `deleteArchive`, `password`, `ps5Install`, `romInstall`, `originalUrl`, `origDestPath` e `headers` ([main.js:3833](../electron/main.js#L3833)). Também registra o staging no `staging-registry.json` e anota o job em downloads-pendentes (só HTTP, [3860](../electron/main.js#L3860)). Devolve o snapshot.
10. **Motor HTTP** (`DownloadJob`, [download-manager.js:430](../electron/download-manager.js#L430)):
    - **Sondagem:** `probeSize` faz GET `Range: bytes=0-0` (HEAD só como reserva) para descobrir tamanho e suporte a Range ([download-manager.js:350](../electron/download-manager.js#L350)). Com `streamStart` (gofile) não sonda: faz um GET limpo e, quando o `content-length` chega, fatia o resto em paralelo ([:1324](../electron/download-manager.js#L1324)).
    - **Segmentos:** pedaços de 16 MB. Nos jobs adaptativos encolhem até `size/(maxParallel×2)`, com piso de 2 MB e teto `segmentoBytes` ([:1116](../electron/download-manager.js#L1116)). Cada worker escreve no mesmo FD, no offset absoluto, sobre o `.part` pré-alocado (`truncate`). Não há merge no fim.
    - **Rampa adaptativa** (hoster com `adaptive:true`): começa em `startParallel` (padrão 4), sobe 4 conexões a cada 5 s enquanto o ganho passa de 8%, trava no platô, recua 8 com erros de CDN e re-explora após 30 s ([:763](../electron/download-manager.js#L763)).
    - **Resiliência por segmento** ([:1174](../electron/download-manager.js#L1174)): até 10 tentativas com backoff. Stall: sem bytes por `stallTimeoutMs` (8 s padrão). Teto de 45 s para os headers chegarem. 408/425/5xx são retentados. `range_mismatch` (o 206 tem que começar no byte pedido), `segment_short` e erros de disco transitórios também. Página HTML no lugar do binário é erro. Cada retry continua de `start + bytes`.
    - **429:** pausa o job inteiro, respeitando `Retry-After` ou backoff de 5 s a 60 s, e desiste após 10 min de espera ([:651](../electron/download-manager.js#L651)).
    - **Transporte `'chromium'`** (romsfun): troca só o transporte, via `net.request` com a partição `persist:arena-hosters` ([:265](../electron/download-manager.js#L265)).
    - **`urlsExtras`** (MegaDB): os segmentos se revezam entre vários links do mesmo arquivo ([:1042](../electron/download-manager.js#L1042)).
    - **Fim:** com todos os segmentos `done`, fecha o FD, renomeia `.part` → `destPath` e emite `finished` ([:1512](../electron/download-manager.js#L1512)). Uma falha final emite `failed` com `bloqueioAntivirus` calculado.
11. **Pós-processo** `handleFinished` ([main.js:3914](../electron/main.js#L3914)), ligado a `dl.on('finished')` e `tdl.on('finished')`. Ver [Extração e instalação](#extração-e-instalação).
12. **`dl:done`** → [App.jsx:662](../src/components/layout/App.jsx#L662). Com `state:'done'`: notificação "Pronto pra jogar", `download_completed` e `upsertDownloadJob(status:'completed', duração, velocidade média)`. Com `state:'error'`: `download_failed`, `upsertDownloadJob(status:'failed')` e `reportBrokenLink`. A falha HTTP ([main.js:4464](../electron/main.js#L4464)) antes consulta o Windows quando parece antivírus e oferece liberar a pasta (UAC) por diálogo nativo.

### Como funciona: renovação de link (ticket)

O main não tem cliente Supabase de propósito: a chave da licença fica no renderer. Por isso ele pede e espera.

1. Algo no motor precisa de link novo e chama `this.refreshUrl()`: link prestes a vencer (`expires`/`X-Amz-Expires` a menos de 2 min, [download-manager.js:1215](../electron/download-manager.js#L1215)), 401/403 num segmento ([:1450](../electron/download-manager.js#L1450)), 404/410 ou 5xx na sondagem ([:1048](../electron/download-manager.js#L1048)), 3 respostas 429 antes do 1º byte ([:661](../electron/download-manager.js#L661)), retomada após reinício ([:947](../electron/download-manager.js#L947)) ou rodízio do MegaDB a cada 90 s. `_renovaUrl` é single-flight (todos os workers esperam a mesma promise), vai no máximo 8 vezes por job (o rodízio não conta) e tem timeout de 60 s ([:998](../electron/download-manager.js#L998)).
2. Se o `refreshUrl` daquele job depende do renderer, ele chama `pedeAoRenderer(evento, contexto, timeout)` ([main.js:160](../electron/main.js#L160)). O helper cria o ticket `rnv-<n>`, guarda `{ resolve, timer }` em `pedidosDeRenovacao`, envia `evento` com `{ ticket, ...contexto }` e resolve `null` no timeout (20 s padrão) ou se não houver janela.
3. O renderer atende em `RD()` ([analytics.js:402](../src/lib/analytics.js#L402)), registrado em [App.jsx:661](../src/components/layout/App.jsx#L661):
   - `dl:need-refresh` com `linkAssinado` → RPC `renovar_link_download({ p_license_key, p_url })`. Com `storeGameId` → RPC `get_store_download({ p_license_key, p_store_game_id })` → `unwrapSignedLink(data).download_url`.
   - `dl:need-steamrip` → `OD()` ([downloadRefreshProviders.js:45](../src/lib/downloadRefreshProviders.js#L45)) → edge function `steamrip-link` com body `{ license_key, game_id, falhou, evitar }` → `{ ok, url, motivo }`. A própria edge function grava o link novo no catálogo.
   - `dl:need-romdepot` → `LD()` ([downloadRefreshProviders.js:4](../src/lib/downloadRefreshProviders.js#L4)) → edge function `romdepot-sessao` com body `{ license_key, game_id, renovar }` → `{ ok, cookie, user_agent }`.
4. O renderer responde `provideRefresh(ticket, { url } | { cookie, userAgent } | null)`. O main ([main.js:255](../electron/main.js#L255)) acha o ticket, cancela o timer e resolve. Resposta depois do timeout devolve `false` e é descartada.
5. Com URL nova, o job troca `url`, `urlsExtras` e `headers` no lugar e o worker retoma do mesmo offset (espera de 250 ms). Sem URL, o erro segue o caminho terminal normal. O cookie do ROM Depot nunca vai para o disco: `paraRetomar` tira o header `Cookie` ([download-manager.js:582](../electron/download-manager.js#L582)) e a retomada pede outro.

### Modo Comfort

O renderer manda `setComfort(licenseFlags.has_comfort)` sempre que a licença muda ([App.jsx:402](../src/components/layout/App.jsx#L402)). [ControllerPage.jsx:142](../src/pages/ControllerPage.jsx#L142) também usa o mesmo canal, porque o handler repassa o valor a `controle.perfis.setComfort`. O main só guarda o booleano `comfortAtivo` ([main.js:3293](../electron/main.js#L3293)). O efeito aparece em **cada novo `dl:start`**: se o resolver devolveu `maxParallel` e o hoster está em `COMFORT_DOBRA = {gofile, fuckingfast, datanodes}` ([main.js:3294](../electron/main.js#L3294)), `maxParallel` dobra ([main.js:3753](../electron/main.js#L3753)). Fica assim: espelho do gofile 8 → 16, API do gofile 6 → 12, fuckingfast 8 → 16, datanodes 4 → 8. Não muda jobs em andamento nem os restaurados (que guardam o `maxParallel` antigo em `paraRetomar`). O limite de disco externo vem depois e corta para 4 do mesmo jeito. Buzzheavier, MegaDB e mediafire não mudam: eles já sobem sozinhos pela rampa adaptativa.

### Pausa, retomada e persistência entre reinícios

- **Pausa/retomada na sessão:** `pause` aborta os workers (o `AbortController` corta as requisições), guarda o que cada segmento já gravou e libera o slot para o próximo da fila ([download-manager.js:1709](../electron/download-manager.js#L1709)). `resume` recomeça a rampa adaptativa do `startParallel` e redespacha só o que falta. Em fila cheia, o job volta para `queued`.
- **Persistência** ([downloads-pendentes.js](../electron/downloads-pendentes.js), arquivo `userData/downloads-pendentes.json`, [main.js:404](../electron/main.js#L404)). Cada `dl:start` HTTP grava `{ params: job.paraRetomar(), origem: { url, renovavel, headers, romdepotGameId }, post, foto }` ([main.js:435](../electron/main.js#L435)). A cada 10 s, e em todo `pause`, `checkpointDownloads` grava a foto (`{ size, ranges, tempPath, segments:[{start,end,bytes}], url }`) só depois de `fd.datasync()` ([main.js:454](../electron/main.js#L454), [download-manager.js:596](../electron/download-manager.js#L596)). No `before-quit` sai uma última foto síncrona ([main.js:478](../electron/main.js#L478)). A escrita é atômica (`.tmp` + `rename`). Torrent e o retry de 1 conexão ficam de fora.
- **Boot:** `restaurarDownloadsPendentes` ([main.js:494](../electron/main.js#L494), chamado em [main.js:851](../electron/main.js#L851)) recria cada job **pausado** com o mesmo id (`dl.restaurar`, [download-manager.js:1638](../electron/download-manager.js#L1638)). A foto só vale se o `.part` ainda tem o tamanho dela. O `refreshUrl` é remontado a partir da origem (`refreshUrlDaOrigem`, [main.js:411](../electron/main.js#L411)), o `postProcess` é restaurado e o staging entra em `stagingManter`, para a varredura de órfãos não apagá-lo.
- **Retomar um restaurado:** `_preparaRetomada` ([download-manager.js:926](../electron/download-manager.js#L926)) renova a URL, sonda de novo e só reabre o `.part` com `r+` se o servidor tiver o **mesmo tamanho e Range**. Arquivo diferente ou `.part` divergente → recomeça do zero. Servidor fora → evento `adiado` e o job volta a pausado com `avisoRetomada`.
- A entrada sai do arquivo em `finished`/`failed`/`canceled` ([main.js:3882](../electron/main.js#L3882)). `finished` acontece **antes** da extração: se o app fechar extraindo, o staging é varrido no boot seguinte.

### Extração e instalação

`handleFinished` ([main.js:3914](../electron/main.js#L3914)) roda nesta ordem:

1. **Sem `postProcess`:** `pacoteComNomeDeRom` ([rom-installer.js:467](../electron/rom-installer.js#L467)) confere se um "ROM" (`.iso`, `.nsp`…) é na verdade zip/rar/7z. Se for, move para um staging e monta o pós-processo. Se não for, registra no índice `instalados` e envia `dl:done` direto ([main.js:3941](../electron/main.js#L3941)).
2. `correctArchiveExtension` renomeia pela assinatura (magic bytes), e `detectArchiveType` ([extractor.js:97](../electron/extractor.js#L97)) reconhece zip, rar4/5, 7z e gz. **Quem decide extrair é o chamador:** com `extractTo`, sempre tenta ([main.js:4042](../electron/main.js#L4042)). Exceções: arcade (`CONSOLES_ARCADE`, o zip é a ROM) e imagem de disco detectada por `assinaturaDeDisco` (move direto como ROM, [main.js:4026](../electron/main.js#L4026)).
3. **Validação de tamanho:** só para arquivos que não são pacote reconhecido. O limiar é 99% do `Content-Length` declarado, ou 50% do tamanho do catálogo ([main.js:4081](../electron/main.js#L4081)).
4. **Extração** por `extractArchive` → `extractWith7z` ([extractor.js:380](../electron/extractor.js#L380), [:199](../electron/extractor.js#L199)). O processo é `7z x -y -aoa -bsp1 -bse1`, com stdin fechado. O binário é escolhido nesta ordem ([extractor.js:67](../electron/extractor.js#L67)): 7-Zip completo empacotado (`electron/bin/7z/7z.exe`, que vira `resources/bin/7z` no build), o 7z do RetroBat (`registerArena7z`), o 7-Zip do sistema e, por último, o `7za` reduzido do `7zip-bin` (sem RAR). Detalhes:
   - `-p<senha>` se houver senha.
   - Repack de PS5 ou ROM exclui créditos da raiz: `-x!*.url`, `*.txt`, `*.nfo`, `*.htm`, `*.html`.
   - Progresso pelo `%` do stdout → `dl:progress` com `state:'extracting'`.
   - Watchdog de 30 min sem saída (`ARENA_EXTRACT_IDLE_MS`).
   - Códigos de erro: `NOT_ARCHIVE`, `ARCHIVE_PASSWORD`, `ARCHIVE_CORRUPT`.
   - `extract-zip` e `node-7z` estão no `package.json`, mas o código não usa nenhum dos dois.
5. **Erros de extração:**
   - `NOT_ARCHIVE` (ou extensão não reconhecida) com `romInstall` → o arquivo é tratado como ROM solta.
   - `ARCHIVE_CORRUPT` em download HTTP → **fallback anti-corrupção**: apaga o arquivo, re-resolve o hoster (ou pede o cookie do ROM Depot), enfileira o mesmo jogo com `singleConn:true` e emite `dl:canceled` para o job antigo ([main.js:4247](../electron/main.js#L4247)). Se corromper de novo em 1 conexão, a mensagem manda trocar o servidor.
6. **Instalação:**
   - `emulatorUpdate` / `emulatorInstall` → `emulator-manager`.
   - `swap` → troca de pasta.
   - **`ps5Install`** → `finalizePs5Install` ([ps5-installer.js:162](../electron/ps5-installer.js#L162)). Classifica o repack em "embrulhado" (pastas) ou "plano" (arquivos soltos; cria `gameFolder`). Recusa sobrescrever outro jogo, move para `installPath` (com cópia se for `EXDEV`), procura o `exePath`, cria `roms/ps5/<gameId>.lnk` e apaga o staging. Depois `instalados.registrar(tipo:'exe')` ([main.js:4334](../electron/main.js#L4334)).
   - **`romInstall`** → `finalizeRomInstall` ([rom-installer.js:230](../electron/rom-installer.js#L230)). Varre o staging, preserva jogo-pasta (ex.: PS3), filtra por extensões do console e move para `romsConsoleDir`. Nenhum arquivo movido é erro. Registra **cada** arquivo em `instalados` ([main.js:4375](../electron/main.js#L4375)).
   - Sem finalizador → apaga o pacote e a pasta de staging (prefixo `_`).
7. Sucesso → `stagingUnregister` + `dl:done {state:'done'}`. Erro → `purgeStaging` (apaga pacote e staging, só pastas `_arena-staging-*`), `dl:progress` + `dl:done {state:'error'}`, e diálogo nativo quando é `ps5Install`.

Limpeza de staging: pastas `_arena-staging-*` ficam ocultas (`attrib +h +s`, [download-manager.js:33](../electron/download-manager.js#L33)) e registradas em `userData/staging-registry.json` ([main.js:348](../electron/main.js#L348)). O boot varre as órfãs ([main.js:379](../electron/main.js#L379)), poupando as dos downloads restaurados.

### Hosters

Registro em [hosters/index.js:27](../electron/hosters/index.js#L27); `match()` é por substring do domínio. Os clientes de apoio:
- [net-client.js](../electron/hosters/net-client.js): `net` do Electron (stack de rede do Chromium, passa o fingerprint TLS que o Cloudflare desafia), com a partição `persist:arena-hosters`.
- [browser-resolve.js](../electron/hosters/browser-resolve.js): `BrowserWindow` oculta e sandboxed que carrega a página, deixa o desafio resolver e roda um extrator JS em loop até achar o link ou dar timeout.
- [http-client.js](../electron/hosters/http-client.js): `node:https` sem seguir redirect, hoje usado só pelo MegaDB.
- [html.js](../electron/hosters/html.js): `achaAncoras`, que lista os `<a>` com entidades decodificadas e href absoluto.

| Hoster | Domínios | Como resolve o link direto | Arquivo |
|---|---|---|---|
| buzzheavier | `buzzheavier.com`, `bzzhr.to`, `bzzhr.co` | **net (Chromium)**: GET da página com `Referer` da própria origem (anti-hotlink) → regex do `hx-get=".../download?t=<token>"` → GET `/download` com `hx-request` → header `hx-redirect` (CDN `ts.<domínio>/d/…`). 2 tentativas, depois **navegador oculto** (3 × 45 s) com extrator que faz o `fetch` do `hx-get`. 404/410 sem `cf-mitigated` = link morto. Retorna `maxParallel 32`, `adaptive`, `minParallel 4` | [buzzheavier.js:180](../electron/hosters/buzzheavier.js#L180) |
| gofile | `gofile.io` | Sem `GOFILE_TOKEN` e sem senha (`#senha` na URL): **espelho** `gofilecdn.eu.cc/<id>`, sem API. Antes, GET de 1 byte com teto de 3,5 s: 429 com "1027" (cota) → erro `espelhoFora`. Retorna `streamStart`, `adaptive` 1→8 e `stallTimeoutMs 45000`. Com token ou senha: **API** `api.gofile.io` (guest token via `POST /accounts`, cacheado em `userData/gofile-guest-token.json`; `X-Website-Token` = SHA-256 que usa o segredo definido em [gofile.js:21](../electron/hosters/gofile.js#L21); `GET /contents/<id>` recursivo) → link + header `Cookie: accountToken=…`, `adaptive` 1→6. Token premium opcional pela env `GOFILE_TOKEN` ([gofile.js:31](../electron/hosters/gofile.js#L31)) | [gofile.js:287](../electron/hosters/gofile.js#L287) |
| datanodes | `datanodes.to` | **API/form**: `POST https://datanodes.to/download` com `op=download2&id=<code>` e cookie `lang=english` → JSON `{url}`. `maxParallel 4` | [datanodes.js:21](../electron/hosters/datanodes.js#L21) |
| mediafire | `mediafire.com` | **Scraping HTML** (`fetch`): link `?dkey=` seguido até `download<N>.mediafire.com`, ou o link dinâmico direto. `adaptive` 4→16 | [mediafire.js:45](../electron/hosters/mediafire.js#L45) |
| pixeldrain | `pixeldrain.com` (`/u/<id>`) | HEAD no proxy `cdn.pixeldrain.eu.cc/<id>` (5 s) → 8 conexões. Senão, API oficial `pixeldrain.com/api/file/<id>?download` → 4 conexões | [pixeldrain.js:50](../electron/hosters/pixeldrain.js#L50) |
| fuckingfast | `fuckingfast.co`, `fuckingfast.net` | **net (Chromium)** + regex `window.open("…/dl/…")`; fallback **navegador oculto** lendo o HTML já renderizado. `maxParallel 8` | [fuckingfast.js:77](../electron/hosters/fuckingfast.js#L77) |
| rootz | `rootz.so` (`/d/<id>`) | **API** `GET www.rootz.so/api/files/download-by-short/<id>` → `data.url`. `maxParallel 8` | [rootz.js:15](../electron/hosters/rootz.js#L15) |
| vikingfile | `vikingfile.com` | **Scraping HTML** (`fetch`): regex de link direto ou `<form action>`. Captcha = erro. `maxParallel 4` | [vikingfile.js:23](../electron/hosters/vikingfile.js#L23) |
| blueroms | `blueroms.ws` (exceto `files.blueroms.ws`) | **Scraping em 2 saltos**: `/game/<console>/<slug>` → `/download/<token>` → `<a>` para `files.blueroms.ws` (`?expires&sig`, ~2 h). O CDN não honra Range: vira 1 conexão, sem retomada, `stallTimeoutMs 45000` | [blue.js:127](../electron/hosters/blue.js#L127) |
| romsns | `romsns.net` | **Scraping HTML**: `<a>` com o texto exato "Download ROM" e host externo (ignora o `<button>` de anúncio) | [romsns.js:50](../electron/hosters/romsns.js#L50) |
| coolrom | `coolrom.com` (exceto `dl.coolrom.com`) | **Scraping HTML**: `<a>` para `dl.coolrom.com`. O prazo fica no path (minutos), então só existe renovação reativa, no 403 | [coolrom.js:63](../electron/hosters/coolrom.js#L63) |
| romsfun | `romsfun.com` (exceto `romsfast.com`) | URL base → tabela de variantes por **net**. A página da variante abre em **navegador oculto**, que espera o script revelar `#download-button` (contagem de 7 s + admin-ajax) e lê o href `sto.romsfast.com`. O download usa `transporte:'chromium'` | [romsfun.js:105](../electron/hosters/romsfun.js#L105) |
| megadb | `megadb.net` | GET da página com `Referer: steamrip.com` → regex `finalDownloadUrl` (`?pt=`) → espera 11 s (o servidor confere o contador) → GET `?pt=` → 302 `location`. Principal por net, com reserva `node:https`; 3 extras em paralelo por `node:https` com cookie manual. Retorna `urlsExtras`, `rodizioMs 90000`, `segmentoBytes 4 MB`, `adaptive` 24–48 (início 32) | [megadb.js:100](../electron/hosters/megadb.js#L100) |
| *(passthrough)* | R2 (`.r2.dev`, `.r2.cloudflarestorage.com`, `pub-`), `dl.arenalauncher.com.br`, `.workers.dev`, `.pages.dev`, `fafda.to`, shards `store-*` do gofile, CDN da Steam/SteamGridDB, e qualquer URL que não case | Sem resolução: a URL já é direta (`hoster:'cloudflare'` ou `'direct'`). `dl.arenalauncher.com.br` é renovado pelo main (link assinado) | [index.js:101](../electron/hosters/index.js#L101) |
| *(The ROM Depot, tratado no main)* | `theromdepot.com/api/download/…` | Não é resolver: o link é fixo e só abre com o cookie da sessão, pedido por `dl:need-romdepot`. Máx. 2 conexões | [main.js:191](../electron/main.js#L191) |
| *(torrent)* | `magnet:` ou `*.torrent` | Sidecar libtorrent (`hydra-python-rpc.exe`), ver ponto 1 abaixo | [libtorrent-manager.js:271](../electron/libtorrent-manager.js#L271) |

### Pontos de atenção (encontrados no código)

1. **Torrent não tem binário.** `LIBT_BINARY` aponta para `electron/binaries/hydra-python-rpc/hydra-python-rpc.exe` ([main.js:266](../electron/main.js#L266)). A pasta não existe no fonte, o `electron-builder.yml` exclui `electron/binaries/**` sem pôr em `extraResources`, e o build publicado também não traz o executável. Todo magnet ou `.torrent` falha em [libtorrent-manager.js:82](../electron/libtorrent-manager.js#L82).
2. **Retomar torrent manda URL vazia.** `resume` usa `e.snap.meta?.magnetURI`, que ninguém preenche ([libtorrent-manager.js:352](../electron/libtorrent-manager.js#L352) × [main.js:3551](../electron/main.js#L3551)).
3. **Cancelar durante a extração não para o 7z.** O botão Cancelar aparece em `extracting` ([DownloadJobRow.jsx:40](../src/components/downloads/DownloadJobRow.jsx#L40)). `dl:cancel` num job já `done` emite `dl:canceled` e a linha some, mas o `handleFinished` continua e depois manda `dl:done` ([main.js:4424](../electron/main.js#L4424)), e a linha volta como concluída. A API também aceita `clear` num job em extração (a UI não oferece), porque `'extracting'`/`'finalizing'` nunca são estados do job ([download-manager.js:1760](../electron/download-manager.js#L1760)).
4. **`clear` conta como cancelamento.** Ele emite `canceled` ([download-manager.js:1762](../electron/download-manager.js#L1762), [libtorrent-manager.js:378](../electron/libtorrent-manager.js#L378)), e o renderer registra `download_canceled` + `upsertDownloadJob(status:'canceled')` para downloads que tinham terminado ([App.jsx:729](../src/components/layout/App.jsx#L729)).
5. **`reportBrokenLink` no `onDone` manda `url: He.url`**, mas o snapshot não tem `url` ([App.jsx:718](../src/components/layout/App.jsx#L718) × [download-manager.js:616](../electron/download-manager.js#L616)). Além disso, reporta link quebrado para **qualquer** erro com `gameId` (disco, antivírus…), sem o filtro `rC()` que o [GamesModal.jsx:1229](../src/components/library/GamesModal.jsx#L1229) usa.
6. **Senha por servidor é descartada.** `password: M?.password` ([GameDetailsModal.jsx:440](../src/components/modals/GameDetailsModal.jsx#L440)), mas o `map` de `sources` ([:245](../src/components/modals/GameDetailsModal.jsx#L245)) não copia `password`. Só a `download_password` geral vale.
7. **A renovação `renovavel` devolve sempre o `download_url` padrão** do `get_store_download` ([analytics.js:435](../src/lib/analytics.js#L435)), não o servidor que a pessoa escolheu no modal de PC. Se o servidor escolhido era um link direto (sem hoster), a renovação pode trocar de arquivo ou de servidor no meio do download.
8. **`isLinkExpiring` tem o nome invertido.** Devolve `true` quando o link **ainda vale** (mais de 30 min, ou sem `expires`) e ignora `X-Amz-Expires` ([analytics.js:391](../src/lib/analytics.js#L391); uso em [GamesModal.jsx:1257](../src/components/library/GamesModal.jsx#L1257)).
9. **Jogo de console com vários arquivos** usa `Pe.download_url || yn.url` ([GamesModal.jsx:1416](../src/components/library/GamesModal.jsx#L1416)). Se a RPC devolver `download_url` e vários `files`, todos baixam a mesma URL. Na loja externa, a senha é lida de `data` cru e não do objeto já desembrulhado ([:1396](../src/components/library/GamesModal.jsx#L1396)).
10. **`ps5:install-from-archive` não tem quem chame.** Em erro ele emite só `dl:progress`, sem `dl:done` ([main.js:4745](../electron/main.js#L4745)). Nenhum código do `src/` o chama (só existe em [preload.js:43](../electron/preload.js#L43)), mas o diálogo de [main.js:3949](../electron/main.js#L3949) manda a pessoa usar um botão "Selecionar e extrair direto" que não existe mais.
11. **Torrent que chega como pasta**, com `extractTo`, vai para o 7z do mesmo jeito ([main.js:4042](../electron/main.js#L4042)). Isso contradiz o comentário de [main.js:3911](../electron/main.js#L3911) ("torrents que chegam como pasta — não"). Hoje fica mascarado pelo ponto 1.
12. **Comentários que não batem com o código:**
    - O buzzheavier diz que começa em 6 conexões, mas não define `startParallel` e começa em 4 ([buzzheavier.js:226](../electron/hosters/buzzheavier.js#L226) × [download-manager.js:99](../electron/download-manager.js#L99)).
    - [main.js:3750](../electron/main.js#L3750) diz "gofile 8 → 16", mas pela API o teto é 6 → 12.
    - `gofile.js` não exporta `DOMAINS`, então `supportedHosts()` o omite ([index.js:120](../electron/hosters/index.js#L120)).
    - `resume()` zera `_adaptBestTput`/`_adaptPlateauHits`, campos que nada lê ([download-manager.js:1567](../electron/download-manager.js#L1567)).
    - O `dl:start` devolve `'cancelled'` e os jobs usam `'canceled'`.
13. **`hoster:resolve` devolve os headers inteiros ao renderer** ([main.js:3165](../electron/main.js#L3165)). Quando o gofile vai pela API, isso inclui o `Cookie: accountToken=…`. É só debug, mas expõe o token da conta.


## Emuladores, jogos, controle, saves e conquistas

Esta parte do app instala e atualiza emuladores, abre ROMs, recompilados e executáveis de PC, acompanha cada jogo pelo `runId` e diagnostica quando ele fecha com erro. Também cuida do controle: lê os controles pela SDL embarcada, grava a config de cada emulador e faz a ponte XInput para os jogos .exe. Por último, faz o backup dos saves no R2 e lê as conquistas locais e do RetroAchievements. O processo principal faz o trabalho de disco e processo. O renderer fica com o que exige a `license_key`: RPCs e edge functions do Supabase.

Pastas usadas o tempo todo: `<installRoot>/Arena Launcher/` (nome fixo em [system-dir.js:9](../electron/system-dir.js#L9), deve bater com `src/lib/paths.js`), `…/sistema/` (RetroBat: `emulationstation/`, `emulators/<pasta>/`, `roms/`, `saves/`, `bios/`) e `…/.arena/` (estado do launcher). Arquivos de estado por usuário ficam em `app.getPath('userData')`.

### Emuladores (`emulator:*`)

| Método (`arenaAPI.emulator…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `listInstalled(installRoot)` | `emulator:list-installed` | `installRoot` → `{ [pasta]: { installedAt, size, sha256?, versao?, present:true } }` | Lista as pastas em `sistema/emulators/` e junta com `.arena/emulators.json`. Pasta sem registro também conta como instalada. | [main.js:1838](../electron/main.js#L1838) → [emulator-manager.js:87](../electron/emulator-manager.js#L87) |
| `isInstalled(installRoot, name)` | `emulator:is-installed` | `{installRoot,name}` → `boolean` | Diz se `sistema/emulators/<name>` existe. Não aplica o alias de pasta (ver inconsistências). | [main.js:1843](../electron/main.js#L1843) |
| `fetchManifest(opts)` | `emulator:fetch-manifest` | `{force?}` → `{ emulators:[{ name, size, sha256, key, displayName, thumb_url, versao, atualizacaoAuto, preservar[], notasVersao }] }` | Lê o catálogo de emuladores: REST do Supabase (tabela `emulators`), com fallback no `emulators_manifest.json` do R2. Cache de 60 s. | [main.js:1869](../electron/main.js#L1869) → [emulator-manager.js:217](../electron/emulator-manager.js#L217) |
| `download(installRoot, name, analyticsJobId)` | `emulator:download` | → snapshot do DownloadManager (`{ id, state, … }`) | Coloca o zip do R2 na fila do DownloadManager (`.arena/downloads/<pasta>.zip`) e busca a thumb no SteamGridDB. Ao terminar, extrai e registra a instalação. | [main.js:1880](../electron/main.js#L1880) |
| `uninstall(installRoot, name)` | `emulator:uninstall` | → `{ ok:true }` (lança se a atualização estiver em curso ou na fila) | Apaga `sistema/emulators/<pasta>` e remove a entrada de `.arena/emulators.json`. | [main.js:1848](../electron/main.js#L1848) |
| `ajustes(id, installRoot)` | `emulator:ajustes` | `(id, installRoot)` → `{ grupos:[{ titulo, itens:[{ chave, rotulo, opcoes[], valor }] }] }` | Lista renderizador, VSync, FPS e afins de um emulador, com o valor escolhido ou o valor lido da config dele. | [main.js:3324](../electron/main.js#L3324) → [ajustes-emuladores.js:277](../electron/ajustes-emuladores.js#L277) |
| `ajustar(id, chave, valor)` | `emulator:ajustar` | → `valor` ou `null` (opção inválida) | Grava a escolha em `userData/ajustes-emuladores.json`. A config do emulador só é alterada no próximo launch. | [main.js:3329](../electron/main.js#L3329) → [ajustes-emuladores.js:301](../electron/ajustes-emuladores.js#L301) |
| `checkUpdates(installRoot)` | `emulator:check-updates` | → `[{ nome, nomeExibicao, versao, fase, travado, esperandoFechar }]` | Liga a checagem automática (agora e a cada 15 min) e devolve o estado atual. O renderer chama uma vez, em [GamesModal.jsx:91](../src/components/library/GamesModal.jsx#L91). | [main.js:2165](../electron/main.js#L2165) |
| `updateStatus()` | `emulator:update-status` | → mesmo array | Devolve o estado das atualizações sem disparar checagem. | [main.js:2175](../electron/main.js#L2175) |
| `onUpdateState(cb)` | evento | — | Ver tabela de eventos. | — |

| Evento | Quando | Payload | Emitido em |
|---|---|---|---|
| `emulator:update-state` | Quando uma atualização automática muda de fase (`na-fila`, `pausado`, `baixando`, `esperando`, `instalando`) ou termina | `{ atualizando:[…mesmo shape do checkUpdates], terminou?: { nome, nomeExibicao, versao, ok, erro } }` | [main.js:2011](../electron/main.js#L2011) (`publicarEstadoAtualizacao`) |

**Onde ficam as fontes remotas.** O Supabase usado em [emulator-manager.js:51](../electron/emulator-manager.js#L51) é só a URL do projeto (com override pela variável `ARENA_SUPABASE_URL`). A chave anon/publishable está em [emulator-manager.js:53](../electron/emulator-manager.js#L53). Esse Supabase serve **apenas para o catálogo, o papel de "manifest"**: um `GET /rest/v1/emulators?is_active=eq.true&order=sort_order` ([emulator-manager.js:183](../electron/emulator-manager.js#L183)). Ele **não** é usado como Storage. Os zips e o manifest legado vêm do bucket R2 público, definido em [main.js:78](../electron/main.js#L78) (override pela variável `ARENA_EMULATOR_BASE_URL`). O R2 também guarda os núcleos novos do RetroArch, em `nucleos/` ([ajustes-retroarch.js:97](../electron/ajustes-retroarch.js#L97)).

**Módulos de apoio** (sem canal próprio, rodam dentro do `rom:launch`):
- [caminhos-emulador.js:68](../electron/caminhos-emulador.js#L68) `corrigirCaminhos`: no DuckStation e no PCSX2 standalone, troca caminhos absolutos que **não existem** (BIOS, memory card, cheats, screenshots) por caminhos dentro de `sistema/`. Pasta que existe fica como está.
- [ajustes-retroarch.js:154](../electron/ajustes-retroarch.js#L154) `aplicarAjustesRetroArch` (só libretro): copia a BIOS para o nome que o núcleo procura (ColecoVision, Saturn), baixa do R2 os núcleos novos de Sega CD, 3DO e Saturn (confere sha256 e tamanho, o antigo vira `.antigo`) e troca o shader `crt-royale` para `none` no N64 e no Dreamcast, uma vez só (carimbo em `userData/ajustes-retroarch.json`).
- [ajustes-emuladores.js:311](../electron/ajustes-emuladores.js#L311) `aplicar`: regrava só as chaves escolhidas na tela, de forma atômica (`.arena.tmp` + rename). Roda no `rom:launch` e no `system:launch` (botão "Abrir emulador", [main.js:971](../electron/main.js#L971)).
- [system-dir.js](../electron/system-dir.js): `SYSTEM_DIR_NAME = 'Arena Launcher'`.

**Como funciona (instalar):**
1. A tela de Emuladores e o `EmulatorPickerModal` chamam `fetchManifest()` ([emulator-manager.js:217](../electron/emulator-manager.js#L217)). A REST traz as colunas `versao, atualizacao_auto, preservar, notas_versao`. Se a REST responder 400, repete sem essas colunas. Se falhar de vez, cai no R2.
2. `download(installRoot, name)` resolve o alias da pasta (`libretro→retroarch`, `dolphin→dolphin-emu`, [main.js:1056](../electron/main.js#L1056)) e recusa se houver atualização em andamento. A URL vem de `zip_key` (só quando a linha tem `versao`) ou de `emulators/<nome>.zip` ([emulator-manager.js:246](../electron/emulator-manager.js#L246)). Depois enfileira no DownloadManager com `maxParallel: 6` e registra `postProcess.emulatorInstall` ([main.js:1963](../electron/main.js#L1963)). O progresso chega pelos eventos `dl:*`.
3. Quando o download termina, o `handleFinished` ([main.js:4175](../electron/main.js#L4175)) chama `installFromZip` ([emulator-manager.js:290](../electron/emulator-manager.js#L290)). Ele renomeia a pasta antiga para `.bak-<ts>`, extrai o zip, achata uma pasta-raiz redundante, roda `clearReadOnly`, cria `user/` no Eglantine e grava `.arena/emulators.json` (`installedAt, size, sha256, versao`). Por fim apaga o `.bak` e o zip. Se der erro, faz rollback para o `.bak`.

**Como funciona (atualizar):**
1. `checkUpdates` liga um timer de 15 min ([main.js:2168](../electron/main.js#L2168)). A checagem também roda 5 s depois de cada jogo de emulador fechar ([main.js:1240](../electron/main.js#L1240)).
2. `verificarAtualizacoesDeEmulador` ([main.js:2117](../electron/main.js#L2117)) começa, uma vez por `installRoot`, desfazendo trocas interrompidas com `recuperarInterrompidas` ([emulador-atualizacao.js:246](../electron/emulador-atualizacao.js#L246)). Depois busca o manifest com `force` e, para cada emulador instalado, calcula `situacao` ([emulador-atualizacao.js:294](../electron/emulador-atualizacao.js#L294)): sem `atualizacaoAuto` ou sem `versao` publicada, ele não é gerenciado; se não, compara `versao` ou o sha256. Pula o emulador quando há diário pendente, backoff de falha (10 min, dobrando até 6 h), instalação manual em curso ou emulador em uso.
3. `iniciarAtualizacaoEmulador` ([main.js:2072](../electron/main.js#L2072)) trava o emulador antes de qualquer `await` e enfileira `<pasta>-atualizacao.zip`. A fase acompanha o `dl:progress`. Enquanto a fase for `baixando`, `esperando` ou `instalando`, o `rom:launch` e o `system:launch` recusam com `EMULATOR_UPDATING|<nome>`.
4. Quando o download termina ([main.js:4107](../electron/main.js#L4107)), espera até 10 min o emulador fechar (fase `esperando`). Para saber se ainda está aberto, usa `runningGames` e `processosNaPasta`, que roda `Get-CimInstance Win32_Process` no PowerShell ([emulador-atualizacao.js:314](../electron/emulador-atualizacao.js#L314)).
5. `aplicarAtualizacao` ([emulador-atualizacao.js:142](../electron/emulador-atualizacao.js#L142)) confere o sha256 (ou o tamanho) e extrai em `.arena/emu-troca/<nome>.novo-<ts>`. Antes de trocar, grava o diário `.arena/emulador-atualizando-<nome>.json`. A troca é arquivo a arquivo: os antigos vão para `.antigo-<ts>`, e `user/`, `User/`, `portable/` e a coluna `preservar` ficam intactos. Arquivo que só existe na versão antiga nunca é apagado. No fim, `markInstalled` com a nova `versao` e o evento `terminou`.

### Execução de jogos (`rom:*`)

| Método (`arenaAPI.rom…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `launch(opts)` | `rom:launch` | `{ installRoot, consoleSlug, emulator, core?, romPath, gameId?, gameName?, gamepads? }` → `{ runId, pid }` | Prepara ROM, controle, gráficos e ajustes e abre o emulador, standalone ou via `emulatorLauncher.exe`. Prefixos de erro: `EMULATOR_NOT_INSTALLED:`, `EMULATOR_UPDATING\|`, `CONTROLE_SEM_MAPEAMENTO\|`, `ROM_INVALIDA\|`. | [main.js:1289](../electron/main.js#L1289) |
| `listRunning()` | `rom:list-running` | → `[{ runId, gameId, gameName, consoleSlug, emulator, core, romPath, pid, startTime, elapsedMs, … }]` | Lista o conteúdo de `runningGames` ([main.js:1034](../electron/main.js#L1034)). | [main.js:1829](../electron/main.js#L1829) |
| `onClosed / onError / onDiagnostico(cb)` | eventos | — | Ver tabela de eventos. | — |
| `ps5.launch(opts)` *(referência cruzada)* | `ps5:launch` | `{ exePath, gameId?, gameName?, consoleSlug?, steamAppId? }` → `{ runId, pid }` | Abre o .exe ou .bat nativo (`.bat` via `cmd.exe /c`). Usa o **mesmo rastreio** (`trackGameRun`), a ponte de controle e a vigia de conquistas. Erro: `NATIVE_EXE_NOT_FOUND:`. | [main.js:1572](../electron/main.js#L1572) |

| Evento | Quando | Payload | Emitido em |
|---|---|---|---|
| `rom:closed` | Processo do jogo saiu (emulador, nativo ou recomp) | `{ runId, gameId, gameName, consoleSlug, native, exitCode, signal, playTimeMs }` | [main.js:1252](../electron/main.js#L1252) |
| `rom:error` | `spawn` emitiu `'error'` (exe não abriu) | `{ runId, gameId, error }` | [main.js:1283](../electron/main.js#L1283) |
| `rom:diagnostico` | Depois do `rom:closed`, se `exitCode≠0` ou se o jogo durou menos de 20 s e a causa foi achada | `{ id, acao, exitCode, rapido, runId, gameId, gameName, consoleSlug, emulator, native }` | [main.js:1266](../electron/main.js#L1266) |
| `gamepad:suspend` / `gamepad:resume` | Suspend antes do spawn; resume no exit/error | — | ver seção Controle |

`electron/assinatura-disco.js` lê a assinatura binária de imagens de disco (CHD, ISO 9660, bin cru, NSP, XCI, CSO, WBFS, RVZ, GC/Wii) e é usado em dois lugares, os dois em `main.js`:
- **Pós-download** ([main.js:4027](../electron/main.js#L4027)): `assinaturaDeDisco` impede que um disco com nome de pacote (`.7z` que na verdade é ISO/CHD) seja "extraído" pelo 7-Zip. O arquivo é movido como ROM com a extensão certa.
- **No launch** ([main.js:1334](../electron/main.js#L1334)): `prepararDiscoNoLaunch` ([assinatura-disco.js:86](../electron/assinatura-disco.js#L86)) atua só em `ps2` e `psx`. Renomeia o arquivo para a extensão real (e atualiza o índice `instalados`). Se o arquivo for conteúdo de um disco desmontado (`GTA3.IMG`, `PART1.PAK`), recusa com `ROM_INVALIDA|`.

**Como funciona (ROM até o `rom:closed`):**
1. O renderer ([GamesModal.jsx:929](../src/components/library/GamesModal.jsx#L929)) revalida a licença e chama `rom.launch`. O main exige `sistema/emulationstation/emulatorLauncher.exe`. Resolve a ROM pelo índice `instalados` ou por `resolveRomPath`, normaliza as barras e roda `prepararDiscoNoLaunch`.
2. O main resolve o nome da pasta do emulador (alias). Recusa com `EMULATOR_UPDATING` e marca `emuLancando` ([main.js:1358](../electron/main.js#L1358)), que impede uma atualização de começar no meio. Sem a pasta, lança `EMULATOR_NOT_INSTALLED:<emu>`. Depois roda `clearReadOnly` na pasta do emulador.
3. **Standalone** (`STANDALONE_LAUNCHERS`, [main.js:1077](../electron/main.js#L1077): pcsx2, eden, eglantine, duckstation, dolphin, citra, ppsspp, sudachi, cemu, rpcs3): cria a pasta portátil, roda `corrigirCaminhos` e grava a conta do RetroAchievements na config de pcsx2, duckstation, dolphin e ppsspp.
4. **Controle**: `controle.aplicar.aplicarNoLaunch` ([main.js:1411](../electron/main.js#L1411)). Se há controle plugado e nenhum tem mapa, lança `CONTROLE_SEM_MAPEAMENTO|<nomes>`, e o renderer abre o wizard.
5. `graficos.aplicarNoLaunch` e `ajustesEmuladores.aplicar` gravam os presets e ajustes na config do emulador.
6. **Caminho A (standalone)**: o exe do emulador recebe os args fixos, com `resolveRom` para jogo em pasta (EBOOT.BIN, .rpx, exefs/main). **Caminho B (RetroBat)**: no libretro, `limparCredencialDoPacote` e `aplicarAjustesRetroArch`. Grava `<slug>.disableautocontrollers=1` no `es_settings.cfg` e monta `-pN* -system -emulator [-core] -rom`, com `cwd = sistema/emulationstation`.
7. Envia `gamepad:suspend`, reconfere a trava e faz o `spawn` com `detached:false` e as variáveis `HOME`, `SDL_JOYSTICK_ALLOW_BACKGROUND_EVENTS=1`, `ctl.env` e `SDL_GAMECONTROLLERCONFIG_FILE` ([main.js:790](../electron/main.js#L790), gamecontrollerdb do GitHub e linhas do wizard).
8. `trackGameRun` ([main.js:1212](../electron/main.js#L1212)) gera o `runId` (UUID), registra em `runningGames` com o pid e faz `mainWindow.blur()` para o jogo vir para frente. Devolve `{ runId, pid }`.
9. No `exit`, o main calcula `playTimeMs`, agenda a checagem de atualização, foca a janela e envia `gamepad:resume` e `rom:closed`. O renderer fecha a `play_session` e dispara o auto-backup do Cloud e o sync do RetroAchievements ([App.jsx:272](../src/components/layout/App.jsx#L272), [App.jsx:291](../src/components/layout/App.jsx#L291), [App.jsx:332](../src/components/layout/App.jsx#L332)).
10. `diagnosticar` ([diagnostico-jogo.js:120](../electron/diagnostico-jogo.js#L120)) só age com `exitCode≠0` ou jogo com menos de 20 s. Lê os últimos 384 KB do `emulationstation/emulatorLauncher.log` e do log do emulador, só as linhas desta sessão. Testa as causas nesta ordem: `emulador-ausente` (exit 204), `componentes-windows` (0xC0000135, DLL VC++/DirectX), `arquivos-do-console` (firmware/keys), `driver-de-video` (Vulkan/D3D12), `sem-memoria`. Sem causa conhecida, saída com erro e rápida vira `fechou-rapido`. O resultado sai em `rom:diagnostico` e o `GameErrorModal` mostra o botão de `acao` (`runtime`, `emulador`, `driver` ou `suporte`).

### Recompilados (`recomp:*`)

Jogos de N64 recompilados para PC, baixados do GitHub de cada desenvolvedor, nunca do R2. O catálogo fica no renderer (`src/lib/recomps.js`). A instalação vai para `<installRoot>/Arena Launcher/recomps/<id>/`, com o manifesto `arena-recomp.json`.

| Método (`arenaAPI.recomp…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `release({repo, padrao})` | `recomp:release` | → `{ tag, data, notas, asset:{ nome, url, tamanho, sha256 } }` | Consulta `api.github.com/repos/<repo>/releases/latest` (cache de 6 h) e escolhe o asset Windows pela regex `padrao`. | [recomps.js:279](../electron/recomps.js#L279) |
| `estado({installRoot,id,rom})` | `recomp:estado` | → `{ instalado, tag, pasta, exe, romPronta }` | Lê `arena-recomp.json` e confere se o exe e a ROM estão no lugar. | [recomps.js:280](../electron/recomps.js#L280) |
| `instalar({installRoot,id,repo,padrao,exe,rom})` | `recomp:instalar` | → `{ ok, tag, rom:{ ok, motivo? } }` | Baixa (só de hosts do GitHub), confere o sha256 do digest, extrai por cima, acha o exe, grava o manifesto e prepara a ROM. Emite `recomp:progresso`. | [recomps.js:294](../electron/recomps.js#L294) |
| `prepararRom({installRoot,id,rom})` | `recomp:preparar-rom` | → `{ ok, arquivo }` ou `{ ok:false, motivo:'SEM_ROM'\|'OUTRA_VERSAO'\|'MODIFICADA' }` | Procura a ROM em `sistema/roms/<console>`, valida cabeçalho e hash (sha1/md5), converte para z64 e grava em `rom.destino` (+ `portable.txt`). | [recomps.js:281](../electron/recomps.js#L281) |
| `escolherRom(args)` | `recomp:escolher-rom` | → como acima ou `{ ok:false, motivo:'CANCELADO' }` | Abre o diálogo do Windows (.z64/.n64/.v64) e valida o arquivo escolhido. | [recomps.js:283](../electron/recomps.js#L283) |
| `remover({installRoot,id})` | `recomp:remover` | → `{ ok:true }` (lança `NAO_INSTALADO`) | Apaga a pasta do recomp. | [recomps.js:293](../electron/recomps.js#L293) |
| `jogar({installRoot,id,gameName,rom})` | `recomp:jogar` | → `{ runId, pid }` (lança `RECOMP_NAO_INSTALADO`) | Envia `gamepad:suspend` e faz spawn do exe com o gamecontrollerdb, sem ponte. Rastreado com `gameId: 'recomp:<id>'`, `native:true`. | [main.js:1641](../electron/main.js#L1641) |

| Evento | Quando | Payload | Emitido em |
|---|---|---|---|
| `recomp:progresso` | Durante `instalar` (no máximo a cada 200 ms no download) | `{ id, fase:'procurando'\|'baixando'\|'extraindo'\|'rom'\|'pronto', feito?, total? }` | [recomps.js:297](../electron/recomps.js#L297) |

### Controle (`gamepad:*`)

| Método (`arenaAPI.gamepad…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `saveMapping({installRoot,cfg,deviceGUID})` | `gamepad:save-mapping` | → `{ ok, cfgPath }` | **Legado.** Grava o XML em `sistema/emulationstation/.emulationstation/es_input.cfg` e uma cópia em `.arena/controller-mapping.json`. | [main.js:3011](../electron/main.js#L3011) |
| `mapList(installRoot)` | `gamepad:map-list` | → `{ devices:[{ index, guid, name, path, ehGameController, mapaNativo, contagens }], motivo, erro }` | Enumera com a SDL embarcada. O `installRoot` é ignorado. | [main.js:3045](../electron/main.js#L3045) → [sdl.js:313](../electron/controle/sdl.js#L313) |
| `mapStart(index, name, installRoot, guid)` | `gamepad:map-start` | → `{ ok, guid, name, numButtons, numAxes, numHats }` ou `{ ok:false, reason, error }` | Abre o joystick pelo GUID (fallback: vid/pid, depois o índice), calibra o ruído dos eixos e amostra a cada 15 ms. | [main.js:3057](../electron/main.js#L3057) → [sdl.js:418](../electron/controle/sdl.js#L418) |
| `mapPoll()` | `gamepad:map-poll` | → `{ kind:'button'\|'hat'\|'axis', index, value?, sign? }` ou `null` | Devolve a última transição "parado→apertou" (2 amostras iguais) e a apaga. | [main.js:3062](../electron/main.js#L3062) → [sdl.js:517](../electron/controle/sdl.js#L517) |
| `mapStop()` | `gamepad:map-stop` | → `{ ok:true }` | Fecha a sessão de captura (`SDL_Quit`). | [main.js:3063](../electron/main.js#L3063) |
| `mapSave({guid,name,mapping,meta})` | `gamepad:map-save` | → `{ ok, profile }` ou `{ ok:false, error }` | Converte as capturas em tokens do gamecontrollerdb, exige a/b/x/y, grava `userData/controle-perfis.json` e zera `controle-aplicado.json`. | [main.js:3064](../electron/main.js#L3064) → [perfis.js:146](../electron/controle/perfis.js#L146) |
| `xinputEstado()` | `gamepad:xinput-estado` | → `[{ slot, guitarra, chave, buttons[17], axes[4] }]` ou `null` | Lê `xinput1_4.dll` direto, via koffi, em menos de 1 ms. É o único jeito de separar guitarra de controle. | [main.js:3054](../electron/main.js#L3054) → [sdl.js:232](../electron/controle/sdl.js#L232) |
| `profileList()` | `gamepad:profile-list` | → `[perfil + { key, name, mapping, updatedAt, createdAt }]` | Lista os perfis gratuitos (chave `vid:pid`). | [main.js:3118](../electron/main.js#L3118) |
| `profileDelete(key)` | `gamepad:profile-delete` | → `{ ok }` ou `{ ok:false, error }` | Apaga o perfil e zera as assinaturas. O pad volta ao mapa nativo da SDL. | [main.js:3128](../electron/main.js#L3128) |
| `colecao()` | `gamepad:colecao` | → `{ ok, comfort, pads:[{ chave, index, guid, nome, classe, guitarra, mapaNativo, salvo, ativo, itens }] }` | Mostra os perfis nomeados (Comfort) de cada controle conectado. | [main.js:3082](../electron/main.js#L3082) |
| `colecaoExportar()` | `gamepad:colecao-exportar` | → `{ "vid:pid": { itens, ativo } }` | Devolve a coleção sanitizada que sobe para a conta. | [main.js:3088](../electron/main.js#L3088) |
| `colecaoDefinir(colecao)` | `gamepad:colecao-definir` | → `{ ok }` ou `{ ok:false, erro:'comfort' }` | Grava a coleção que veio da conta. Exige Comfort ligado. | [main.js:3093](../electron/main.js#L3093) |
| `colecaoCriar({chave,nome,deId})` | `gamepad:colecao-criar` | → `{ ok, item }` ou `erro:'limite'\|'sem_mapa'\|'comfort'` | Cria um perfil (no máximo 5 por controle) a partir de outro ou do mapa atual, e o ativa. | [main.js:3097](../electron/main.js#L3097) |
| `colecaoAtualizar({chave,id,nome?,consoles?})` | `gamepad:colecao-atualizar` | → `{ ok, item }` | Renomeia e vincula consoles. Cada console fica em um perfil só por controle. | [main.js:3111](../electron/main.js#L3111) (loop [3104](../electron/main.js#L3104)) → [perfis.js:285](../electron/controle/perfis.js#L285) |
| `colecaoCapturar({chave,id,alvo,captura})` | `gamepad:colecao-capturar` | → `{ ok, item, trocouCom }` | Remapeia um alvo. Se o botão já comandava outro alvo, os dois trocam. | idem → [perfis.js:304](../electron/controle/perfis.js#L304) |
| `colecaoSubstituir({chave,id,capturas})` | `gamepad:colecao-substituir` | → `{ ok, item }` | Põe o resultado do wizard inteiro dentro de um perfil. | idem → [perfis.js:321](../electron/controle/perfis.js#L321) |
| `colecaoAtivar({chave,id})` | `gamepad:colecao-ativar` | → `{ ok }` | Define o perfil ativo do controle (`id:null` desativa). | idem → [perfis.js:338](../electron/controle/perfis.js#L338) |
| `colecaoApagar({chave,id})` | `gamepad:colecao-apagar` | → `{ ok }` | Remove o perfil da coleção. | idem → [perfis.js:346](../electron/controle/perfis.js#L346) |
| `ponteEstado()` | `gamepad:ponte-estado` | → `{ driver, ligada, modo, smartAppControl }` | Diz se o ViGEmBus responde, se a ponte está ligada e se o Smart App Control está no modo de bloqueio. | [main.js:3125](../electron/main.js#L3125) → [ponte.js:439](../electron/controle/ponte.js#L439) |
| `ponteInstalar()` | `gamepad:ponte-instalar` | → `{ ok }` ou `{ ok:false, motivo:'cancelado'\|'reiniciar'\|'falhou' }` | Confere o sha256 do instalador embarcado do ViGEmBus 1.22.0 e o roda silencioso com **UAC** (`Start-Process -Verb RunAs`). | [main.js:3126](../electron/main.js#L3126) → [ponte.js:117](../electron/controle/ponte.js#L117) |
| `mappingStatus(installRoot)` | `gamepad:mapping-status` | → `{ ok, lidos, dispositivos:[{ name, guid, mapeado, origem, chave, classe, guitarra, perfil }], algumMapeado }` | Responde "dá pra jogar?". `lidos:false` significa que a leitura falhou e nada é bloqueado. | [main.js:3140](../electron/main.js#L3140) |

| Evento | Quando | Payload | Emitido em |
|---|---|---|---|
| `gamepad:suspend` | Antes do spawn de `rom:launch`, `ps5:launch` e `recomp:jogar` | — | [main.js:1529](../electron/main.js#L1529), [1591](../electron/main.js#L1591), [1647](../electron/main.js#L1647) |
| `gamepad:resume` | Quando o jogo sai ou dá erro, ou quando o launch é abortado pela trava de atualização | — | [main.js:1251](../electron/main.js#L1251), [1282](../electron/main.js#L1282), [1536](../electron/main.js#L1536) |

No renderer, `gamepad:suspend` pausa o polling da Gamepad API ([GamepadProvider.jsx:426](../src/components/controller/GamepadProvider.jsx#L426)) e tira o Big Picture da tela cheia ([BigPicturePage.jsx:119](../src/pages/BigPicturePage.jsx#L119)).

**Módulos** ([controle/index.js](../electron/controle/index.js)):
- [sdl.js](../electron/controle/sdl.js) carrega `electron/bin/SDL2.dll` (2.30, vista `padrao`) e `SDL2-2.26.dll` (vista `citra`) via **koffi**. Enumera os controles, remove o físico duplicado do DS4Windows e os Xbox virtuais da própria ponte, marca guitarras pelo XInput e roda a captura do wizard.
- [identidade.js](../electron/controle/identidade.js) decompõe o GUID SDL. A identidade estável é `vid:pid`, e o módulo sintetiza o GUID no dialeto de cada emulador (`guidPara`).
- [mapeamento.js](../electron/controle/mapeamento.js) define o mapa canônico `{ alvo: token }` no formato do gamecontrollerdb (`b3`, `a0~`, `+a4`, `h0.1`).
- [perfis.js](../electron/controle/perfis.js) mantém `userData/controle-perfis.json` (v2, migra o `controller-profiles.json` v1). A prioridade é: item da coleção Comfort (vínculo de console vence o ativo) > perfil do wizard > mapa nativo da SDL. O Comfort é ligado pelo `dl:comfort` ([main.js:3297](../electron/main.js#L3297)).
- [aplicar.js:222](../electron/controle/aplicar.js#L222) `aplicarNoLaunch` faz: enumerar → resolver → tradutor → `{ linhasDb, env, args -pN*, pads, semMapa }`. Só reescreve a config se a assinatura sha1 dos pads mudou (`userData/controle-aplicado.json`).
- [es-settings.js:19](../electron/controle/es-settings.js#L19) grava `<slug>.disableautocontrollers` no `es_settings.cfg`, para o configgen do RetroBat não sobrescrever.
- Tradutores (pasta do emulador → arquivo gravado):

| Emulador | Arquivo nativo gravado |
|---|---|
| [retroarch](../electron/controle/tradutores/retroarch.js) | `retroarch.cfg` (jogadores 1–4, `input_joypad_driver=sdl2`) + `autoconfig/sdl2/<nome>.cfg` |
| [pcsx2 / duckstation](../electron/controle/tradutores/ini-qt.js) | `inis/PCSX2.ini` / `settings.ini` (`PadN = SDL-N`) |
| [dolphin-emu](../electron/controle/tradutores/dolphin.js) | `User/Config/GCPadNew.ini`, `WiimoteNew.ini`, `Dolphin.ini` |
| [ppsspp](../electron/controle/tradutores/ppsspp.js) | `…/PSP/SYSTEM/controls.ini` (não usa SDL) |
| [rpcs3](../electron/controle/tradutores/rpcs3.js) | `config/input_configs/global/*.yml` |
| [ryujinx](../electron/controle/tradutores/ryujinx.js) | `portable/Config.json` (`input_config[]`) |
| [citra](../electron/controle/tradutores/citra.js) | `user/config/qt-config.ini` (GUID da vista SDL 2.26) |
| [cemu](../electron/controle/tradutores/cemu.js) | `(portable/)controllerProfiles/controller0.xml` |
| [eden / sudachi / eglantine](../electron/controle/tradutores/yuzu.js) | `user/config/qt-config.ini` (`player_0_*`). Eden e Sudachi também recebem `SDL_JOYSTICK_RAWINPUT=1` |

**Como funciona (wizard até a config de cada emulador):**
1. O `ControllerMappingWizard` chama `mapList`. Com um controle só, já inicia. Com vários, a pessoa escolhe.
2. `mapStart(index, name, installRoot, guid)` abre o pad e calibra o limiar de cada eixo (14 amostras parado).
3. Para cada alvo, o wizard faz polling de `mapPoll`. Um retorno não nulo grava a captura. O `null` seguinte (soltou) avança para o próximo alvo ([ControllerMappingWizard.jsx:378](../src/components/controller/ControllerMappingWizard.jsx#L378)).
4. No fim, `mapSave` aplica `tokenDeCaptura` (eixo negativo vira `~`, gatilho fica `aN`) e grava o perfil em `controle-perfis.json` (chave `vid:pid`). Depois, `esqueceAplicados` apaga `controle-aplicado.json` e `mapStop` fecha a SDL.
5. No próximo `rom:launch`, `aplicarNoLaunch` enumera de novo, faz a segunda vista para o Citra, recalcula o player index quando há linhas do wizard e resolve o mapa de cada pad. Se a assinatura mudou, roda o tradutor do emulador-alvo, que grava o arquivo nativo da tabela acima de forma atômica.
6. A mesma chamada devolve três coisas: as linhas do gamecontrollerdb para pads `dinput` ou de wizard (entram no `SDL_GAMECONTROLLERCONFIG_FILE` combinado em `userData`), o `env` da família yuzu e os args `-pN*` (só pads com HID path). No caminho do RetroBat, o launch também grava `disableautocontrollers=1`.
7. Comfort: os `colecao-*` editam `colecao` no mesmo JSON. O renderer sincroniza com a conta ([controlProfilesSync.js](../src/lib/api/controlProfilesSync.js)). `applyRemoteControlProfiles` chama a RPC `controle_perfis_ler(p_key, p_hwid)`. Se não houver Comfort, para aí. Se a coleção remota for nula, semeia com `colecaoExportar` e a RPC `controle_perfis_salvar`. Se não, aplica com `colecaoDefinir`. Após cada edição, `scheduleSaveControlProfiles` espera 800 ms e chama `controle_perfis_salvar(p_key, p_hwid, p_colecao)`. Os pontos de chamada são [App.jsx:430](../src/components/layout/App.jsx#L430) e [ControllerPage.jsx:157](../src/pages/ControllerPage.jsx#L157)/[164](../src/pages/ControllerPage.jsx#L164).

**Como funciona (ponte de controle dos jogos .exe):**
1. O `ps5:launch` chama `ponte.iniciarParaJogo` **antes** do spawn ([main.js:1601](../electron/main.js#L1601) → [ponte.js:340](../electron/controle/ponte.js#L340)). Isso nunca impede o jogo de abrir.
2. Entram na ponte os pads resolvidos que não são Xbox: sai a classe `xinput` e todo vid `045e`. Sem nenhum pad, ou com `DS4Windows.exe` aberto (`tasklist`), não há ponte.
3. Se sobrou uma ponte de sessão anterior (`userData/ponte-ativa.json`, identificada por pid + hora de criação), ela é encerrada. As cópias de XInput esquecidas, registradas em `userData/ponte-arquivos.json`, são limpas.
4. **Com driver** (ViGEmBus respondendo a `vigem_connect` via `bin/vigem/ViGEmClient.dll`): faz `fork` destacado de [ponte-processo.js](../electron/controle/ponte-processo.js) com `ELECTRON_RUN_AS_NODE`. O processo abre cada pad como SDL GameController, cria um Xbox 360 virtual e espelha o estado (`vigem_target_x360_update`), com vibração de volta. A enumeração do launcher desconta esses virtuais (`marcarVirtuaisDaPonte`).
5. **Sem driver** (padrão): o mesmo processo publica o estado na memória compartilhada `Local\ArenaPonteXInput.v1` (144 bytes, seqlock, [ponte-memoria.js](../electron/controle/ponte-memoria.js)). [ponte-sem-driver.js:186](../electron/controle/ponte-sem-driver.js#L186) `copiar` põe `xinput1_4/1_3/9_1_0.dll` (x64 ou x86, conforme o maior .exe da pasta) em cada pasta com .exe, até 4 níveis. Nunca sobrescreve DLL alheia e pula jogos com anti-cheat. O jogo recebe `ARENA_PONTE_MAPA`. A DLL ([xinput_ponte.c](../electron/controle/xinput-ponte/xinput_ponte.c), compilada com Zig por `compilar.cmd`) lê a memória e entrega os pads da ponte nos slots livres. O resto vai para o XInput do System32. Se a ponte ficar mais de 3 s sem escrever, a DLL só repassa. Com Smart App Control no modo de bloqueio, o processo testa antes se as DLLs carregam.
6. Depois do spawn, `ponte.vigiar(token, {pid, pasta})` ([main.js:1616](../electron/main.js#L1616)). O próprio processo decide quando descer ([ponte-processo.js:433](../electron/controle/ponte-processo.js#L433)): duas checagens seguidas sem processo rodando das pastas do jogo, 2 min sem jogo registrado ou 24 h ligado. Ao descer, `aoDescer` apaga as cópias da DLL.
7. O launcher fechar não derruba a ponte: `soltarAoFecharLauncher` ([main.js:284](../electron/main.js#L284)) só solta o processo. Ao reabrir, `aoAbrirLauncher` ([main.js:840](../electron/main.js#L840)) reconhece a ponte órfã.

### Saves na nuvem — Arena Cloud (`cloud:*`)

| Método (`arenaAPI.cloud…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `listUnits(installRoot)` | `cloud:list-units` | → `{ units:[{ gameKey:'emu:<rel>', kind:'emulator', label, relPath, sizeBytes, files }], ludusaviAvailable }` | Lista as pastas de `sistema/saves/<x>` e os memory cards com conteúdo, só de consoles que têm jogo instalado. | [main.js:4609](../electron/main.js#L4609) → [cloud-saves.js:85](../electron/cloud-saves.js#L85) |
| `unitsForConsole(installRoot, slug)` | `cloud:units-for-console` | → `units[]` | Devolve as unidades de um console (`saves/<slug>` + memory cards mapeados), usadas no auto-backup. | [main.js:4618](../electron/main.js#L4618) → [cloud-saves.js:129](../electron/cloud-saves.js#L129) |
| `backup({installRoot,item,uploadUrl})` | `cloud:backup` | → `{ ok, sizeBytes }` ou `{ ok:false, code, message }` | Zipa a pasta (emulador) ou a saída do `ludusavi backup` (nativo) em `%TEMP%/arena-cloud` e faz `PUT` na URL pré-assinada do R2. | [main.js:4624](../electron/main.js#L4624) → [cloud-saves.js:210](../electron/cloud-saves.js#L210) |
| `restore({installRoot,item,downloadUrl})` | `cloud:restore` | → `{ ok }` ou `{ ok:false, code, message }` | Faz `GET` do zip. Emulador: extrai por cima de `sistema/` e roda `clearReadOnly`. Nativo: `ludusavi restore`. | [main.js:4634](../electron/main.js#L4634) → [cloud-saves.js:238](../electron/cloud-saves.js#L238) |

Lado do renderer ([CloudSavesPage.jsx](../src/pages/CloudSavesPage.jsx)): toda chamada passa por `Ju(license_key, action, …)` ([CloudSavesPage.jsx:17](../src/pages/CloudSavesPage.jsx#L17)), que invoca a edge function **`arena-cloud-presign`**. As ações são:
- `status` → `{ active }`
- `list` → `{ active, until, saves:[{ game_key, kind, label, status, updated_at, size_bytes }] }`
- `upload { game_key, kind, label, size }` → `{ uploadUrl }`
- `download { game_key }` → `{ downloadUrl }`
- `confirm { game_key, size, device_id }`

Os erros chegam em `error.context.json().error`.

**Como funciona (backup/restore):**
1. A tela junta três fontes ([CloudSavesPage.jsx:249](../src/pages/CloudSavesPage.jsx#L249)): `list` (o que está na nuvem), `cloud.listUnits` (saves de emulador no disco) e `ps5.listInstalled` (jogos nativos, `gameKey: native:<título>`). O merge é feito por `gameKey`.
2. **Backup** (`E2`, [CloudSavesPage.jsx:63](../src/pages/CloudSavesPage.jsx#L63)): presign `upload` → `cloud.backup`, onde o main zipa e faz PUT direto no R2 (o segredo do R2 nunca chega ao cliente) → `confirm` com o tamanho real e o `device_id` (hwid).
3. **Restore** (`Dee`, [CloudSavesPage.jsx:169](../src/pages/CloudSavesPage.jsx#L169)): presign `download` → `cloud.restore`. Para emulador, o zip leva o layout relativo a `sistema/` e é extraído por cima.
4. **Auto-backup** ([App.jsx:332](../src/components/layout/App.jsx#L332)): a cada `rom:closed`, se `status.active`. Jogo `native` ou `ps5` vai por `collectGameSaveUnits` (ludusavi pelo `gameName`). O resto vai por `collectConsoleSaveUnits` (`unitsForConsole` e depois `E2` para cada unidade). No fim, aparece a notificação "Save salvo na nuvem".

### Conquistas (`conquistas:*`, `ra:*`)

| Método (`arenaAPI…`) | Canal | Args → Retorno | O que faz | Handler |
|---|---|---|---|---|
| `conquistas.catalogo(appid, itens)` | `conquistas:catalogo` | `(appid, [{ id, nome, descricao, icone }])` → `boolean` | Guarda na memória, até 1000 itens, o nome e o ícone das conquistas do jogo que vai abrir, para o popup. | [main.js:1776](../electron/main.js#L1776) |
| `conquistas.ler({appid,exePath})` | `conquistas:ler` | → `{ appid, itens:[{ id, em }], catalogoLocal }` | Lê os arquivos dos emuladores da Steam (Goldberg/GSE, CODEX, RUNE, OnlineFix, CreamAPI, RLD!, SKIDROW, EMPRESS, 1911) de um jogo. | [main.js:1783](../electron/main.js#L1783) → [conquistas.js:245](../electron/conquistas.js#L245) |
| `conquistas.varrer()` | `conquistas:varrer` | → `{ [appid]: itens[] }` | Varre todas as pastas-base e lê cada appid numérico que tenha alguma conquista. | [main.js:1784](../electron/main.js#L1784) → [conquistas.js:263](../electron/conquistas.js#L263) |
| `conquistas.onNovas(cb)` | evento | — | Ver tabela de eventos. | — |
| `ra.conectar({installRoot,usuario,senha})` | `ra:conectar` | → `{ ok, usuario, pontos }` ou `{ ok:false, erro }` | Faz login em `retroachievements.org/dorequest.php` (`login2`) e grava o token no `es_settings.cfg` e nas configs standalone. A senha não é guardada. | [main.js:1799](../electron/main.js#L1799) → [retroachievements.js:26](../electron/retroachievements.js#L26) |
| `ra.desconectar({installRoot})` | `ra:desconectar` | → `{ ok }` | Desliga e limpa o usuário e o token no RetroBat e nos standalone. | [main.js:1813](../electron/main.js#L1813) |
| `ra.estado({installRoot})` | `ra:estado` | → `{ usuario }` ou `null` | Lê `global.retroachievements*` do `es_settings.cfg`. | [main.js:1821](../electron/main.js#L1821) |

| Evento | Quando | Payload | Emitido em |
|---|---|---|---|
| `conquistas:novas` | Vigia de 4 s achou conquista nova com o jogo de PC aberto. Também sai uma leitura final ao fechar o jogo | `{ appid, gameName, itens:[{id,em}], novas:[…], catalogoLocal, fechou? }` | [main.js:1692](../electron/main.js#L1692), [1703](../electron/main.js#L1703) |

O RA guarda o token em `sistema/emulationstation/.emulationstation/es_settings.cfg` (chaves `global.retroachievements.username/.token`). Nos standalone, ele vai para `pcsx2/inis/PCSX2.ini`, `duckstation/settings.ini`, `dolphin-emu/User/Config/RetroAchievements.ini` e `ppsspp/memstick/PSP/SYSTEM/ppsspp.ini` + `ppsspp_retroachievements.dat` ([retroachievements.js:167](../electron/retroachievements.js#L167)). `limparCredencialDoPacote` ([retroachievements.js:91](../electron/retroachievements.js#L91)) apaga do `retroarch.cfg` a conta de terceiros que veio no pacote.

Lado do renderer ([achievementsApi.js](../src/lib/api/achievementsApi.js)):

| Função | Chamada remota | Uso |
|---|---|---|
| `registerAchievements` ([:5](../src/lib/api/achievementsApi.js#L5)) | RPC `conquistas_registrar(p_key, p_appid, p_jogo_nome, p_itens[{id,em}], p_catalogo)`. Se a resposta trouxer `precisa_catalogo`, invoca a edge `conquistas-steam { license_key, appids[≤10] }` (uma vez por appid na sessão) | Em cada `conquistas:novas` e na varredura |
| `scanAchievements` ([:58](../src/lib/api/achievementsApi.js#L58)) | `conquistas.varrer()` → `store_games` (nome por `steam_app_id`) → `registerAchievements` | 8 s após o login ([App.jsx:246](../src/components/layout/App.jsx#L246)) |
| `HD` ([:95](../src/lib/api/achievementsApi.js#L95)) | RPC `conquistas_do_jogo` (fonte `steam`) → `conquistas.catalogo` | Antes do `ps5.launch` ([GamesModal.jsx:1061](../src/components/library/GamesModal.jsx#L1061)) |
| `fetchMyAchievements` / `qD` / `fetchGameAchievements` | RPCs `minhas_conquistas(p_key)` / `conquistas_do_perfil(p_avatar_id)` / `conquistas_do_jogo(p_key, p_avatar_id, p_fonte, p_jogo)` | Telas de perfil e de jogo |
| `connectRetroAchievements` / `disconnectRetroAchievements` | `ra.conectar`/`ra.desconectar` + RPC `conquistas_ra_vincular(p_key, p_usuario\|null)` | Modal do RA |
| `syncAchievements` ([:227](../src/lib/api/achievementsApi.js#L227)) | Edge `conquistas-retro { license_key }`. O servidor lê a API web do RA. Espera 60 s entre chamadas | Em cada `rom:closed` não nativo ([App.jsx:272](../src/components/layout/App.jsx#L272)) e no perfil |

**Como funciona (detecção local → popup → servidor):**
1. Antes de abrir um jogo de PC com `steam_app_id`, o renderer baixa o catálogo do servidor (`conquistas_do_jogo`) e o entrega ao main por `conquistas.catalogo`.
2. O `ps5:launch` chama `vigiarConquistas` ([main.js:1674](../electron/main.js#L1674)). O appid vem do `steamAppId` ou do `steam_appid.txt` (até 4 pastas acima do exe). Uma primeira leitura registra as conquistas já desbloqueadas.
3. A cada 4 s, `marcaDosArquivos` soma os mtimes dos arquivos candidatos. Se a soma mudou, `lerConquistas` relê e junta as fontes, ficando com a data mais antiga. Os ids novos viram `conquistas:novas` e um popup cada.
4. O popup ([main.js:1720](../electron/main.js#L1720), [1750](../electron/main.js#L1750)) é uma `BrowserWindow` de 400×104, transparente, sem foco, `alwaysOnTop('screen-saver')`, que ignora o mouse. Fica no canto inferior direito por 5,7 s, em fila. Não aparece sobre tela cheia exclusiva; nesse caso fica só o aviso no sino.
5. Quando o jogo fecha, sai uma leitura final (`novas: []`, `fechou: true`), porque alguns emuladores só gravam ao sair.
6. O renderer ([App.jsx:255](../src/components/layout/App.jsx#L255)) manda `itens` e `catalogoLocal` (o `steam_settings/achievements.json` do Goldberg) para `conquistas_registrar` e cria a notificação "Conquista desbloqueada!".
7. Conquistas retrô: quem envia o desbloqueio ao RA é o próprio emulador, com o token gravado. No `rom:closed`, o renderer chama `conquistas-retro`, que traz as novas para a conta Arena.


## Backend — licença, conta, loja e pagamentos

O renderer fala direto com o Supabase: RPCs do PostgREST via `supabase.rpc`, `select` em tabelas e edge functions chamadas por `fetch` em `/functions/v1/<nome>`. Não existe Supabase Auth. A identidade é a **chave de licença** passada como parâmetro em cada chamada, mais HWID/IP em algumas delas. **O código do servidor (corpo das RPCs e das edge functions) não vem no app.** O que está aqui é o contrato visto pelo cliente: o que ele envia, que campos do retorno ele lê e que códigos de erro ele trata. Os campos foram deduzidos do uso no código, não de um schema.

### Cliente Supabase e identidade

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `createClient` (export `supabase`) | URL e chave publicável: [profileApi.js:81](../src/lib/api/profileApi.js#L81), [profileApi.js:83](../src/lib/api/profileApi.js#L83) | — | Cliente único do app. `auth.persistSession:false` e `autoRefreshToken:false`. Não há headers extras: o supabase-js manda `apikey`/`Authorization` com a chave publicável | [profileApi.js:104](../src/lib/api/profileApi.js#L104) |
| `m7` (fetch customizado) | `(url, init)` | `Response` sem alteração | Em HTTP 429, lê `details` (segundos) e `hint` (mensagem) do corpo JSON e liga o cooldown global (`q_`). Se o corpo não for JSON, usa 60 s | [profileApi.js:85](../src/lib/api/profileApi.js#L85) |
| `parseRateLimitErrorResponse(error)` | erro do supabase-js | `{segundos, mensagem}` ou `null` | Detecta rate limit por `code === "PT429"`, `status 429` ou `message === "rate_limit"`. Segundos vêm de `details`, texto de `hint` (até 160 caracteres) | [profileApi.js:19](../src/lib/api/profileApi.js#L19), usado em [licenseGate.js:56](../src/lib/api/licenseGate.js#L56) e [profileApi.js:272](../src/lib/api/profileApi.js#L272) |
| `u0()` / `c7(fn)` | — | `{liberaEm, mensagem, segundosRestantes}` | Estado do cooldown e assinatura dele. Mostra um aviso com contagem regressiva. **Não bloqueia** as requisições | [profileApi.js:64](../src/lib/api/profileApi.js#L64), [MaintenanceGate.jsx:19](../src/components/layout/MaintenanceGate.jsx#L19) |
| `arenaAPI.hwid()` (IPC `identity:hwid`) | — | string | `node-machine-id` `machineId(true)`. Se falhar, usa `hostname-platform-arch` | [preload.js:12](../electron/preload.js#L12), [main.js:925](../electron/main.js#L925), cache em [profileApi.js:161](../src/lib/api/profileApi.js#L161) |
| `arenaAPI.ip()` (IPC `identity:ip`) | — | string ou `null` | IP público via `api.ipify.org` (timeout de 5 s). O cliente manda `"unknown"` quando vem nulo | [preload.js:13](../electron/preload.js#L13), [main.js:930](../electron/main.js#L930) |
| `useArenaStore` (zustand `persist`) | chave `arena-box-launcher`, `version: 19` | — | Guarda `licenseKey`, `activatedAt`, `licenseFlags` e `chaveManutencao` em memória. **Só `lastLicenseKey`** e o carrinho local `cartByLicense` vão para o localStorage | [arenaStore.js:4](../src/store/arenaStore.js#L4), [arenaStore.js:364](../src/store/arenaStore.js#L364), [arenaStore.js:366](../src/store/arenaStore.js#L366) |

- **Modelo de identidade:** `license_key` + `hwid` + `ip`. O servidor amarra a licença a um HWID (`hwid_mismatch`). As RPCs não usam o mesmo nome de parâmetro: `p_key` em `validate_license`, `get_license_profile`, `update_license_profile`, `get_referral_state`, `launcher_ping`, `manutencao_entrar` e `get_maintenance_state`; `p_license_key` em todas as outras.
- **Cache de validação:** `localStorage["arena:license-gate"] = {key, ts}`, válido por 6 h ([licenseGate.js:233](../src/lib/api/licenseGate.js#L233)). É apagado em `clearLicense` ([arenaStore.js:25](../src/store/arenaStore.js#L25)).
- Os fetch diretos às edge functions montam à mão `Content-Type`, `apikey` e `Authorization: Bearer <chave publicável>`, com a URL base repetida em [PcSwapScreen.jsx:24](../src/components/license/PcSwapScreen.jsx#L24), [EmailConfirmModal.jsx:9](../src/components/onboarding/EmailConfirmModal.jsx#L9), [PurchaseModal.jsx:22](../src/components/store/PurchaseModal.jsx#L22), [CheckoutPage.jsx:19](../src/components/store/CheckoutPage.jsx#L19) e [CheckoutPix.jsx:14](../src/components/store/CheckoutPix.jsx#L14).

### Licença e conta

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `validate_license` | `p_key`, `p_hwid`, `p_ip` | `ok`, `reason` (`invalid_key`, `hwid_mismatch`, `revoked`, `maintenance`), `banned`, `maintenance`, `licenca_ok`, `message`, `license.activated_at`. O cliente acrescenta `hwid` e `ip` | Login e revalidação. Confere se a chave existe, está ativa e pertence a este PC | wrapper [licenseGate.js:50](../src/lib/api/licenseGate.js#L50). Usado em [LoginScreen.jsx:77](../src/components/license/LoginScreen.jsx#L77), [LoginScreen.jsx:51](../src/components/license/LoginScreen.jsx#L51), [sessionWatcher.js:24](../src/lib/sessionWatcher.js#L24), [licenseGate.js:285](../src/lib/api/licenseGate.js#L285), [App.jsx:754](../src/components/layout/App.jsx#L754) |
| `get_license_profile` | `p_key` | objeto perfil (`null` em erro): `nome`, `telefone`, `email`, `apelido`, `apelido_tag`, `avatar_url`, `friend_code`, `referred_by`, `nascimento`, `activated_at`, `bio`, `banner_url`, `redes`, `chat_admin`, `modo_launcher`… e as flags `has_*` (`has_comfort`, `has_lancamentos`, `has_arena_expand`, `has_arena_mobile`, `has_licenca_adicional`, `has_conquistas`, `has_photos`) | Carrega o cadastro e os planos da licença. `WS()` extrai as `has_*` para `licenseFlags` | [licenseGate.js:108](../src/lib/api/licenseGate.js#L108). Usado em [App.jsx:388](../src/components/layout/App.jsx#L388), [CheckoutPix.jsx:156](../src/components/store/CheckoutPix.jsx#L156), [CheckoutPage.jsx:145](../src/components/store/CheckoutPage.jsx#L145), [HomePage.jsx:132](../src/pages/HomePage.jsx#L132), [SettingsPage.jsx:98](../src/pages/SettingsPage.jsx#L98), [CreatorPanelPage.jsx:62](../src/pages/CreatorPanelPage.jsx#L62) e outros |
| `update_license_profile` | `p_key`, `p_nome`, `p_telefone`, `p_email`, `p_friend_code` (sempre `null`) | perfil atualizado, repassado a `onDone`/`onSalvo`. Lança o erro, cujo `message` é traduzido por `zs()` | Grava nome, telefone e e-mail. Pela forma como o cliente chama, `null` significa "não alterar" | [licenseGate.js:149](../src/lib/api/licenseGate.js#L149). Usado em [ProfileDataModal.jsx:69](../src/components/modals/ProfileDataModal.jsx#L69), [ProfileEditModal.jsx:48](../src/components/profile/ProfileEditModal.jsx#L48) |
| `set_friend_code` | `p_license_key`, `p_novo` | `ok`, `code`, `msg` (texto de erro mostrado ao usuário) | Troca o código de indicação. O cliente normaliza antes para A-Z0-9, de 4 a 16 caracteres ([licenseGate.js:180](../src/lib/api/licenseGate.js#L180)) | [licenseGate.js:170](../src/lib/api/licenseGate.js#L170). Usado em [InviteCodeEditor.jsx:89](../src/components/creators/InviteCodeEditor.jsx#L89) |
| `get_referral_state` | `p_key` | `earned_cents`, `withdrawn_cents`, `locked_cents`, `withdrawable_cents`, `balance_cents` (este só no checkout), `credits[]`, `withdrawals[].status` | Carteira de indicação/criador: comissões, saques e saldo que pode ser usado na loja | wrapper [licenseGate.js:196](../src/lib/api/licenseGate.js#L196), chamado direto em [CheckoutPage.jsx:145](../src/components/store/CheckoutPage.jsx#L145) e [PurchaseModal.jsx:188](../src/components/store/PurchaseModal.jsx#L188) |
| `request_withdrawal` | `p_license_key`, `p_amount_cents`, `p_pix_key`, `p_pix_key_type` (`cpf`, `phone`, `email` ou `random`) | Lança o erro, tratado pelo texto: `rate_limit`/PT429, `insufficient`, `multiple of 5000`, `minimum withdrawal`, `pending withdrawal already exists`, `license not found or inactive`, `pix_key` | Pede saque PIX. O cliente exige no mínimo R$ 50 e múltiplos de R$ 50 | [licenseGate.js:221](../src/lib/api/licenseGate.js#L221). Usado em [WithdrawModal.jsx:145](../src/components/creators/WithdrawModal.jsx#L145), erros em [WithdrawModal.jsx:38](../src/components/creators/WithdrawModal.jsx#L38) |
| `record_tos_acceptance` | `p_license_key`, `p_version`, `p_device_id` (= HWID), `p_app_version` | só `error`. Devolve `{ok}` local | Registra o aceite dos termos. A versão vem de `system_config.tos_version` ([legalApi.js:16](../src/lib/api/legalApi.js#L16)) | [addonOffersApi.js:21](../src/lib/api/addonOffersApi.js#L21). Usado em [App.jsx:479](../src/components/layout/App.jsx#L479) |
| `launcher_ping` | `p_key` | `online`, `online_real`, `no_chat`, `aviso`, `conversa`, `privados_nao_lidos` → `useChatStore` | Presença online e contadores do chat. Roda a cada 30 s com a janela visível e no `visibilitychange` | [chatStore.js:18](../src/store/chatStore.js#L18). Hook usado em [App.jsx:433](../src/components/layout/App.jsx#L433), também em [avisoRapidoApi.js:27](../src/lib/api/avisoRapidoApi.js#L27) |
| edge `email-enviar-codigo` (confirmação de e-mail) | body `{licenseKey, email}` | 200 → `{email}`. Erro → `erro`: `email_invalido`, `aguarde` (+`segundos`), `limite`, `licenca_invalida`, `envio_falhou`, `email_nao_configurado`, `falha_interna` (os três últimos, junto com `sem_conexao`, deixam o usuário adiar) | Envia um código de 6 dígitos para o e-mail informado | [EmailConfirmModal.jsx:13](../src/components/onboarding/EmailConfirmModal.jsx#L13). Modal aberto em [App.jsx:866](../src/components/layout/App.jsx#L866) e [SettingsPage.jsx:290](../src/pages/SettingsPage.jsx#L290) |
| `confirmar_email` | `p_license_key`, `p_codigo` | `ok`, `email`. Erro → `erro`: `codigo_errado` (+`restantes`), `expirado`, `muitas_tentativas`, `sem_codigo`, `licenca_invalida`. PT429 vira `limite` (+`hint`) | Confirma o e-mail com o código. O estado "confirmado" é lido de `get_estado_ui` ([uiStateApi.js:141](../src/lib/api/uiStateApi.js#L141)) | [EmailConfirmModal.jsx:49](../src/components/onboarding/EmailConfirmModal.jsx#L49) |

### Manutenção

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `get_maintenance_state` | `{p_key}` com `licenseKey` ou `chaveManutencao`. Sem chave, vai `{}` | `active`, `message` (até 600 caracteres), `since` | Liga ou desliga o modo manutenção. Polling a cada 60 s e no `visibilitychange` | [maintenanceApi.js:14](../src/lib/api/maintenanceApi.js#L14). Usado em [App.jsx:111](../src/components/layout/App.jsx#L111), [App.jsx:762](../src/components/layout/App.jsx#L762) |
| `manutencao_entrar` | `p_key`, `p_hwid` | `ok`, `apelido`, `tag`, `avatar_url`, `apelido_em`, `admin` | Na tela de manutenção, identifica o usuário. Se for `admin`, mostra "Entrar no launcher" (que chama `definir_modo_launcher` e revalida) | [profileApi.js:267](../src/lib/api/profileApi.js#L267). Usado em [MaintenanceAdminLogin.jsx:16](../src/components/layout/MaintenanceAdminLogin.jsx#L16) |

Quando `active` passa a `true`, o App limpa o cache de validação, guarda a chave em `chaveManutencao` e faz `clearLicense()` ([App.jsx:116](../src/components/layout/App.jsx#L116)). A partir daí a tela `MaintenanceScreen` assume ([App.jsx:750](../src/components/layout/App.jsx#L750)).

**Como funciona: login e validação da licença**

1. **Boot:** `licenseKey` não é persistida. Só `lastLicenseKey` sobrevive ([arenaStore.js:366](../src/store/arenaStore.js#L366)). Por isso o App sempre abre na `LoginScreen` ([App.jsx:768](../src/components/layout/App.jsx#L768)), com a última chave já preenchida ([LoginScreen.jsx:14](../src/components/license/LoginScreen.jsx#L14)). O `watchMaintenance` começa a consultar `get_maintenance_state` em paralelo.
2. **Entrar:** `validateLicense` pede `hwid` e `ip` ao Electron e chama `validate_license(p_key, p_hwid, p_ip)` ([licenseGate.js:46](../src/lib/api/licenseGate.js#L46)). Uma chave vazia nem sai do cliente: vira `malformed`.
3. **Respostas tratadas** ([LoginScreen.jsx:77](../src/components/license/LoginScreen.jsx#L77)):
   - `ok:true`: `setLicense(chave, license.activated_at)` e o app abre.
   - `reason:"hwid_mismatch"` sem `banned`: abre a **troca de PC** (`PcSwapScreen`).
   - `maintenance && licenca_ok`: guarda a chave em `chaveManutencao` e vai para a tela de manutenção.
   - Qualquer outra falha: `describeBannedAccess` escolhe a mensagem. A ordem é `banned`, depois rate limit (`message`), depois manutenção (`message`), e por fim o texto fixo de `qS[reason]` para `invalid_key`, `hwid_mismatch`, `revoked`, `network`, `maintenance` e `malformed` ([licenseGate.js:78](../src/lib/api/licenseGate.js#L78)).
   - Erro de rede ou PT429 vira `reason:"network"` (com `rate_limit:true` quando for PT429).
4. **Pós-login:** `get_license_profile` preenche `licenseFlags` (`has_*`) e `perfilPublico` ([App.jsx:388](../src/components/layout/App.jsx#L388)). `launcher_ping` começa a rodar a cada 30 s.
5. **Revalidação contínua:** `startSessionWatcher` chama `validate_license` a cada 5 min e no foco/visibilidade (no máximo uma vez a cada 30 s). Se vier `ok:false` com motivo que não seja de rede, ou qualquer falha durante manutenção, ele faz logout com a mensagem ([sessionWatcher.js:28](../src/lib/sessionWatcher.js#L28)).
6. **Antes de jogar ou baixar:** `refreshLicense()` usa o cache de 6 h. Se o cache venceu, revalida, e qualquer `ok:false` faz `clearLicense` com a mensagem e lança erro ([licenseGate.js:268](../src/lib/api/licenseGate.js#L268); chamado em [GamesModal.jsx:914](../src/components/library/GamesModal.jsx#L914), [GamesModal.jsx:1040](../src/components/library/GamesModal.jsx#L1040) e [HomePage.jsx:89](../src/pages/HomePage.jsx#L89)).
7. **Saída da manutenção:** o botão "verificar" revalida a `chaveManutencao`. Com `ok`, faz login direto. Com falha que não seja de rede nem de manutenção, descarta a chave ([App.jsx:751](../src/components/layout/App.jsx#L751)).

### Troca de PC (reset de HWID)

Tudo em [PcSwapScreen.jsx](../src/components/license/PcSwapScreen.jsx). As RPCs passam pelo wrapper `bp` ([PcSwapScreen.jsx:59](../src/components/license/PcSwapScreen.jsx#L59)): PT429 vira `erro:"limite"`, outros erros viram `"falha"`. As edge functions passam por `X6` ([PcSwapScreen.jsx:32](../src/components/license/PcSwapScreen.jsx#L32)): falha de rede vira `sem_conexao`. As mensagens de erro ficam em `rx()` ([PcSwapScreen.jsx:153](../src/components/license/PcSwapScreen.jsx#L153)).

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `hwid_reset_info` | `p_license_key` | `ok`, `erro` (`sem_email`, `limite` + `mensagem`), `email_mascarado`, `gratis_disponivel`, `preco_cents` (se faltar, o cliente usa 500), `comfort`, `proxima_gratis_em`, `suporte_whatsapp` | Diz se a licença pode trocar de PC, para qual e-mail vai o código e se há troca grátis (Comfort) | [PcSwapScreen.jsx:77](../src/components/license/PcSwapScreen.jsx#L77) |
| edge `email-enviar-codigo` (finalidade HWID) | body `{licenseKey, hwid, proposito:"hwid"}` | `ok`. Erro → `aguarde` (+`segundos`), `ja_neste_pc` (libera na hora), `envio_falhou`, `email_nao_configurado` | Manda o código de 6 dígitos para o e-mail cadastrado na licença | [PcSwapScreen.jsx:81](../src/components/license/PcSwapScreen.jsx#L81) |
| `hwid_reset_verificar` | `p_license_key`, `p_hwid` (do PC novo), `p_codigo` | `ok`, `token`. Erro → `codigo_errado` (+`restantes`), `expirado`, `muitas_tentativas`, `sem_codigo`, `limite` | Confere o código e devolve o token da troca | [PcSwapScreen.jsx:87](../src/components/license/PcSwapScreen.jsx#L87) |
| `hwid_reset_gratis` | `p_license_key`, `p_token` | `ok` | Usa a troca grátis mensal do Comfort | [PcSwapScreen.jsx:99](../src/components/license/PcSwapScreen.jsx#L99) |
| edge `vega-create-hwid-pix` | body `{licenseKey, token, cpf}` (11 dígitos) | `order.pix_copy_paste`, `order.amount_cents`. Erro → `token_invalido` ou `expirado` (volta ao início), `ja_pago` (vai para "pronto"), `cpf_invalido`, `pagamento_indisponivel`, `pagamento_recusado`, `pagamento_nao_configurado` | Gera o PIX da taxa de reset | [PcSwapScreen.jsx:93](../src/components/license/PcSwapScreen.jsx#L93) |
| `hwid_reset_status` | `p_license_key`, `p_token` | `ok`, `status` (`verificado`, `aguardando_pagamento`, `concluido`), `pedido` (`pending`, `refused`, `expired`, `canceled`) | Retoma a troca e acompanha o pagamento (polling de 3 s) | [PcSwapScreen.jsx:104](../src/components/license/PcSwapScreen.jsx#L104) |

**Como funciona: troca de PC**

1. O login recebe `hwid_mismatch` e abre a `PcSwapScreen` ([LoginScreen.jsx:78](../src/components/license/LoginScreen.jsx#L78)).
2. A tela chama `hwid_reset_info` junto com o HWID local. Se der `sem_email`, oferece o WhatsApp do suporte. Qualquer outro `ok:false` mostra a tela "bloqueado" ([PcSwapScreen.jsx:208](../src/components/license/PcSwapScreen.jsx#L208)).
3. **Retomada:** se `localStorage["arena.troca-pc"][chave]` tiver `{token, pix}`, consulta `hwid_reset_status` ([PcSwapScreen.jsx:218](../src/components/license/PcSwapScreen.jsx#L218)):
   - `concluido`: vai para "pronto".
   - `aguardando_pagamento` com pedido `pending`: mostra o PIX salvo.
   - `verificado`: tenta a troca grátis e, se não der, vai para o pagamento.
4. "Enviar código" chama `email-enviar-codigo` com `proposito:"hwid"` e liga um cooldown de 60 s. Se vier `ja_neste_pc`, segue direto para `onLiberado`.
5. O usuário digita os 6 dígitos. `hwid_reset_verificar` devolve um `token`, que é salvo no localStorage. Com `gratis_disponivel`, chama `hwid_reset_gratis` e termina. Sem isso, vai para o pagamento ([PcSwapScreen.jsx:324](../src/components/license/PcSwapScreen.jsx#L324)).
6. Pagamento: com o CPF, chama `vega-create-hwid-pix`. O cliente gera o QR code localmente a partir de `pix_copy_paste` ([PixPayment.jsx:15](../src/components/license/PixPayment.jsx#L15)) e salva `{token, pix}`.
7. Faz polling de `hwid_reset_status` a cada 3 s. Com `concluido`, limpa o localStorage e mostra "PC liberado". Com pedido `refused`, `expired` ou `canceled`, volta para gerar um PIX novo ([PcSwapScreen.jsx:266](../src/components/license/PcSwapScreen.jsx#L266)).
8. 2,2 s depois de "pronto", `onLiberado` chama `validate_license` de novo. Agora o servidor deve aceitar o HWID novo, e o app faz login ([LoginScreen.jsx:50](../src/components/license/LoginScreen.jsx#L50)).

### Loja, catálogo e carrinho

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| tabela `store_games` (select) | `is_active=true` e `requires_expand=false`, paginada de 1000 em 1000 (`fetchAllPages`). Colunas em [profileApi.js:114](../src/lib/api/profileApi.js#L114) e [profileApi.js:116](../src/lib/api/profileApi.js#L116) | linhas: `price_cents`, `original_price_cents`, `free_for_all`, `promo_is_auto`, `promo_ends_at`, `thumb_url`… | Catálogo de jogos à venda, promoções do dia e vitrines dos planos | [StorePage.jsx:162](../src/pages/StorePage.jsx#L162), [StorePage.jsx:194](../src/pages/StorePage.jsx#L194), [HomePage.jsx:134](../src/pages/HomePage.jsx#L134), [storeCatalogApi.js:74](../src/lib/api/storeCatalogApi.js#L74), [storeCatalogApi.js:149](../src/lib/api/storeCatalogApi.js#L149) |
| tabela `store_packages` (select) | `is_active=true`, ordenada por `sort_order`. Ou `id=<redirect_target>` | `*` (`nome`, `price_cents`, `thumb_url`…) | Pacotes de jogos | [StorePage.jsx:162](../src/pages/StorePage.jsx#L162), [HomePage.jsx:195](../src/pages/HomePage.jsx#L195) |
| tabela `store_banners` (select) | `*`, ordenada por `sort_order` | `redirect_kind` (`game`, `package`, `page`, `url`), `redirect_target` | Banners da Home e para onde cada clique leva ([HomePage.jsx:188](../src/pages/HomePage.jsx#L188)) | [HomePage.jsx:132](../src/pages/HomePage.jsx#L132) |
| tabela `premium_ordem` (select) | `plano=<slug>`, ordenada por `posicao` | `tipo` (`loja` ou `rom`), `jogo_id` | Ordem manual das capas nas vitrines Stars/Expand (`applyPremiumOrder`) | [storeCatalogApi.js:9](../src/lib/api/storeCatalogApi.js#L9) |
| tabela `games` (select) | `requires_expand=true`, com `count` | `id`, `nome`, `thumb_url`, `fanart_url` | ROMs do Expand: capas e total de jogos do plano | [storeCatalogApi.js:76](../src/lib/api/storeCatalogApi.js#L76), [storeCatalogApi.js:95](../src/lib/api/storeCatalogApi.js#L95), [storeCatalogApi.js:155](../src/lib/api/storeCatalogApi.js#L155), [HomePage.jsx:136](../src/pages/HomePage.jsx#L136) |
| `merge_store_cart` | `p_license_key`, `p_items` (`[{kind:"game" ou "package", id}]`, no máximo 30) | `ok`, `items[]`, `error` | Junta o carrinho local (`cartByLicense`) ao do servidor quando a loja abre. Se der certo, o carrinho local é zerado | [StorePage.jsx:44](../src/pages/StorePage.jsx#L44) (chamado em [StorePage.jsx:235](../src/pages/StorePage.jsx#L235)) |
| `set_store_cart_item` | `p_license_key`, `p_kind`, `p_item_id`, `p_present` (bool) | `ok`, `items[]` | Põe (`true`) ou tira (`false`) um item do carrinho no servidor | [StorePage.jsx:61](../src/pages/StorePage.jsx#L61) (add [StorePage.jsx:335](../src/pages/StorePage.jsx#L335), remove [StorePage.jsx:346](../src/pages/StorePage.jsx#L346)) |
| `clear_store_cart` | `p_license_key` | `ok` | Esvazia o carrinho depois de uma compra | [StorePage.jsx:80](../src/pages/StorePage.jsx#L80) (chamado em [StorePage.jsx:258](../src/pages/StorePage.jsx#L258)) |
| `quote_store_cart` | `p_license_key`, `p_items`, `p_coupon_code` (ou `null`) | `ok`, `error`, `subtotal_cents`, `discount_cents`, `final_amount_cents`, `coupon.code`, `items[]` | Calcula o preço final no servidor e valida o cupom. Os códigos de erro estão logo abaixo da tabela | [CheckoutPage.jsx:123](../src/components/store/CheckoutPage.jsx#L123), [PurchaseModal.jsx:152](../src/components/store/PurchaseModal.jsx#L152) |
| `purchase_store_cart_with_credit` | `p_license_key`, `p_items`, `p_coupon_code` | `ok`, `error`, `order_id`, `amount_cents` | Paga com o saldo da carteira. O botão só habilita se `balance_cents >= final_amount_cents` | [CheckoutPage.jsx:305](../src/components/store/CheckoutPage.jsx#L305), [PurchaseModal.jsx:334](../src/components/store/PurchaseModal.jsx#L334) |
| `ensure_daily_promos` | — | ignorado | Pede ao servidor que gere ou renove as promoções automáticas do dia. Depois o cliente relê `store_games` com `promo_is_auto` | [StorePage.jsx:188](../src/pages/StorePage.jsx#L188) |
| `get_package_offers` | `p_license_key` | array de `{package_id, owned_count, total_games, fully_owned, effective_price_cents}` | Preço proporcional de cada pacote: o usuário paga só pelos jogos que ainda não tem | [StorePage.jsx:211](../src/pages/StorePage.jsx#L211) |
| `get_package_games` | `p_license_key` (ou `""`), `p_package_id` | array de jogos com `owned` | Lista os jogos de um pacote | [PackageDetailModal.jsx:35](../src/components/store/PackageDetailModal.jsx#L35) |
| `get_owned_game_ids` | `p_license_key` | array de ids | Marca como "já tem" os jogos que a licença possui | [StorePage.jsx:209](../src/pages/StorePage.jsx#L209), [GamesModal.jsx:435](../src/components/library/GamesModal.jsx#L435) |
| `redeem_code` | `p_license_key`, `p_code` | `kind` (`game`, `random_game` ou `credit`), `game_nome`, `thumb_url`, `console_slug`, `price_cents`, `credit_cents`. Os erros chegam em `error.message` (lista logo abaixo da tabela) | Resgata uma chave-presente: libera um jogo, sorteia um jogo ou credita saldo | [RedeemCodeModal.jsx:111](../src/components/store/RedeemCodeModal.jsx#L111), [RedeemCodePage.jsx:89](../src/pages/RedeemCodePage.jsx#L89) |
| `jogos_em_espera` | `p_license_key` | `jogos[]` com `{id, libera_em}`, convertido em `Map id → Date`. Cache de 2 min por licença e flags | Lançamentos ainda travados para a licença. O modal de download mostra a contagem e oferece o checkout do Stars (`lanc_checkout`) | [launchCheckout.js:16](../src/lib/launchCheckout.js#L16) (usado em [GamesModal.jsx:280](../src/components/library/GamesModal.jsx#L280), [GamesModal.jsx:1295](../src/components/library/GamesModal.jsx#L1295)) |

Erros de `quote_store_cart`, `purchase_store_cart_with_credit` e das edge functions de carrinho, traduzidos em [CheckoutPage.jsx:65](../src/components/store/CheckoutPage.jsx#L65) e [PurchaseModal.jsx:70](../src/components/store/PurchaseModal.jsx#L70): `empty_cart`, `item_unavailable`, `item_already_owned`, `package_already_owned`, `overlapping_items`, `pending_purchase_exists`, `duplicate_item`, `coupon_not_found`, `coupon_inactive`, `coupon_not_started`, `coupon_expired`, `coupon_exhausted`, `coupon_already_used`, `coupon_not_applicable`, `min_order_not_met`, `insufficient_balance`, `payment_not_configured`, `payment_unreachable`, `payment_rejected`.

Erros de `redeem_code`, procurados como substring de `error.message` ([RedeemCodeModal.jsx:19](../src/components/store/RedeemCodeModal.jsx#L19), [RedeemCodePage.jsx:23](../src/pages/RedeemCodePage.jsx#L23)): `empty_code`, `invalid_license`, `not_found`, `inactive`, `not_yet_valid`, `expired`, `exhausted`, `already_used`, `no_eligible_game`, `package_unlock_not_implemented`, `unlock_game_missing`.

**Como funciona: resgate de código**

1. O usuário abre o modal na loja ([StorePage.jsx:650](../src/pages/StorePage.jsx#L650)) ou a página `redeem` ([App.jsx:807](../src/components/layout/App.jsx#L807)) e digita a chave.
2. O cliente chama `redeem_code(p_license_key, p_code.trim())`.
3. Se houver `error`, procura os códigos acima dentro de `error.message` e mostra o texto correspondente.
4. Se der certo, renderiza o resultado pelo `kind`: `game` mostra "Jogo liberado!" e `random_game` mostra "Jogo sorteado!", os dois com capa, nome, console e valor (`price_cents`). `credit` mostra "+ `credit_cents`" e avisa que o saque PIX tem mínimo de R$ 50 ([RedeemResultCard.jsx:36](../src/components/store/RedeemResultCard.jsx#L36)).
5. A liberação em si acontece no servidor. O cliente não recarrega explicitamente `get_owned_game_ids` nem as flags depois do resgate.

### Pagamentos PIX

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| edge `vega-create-cart-pix` | body `{cartItems:[{kind,id}], licenseKey, couponCode, customer:{name, email, phone, document}}`. `document` é o CPF só com dígitos; nome, e-mail e telefone vêm de `get_license_profile` | `order` (`id`, `pix_copy_paste`, `amount_cents`), `quote`, `free`. Se não for 2xx, lê `error` | Cria o pedido e o PIX do carrinho. Com `free:true`, a compra já sai concluída | [CheckoutPage.jsx:262](../src/components/store/CheckoutPage.jsx#L262), [PurchaseModal.jsx:277](../src/components/store/PurchaseModal.jsx#L277) (quando recebe `cartItems`) |
| edge `vega-create-pix` | body `{storeGameId}` ou `{storePackageId}`, mais `licenseKey`, `couponCode` e `customer` | mesmo formato acima | PIX de item avulso. No build atual só aparece com pacote, a partir do banner da Home ([HomePage.jsx:242](../src/pages/HomePage.jsx#L242)) | [PurchaseModal.jsx:277](../src/components/store/PurchaseModal.jsx#L277) |
| edge `vega-create-addon-pix` | body `{licenseKey, addonSlug, customer, destinatario?:{nome, telefone, email}}` | `order` (`id`, `pix_copy_paste`, `amount_cents`), `error` | PIX de plano ou add-on (Comfort, Stars, Expand, combo, licença adicional ou presente) pelo gateway Vega | [CheckoutPix.jsx:220](../src/components/store/CheckoutPix.jsx#L220) |
| edge `mercadopago-create-payment` | o mesmo body do addon, mais `method:"pix"` | `order`, `error` | Mesmo papel, pelo Mercado Pago. Os dois gateways são sorteados 50/50 e um serve de reserva do outro | [CheckoutPix.jsx:22](../src/components/store/CheckoutPix.jsx#L22), [CheckoutPix.jsx:220](../src/components/store/CheckoutPix.jsx#L220) |
| `get_order_status` | `p_order_id` | `status`: `approved` libera. `refused`, `refunded`, `charge_back`/`chargeback`, `expired` e `canceled` dão erro. Qualquer outro valor mantém o polling | Acompanha o pagamento, com polling de 4 s enquanto a tela do PIX está aberta | [CheckoutPage.jsx:196](../src/components/store/CheckoutPage.jsx#L196), [PurchaseModal.jsx:223](../src/components/store/PurchaseModal.jsx#L223), [CheckoutPix.jsx:151](../src/components/store/CheckoutPix.jsx#L151) |

Erros dos add-ons ([CheckoutPix.jsx:71](../src/components/store/CheckoutPix.jsx#L71)): `addon_already_owned`, `addon_not_found`, `addon_not_sellable`, `invalid_license`, `payment_*`, `rate_limited`, `offer_not_available`, `invalid_recipient`. Os códigos que fazem o cliente tentar o outro gateway estão em `Cte` ([CheckoutPix.jsx:37](../src/components/store/CheckoutPix.jsx#L37)), e a troca gera o evento `checkout_gateway_fallback`.

**Como funciona: compra com PIX, do clique à liberação**

1. **Carrinho:** "Adicionar" ou "Comprar agora" põe o item no carrinho local e chama `set_store_cart_item(..., true)`. "Comprar agora" já abre o `CheckoutPage` ([StorePage.jsx:539](../src/pages/StorePage.jsx#L539)).
2. **Cotação:** o checkout carrega `get_license_profile` (nome, e-mail e telefone são obrigatórios) e `get_referral_state.balance_cents`. Em seguida chama `quote_store_cart`. "Aplicar cupom" chama a mesma RPC de novo com `p_coupon_code`. Se o cupom salvo deixar de valer, o cliente refaz a cotação sem ele ([CheckoutPage.jsx:165](../src/components/store/CheckoutPage.jsx#L165)).
3. **Gerar PIX:** com o CPF (11 dígitos), faz POST em `vega-create-cart-pix`. A resposta traz `order` e, às vezes, uma `quote` atualizada. Com `free:true`, vai direto para "done".
4. **QR code:** o servidor só devolve o texto copia-e-cola (`order.pix_copy_paste`). O QR é gerado no cliente com a lib `qrcode` ([CheckoutPage.jsx:574](../src/components/store/CheckoutPage.jsx#L574), [PurchaseModal.jsx:529](../src/components/store/PurchaseModal.jsx#L529), [CheckoutStatus.jsx:25](../src/components/store/CheckoutStatus.jsx#L25)).
5. **Polling:** `get_order_status(order.id)` a cada 4 s. Com `approved`, vai para "done". Com `refused`, `expired` e afins, mostra o erro e deixa revisar o carrinho.
6. **Liberação:** quem libera é o servidor. O cliente só reage. No carrinho, `onPurchased` recarrega `get_owned_game_ids` e `get_package_offers`, chama `clear_store_cart` e zera o carrinho local ([StorePage.jsx:255](../src/pages/StorePage.jsx#L255)). Nos add-ons, ao receber `approved` o cliente relê `get_license_profile` e atualiza `licenseFlags` (`has_*`) ([CheckoutPix.jsx:156](../src/components/store/CheckoutPix.jsx#L156)).
7. **Alternativa com saldo:** `purchase_store_cart_with_credit` não passa pelo PIX. Com `ok`, monta um pedido `approved` local e vai para "done".
8. **Add-ons:** `get_addon_offer` informa preço, `already_owned` e `pending_order`. Um `pending_order` faz o cliente reabrir direto o PIX pendente. Na geração, tenta Vega ou Mercado Pago em ordem sorteada e passa para o outro se o erro estiver em `Cte`.

### Ofertas, presentes e criadores

| RPC / função | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `get_addon_offer` | `p_license_key`, `p_slug` (`comfort`, `arena_mobile`, `licenca_adicional`, `lancamentos`, `arena_expand`, `combo` ou `plano.slug`) | `ok`, `error`, `price_cents`, `already_owned`, `pending_order` (`id`, `pix_copy_paste`, `amount_cents`), `credito_cents`, `preco_cheio_cents` | Preço do plano para esta licença (com abatimento dos extras que ela já tem), se já possui e se há PIX pendente | [addonOffersApi.js:92](../src/lib/api/addonOffersApi.js#L92), [storeCatalogApi.js:158](../src/lib/api/storeCatalogApi.js#L158), [CheckoutPix.jsx:113](../src/components/store/CheckoutPix.jsx#L113), [PlanBadge.jsx:47](../src/components/store/PlanBadge.jsx#L47), [ComfortInviteModal.jsx:40](../src/components/modals/ComfortInviteModal.jsx#L40), [ExpandCatalogoPage.jsx:43](../src/pages/ExpandCatalogoPage.jsx#L43) |
| `licencas_presente_minhas` | `p_license_key` | array de `{nome, email, status}`. `status` pode ser `enviado`, `enviando` ou outro (mostrado como "Esperando o PIX") | Licenças adicionais que este usuário comprou para outras pessoas | [addonOffersApi.js:121](../src/lib/api/addonOffersApi.js#L121) (usado em [LicencaAdicionalPage.jsx:15](../src/pages/LicencaAdicionalPage.jsx#L15)) |
| `get_oferta_presente` | `p_license_key` | `elegivel`, `agora` (hora do servidor, usada para corrigir o relógio local), `expira_em`, `aberto_em`, `slug` (`combo_presente`, `stars_presente` ou `expand_presente`), `horas`, `preco_cents`, `preco_cheio_cents` | Oferta-presente por tempo limitado, com contagem regressiva. Não roda em modo `arenaAPI.vitrine` | [giftOffer.js:54](../src/lib/giftOffer.js#L54) (hook em [App.jsx:578](../src/components/layout/App.jsx#L578)), [CheckoutPix.jsx:116](../src/components/store/CheckoutPix.jsx#L116) |
| `abrir_presente` | `p_license_key` | o mesmo objeto da oferta, que substitui o estado. Se `elegivel`, é devolvido | Marca o presente como aberto e inicia o prazo | [giftOffer.js:77](../src/lib/giftOffer.js#L77) (usado em [PresenteModal.jsx:102](../src/components/store/PresenteModal.jsx#L102)) |
| `get_creator_status` | `p_license_key` | `status` (`approved`, `pending` ou `rejected`), `socials`, `effective` (`sales`, `tier`, `bonus_cents`, `commission_pct`) | Situação no programa de criadores. `approved` libera o menu de criador. O App consulta a cada 45 s | [creatorApi.js:10](../src/lib/api/creatorApi.js#L10). Usado em [App.jsx:547](../src/components/layout/App.jsx#L547), [CreatorPanelPage.jsx:62](../src/pages/CreatorPanelPage.jsx#L62), [ReferralPage.jsx:33](../src/pages/ReferralPage.jsx#L33) |
| `get_creator_goals` | `p_license_key` | array de `{title, description, prize_cents, sales, target_sales, claimed}` | Metas de venda do criador, com prêmio em dinheiro | [creatorApi.js:48](../src/lib/api/creatorApi.js#L48). Usado em [CreatorPanelPage.jsx:68](../src/pages/CreatorPanelPage.jsx#L68) |
| `submit_creator_application` | `p_license_key`, `p_full_name`, `p_phone`, `p_socials` (`[{platform, url}]`), `p_avg_viewers` (sempre `null`) | Lança o erro, tratado pelo texto: `invalid_name`, `invalid_phone`, `no_socials` | Inscrição no programa de criadores | [creatorApi.js:28](../src/lib/api/creatorApi.js#L28). Usado em [CreatorApplicationModal.jsx:89](../src/components/creators/CreatorApplicationModal.jsx#L89) |
| `claim_creator_goal_rewards` | `p_license_key` | array, que o painel ignora | Credita os prêmios das metas já batidas. Roda antes de recarregar as metas | [creatorTiers.js:10](../src/lib/creatorTiers.js#L10). Usado em [CreatorPanelPage.jsx:67](../src/pages/CreatorPanelPage.jsx#L67) |
| tabela `creator_tiers` (select) | `is_active=true`, ordenada por `sort_order` e `threshold` | `key`, `name`, `threshold`, `bonus_cents`, `commission_pct`, `accent`, `icon`, `prismatic`, `tagline`, `perks` | Degraus do programa de criadores. Se vier erro ou nada, usa `DEFAULT_CREATOR_TIERS` ([creatorTiers.js:19](../src/lib/creatorTiers.js#L19)) | [creatorTiers.js:102](../src/lib/creatorTiers.js#L102) |
| tabela `site_settings` (select) | `id=1`, colunas `checkout_url` e `download_url` | `checkout_url` | Base do link de convite, montado como `?src=ref_<CODIGO>&utm_campaign=friend` | [InviteCodeEditor.jsx:19](../src/components/creators/InviteCodeEditor.jsx#L19) |

### Pontos de atenção (comportamento do cliente)

- `refreshLicense` faz logout em **qualquer** `ok:false`, incluindo `reason:"network"` e rate limit, quando o cache de 6 h venceu ([licenseGate.js:289](../src/lib/api/licenseGate.js#L289)). O `sessionWatcher` ignora explicitamente as falhas de rede ([sessionWatcher.js:28](../src/lib/sessionWatcher.js#L28)).
- As edge functions são chamadas com o `fetch` global e não passam pelo wrapper `m7`. Por isso um 429 delas não aciona o aviso global de rate limit.
- O rate limit é detectado de três formas diferentes: `parseRateLimitErrorResponse` ([profileApi.js:19](../src/lib/api/profileApi.js#L19)), só `code === "PT429"` ([PcSwapScreen.jsx:67](../src/components/license/PcSwapScreen.jsx#L67), [EmailConfirmModal.jsx:56](../src/components/onboarding/EmailConfirmModal.jsx#L56)) e `message === "rate_limit"` ou PT429 ([WithdrawModal.jsx:40](../src/components/creators/WithdrawModal.jsx#L40)).
- A compra com saldo mostra "saldo insuficiente" para qualquer falha, inclusive de rede ([CheckoutPage.jsx:312](../src/components/store/CheckoutPage.jsx#L312), [PurchaseModal.jsx:341](../src/components/store/PurchaseModal.jsx#L341)).
- O PIX do carrinho não é retomado depois que o modal fecha: na tentativa seguinte o servidor responde `pending_purchase_exists`. Os add-ons retomam o PIX via `pending_order`, e a troca de PC via localStorage.
- O aceite dos termos é gravado localmente mesmo quando `record_tos_acceptance` falha ([App.jsx:479](../src/components/layout/App.jsx#L479), [App.jsx:489](../src/components/layout/App.jsx#L489)).


## Backend — perfil, catálogo, analytics, suporte e admin

O renderer fala direto com o Supabase usando o cliente exportado como `supabase` em [profileApi.js:104](../src/lib/api/profileApi.js#L104). A URL do projeto e a chave publishable estão em [profileApi.js:81-83](../src/lib/api/profileApi.js#L81). O código do servidor (corpo das RPCs, edge functions, políticas RLS) **não está no app**: o que segue é o contrato do jeito que o cliente o usa, ou seja, o que ele envia, quais campos do retorno lê e quais erros trata. O nome do campo de licença muda conforme a família. RPCs de perfil, aviso rápido e admin recebem `p_key` + `p_hwid` (HWID de `getHardwareId`, [profileApi.js:161](../src/lib/api/profileApi.js#L161)). Catálogo, analytics e conteúdo recebem `p_license_key`. As edge functions recebem `license_key` no body.

Regras que valem para todas as chamadas desta seção:
- **Rate limit global.** O `fetch` do cliente é embrulhado por `m7` ([profileApi.js:85](../src/lib/api/profileApi.js#L85)). Qualquer HTTP 429 liga um bloqueio global com `details` (segundos) e `hint` (mensagem), que a UI lê por `u0`/`c7`. Nos erros de RPC, `parseRateLimitErrorResponse` ([profileApi.js:19](../src/lib/api/profileApi.js#L19)) reconhece `code: "PT429"`, `status: 429` ou `message: "rate_limit"` e usa `hint` (até 160 caracteres) como texto para o usuário.
- **Paginação.** Catálogos grandes passam por `fetchAllPages` ([profileApi.js:134](../src/lib/api/profileApi.js#L134)): `.range()` em páginas de 1000, com teto de cerca de 50 mil linhas.

### Perfil

| RPC / função / tabela | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `definir_apelido` | `p_key`, `p_hwid`, `p_apelido` (com trim) | `ok`, `apelido`, `tag`, `apelido_em`. Falha: `motivo` = `cedo` (com `libera_em` e `atual{apelido,tag,apelido_em,avatar_url}`), `sem_licenca`, `tamanho`, `caracteres`, `proibido`, `lotado` | Define ou troca o apelido; a tag vem do servidor. O cliente valida 3–16 caracteres e um intervalo de 60 dias entre trocas (admin isento) | [profileApi.js:191](../src/lib/api/profileApi.js#L191) ← [NicknameModal.jsx:113](../src/components/profile/NicknameModal.jsx#L113) |
| `definir_console_favorito` | `p_key`, `p_hwid`, `p_slug` (ou `null`) | `ok`, `console_favorito` (objeto com `slug`) | Console favorito mostrado no perfil | [profileApi.js:474](../src/lib/api/profileApi.js#L474) ← [ProfileImageEditor.jsx:164](../src/components/profile/ProfileImageEditor.jsx#L164) |
| `definir_contas_externas` | `p_key`, `p_hwid`, `p_steam` (SteamID; `""` desvincula; `null` não mexe), `p_epic` (`true` ou `null`) | `ok`, `perfil_steam` (o cliente compara com `profiles/<steamId>`), `perfil_epic` | Publica no perfil os vínculos Steam/Epic detectados no PC. Também é sincronizado automaticamente no boot quando a licença tem Comfort | [profileApi.js:522](../src/lib/api/profileApi.js#L522) ← `H5` ([App.jsx:429](../src/components/layout/App.jsx#L429), [StoreConnectionScreen.jsx:121](../src/components/library/StoreConnectionScreen.jsx#L121)), `F7` ([StoreConnectionScreen.jsx:130](../src/components/library/StoreConnectionScreen.jsx#L130)) |
| `definir_modo_launcher` | `p_key`, `p_hwid`, `p_ligado` | `ok`, `modo_launcher` | Liga ou desliga o "modo launcher", que deixa um admin entrar durante a manutenção. Depois da troca o cliente consulta a manutenção de novo | [profileApi.js:314](../src/lib/api/profileApi.js#L314) ← [MaintenanceAdminLogin.jsx:40](../src/components/layout/MaintenanceAdminLogin.jsx#L40), [SettingsPage.jsx:75](../src/pages/SettingsPage.jsx#L75) |
| `definir_nascimento` | `p_key`, `p_hwid`, `p_data` (`AAAA-MM-DD`, gerado por `parseBirthDate`) | `ok`, `nascimento`. Falha: `motivo: "data_invalida"` | Data de nascimento (aniversário no perfil). O cliente exige ano ≥ 1920 e idade ≥ 4 anos | [profileApi.js:356](../src/lib/api/profileApi.js#L356) ← [BirthdayModal.jsx:36](../src/components/modals/BirthdayModal.jsx#L36), [ProfileDataModal.jsx:77](../src/components/modals/ProfileDataModal.jsx#L77) |
| `salvar_perfil` | `p_key`, `p_hwid`, `p_bio`, `p_favoritos` (até 6 ids), `p_banner_url`, `p_opcoes` (`{aniversario, recentes, estatisticas, destaques, conquistas}`) | `ok`, `bio`, `banner_url`, `jogos_favoritos`, `perfil_opcoes`. Falha: `motivo` = `bio_longa` (140) ou `banner_invalido` | Salva bio, jogos em destaque, capa e quais seções do perfil aparecem | [profileApi.js:438](../src/lib/api/profileApi.js#L438) ← [ProfileEditModal_2.jsx:88](../src/components/profile/ProfileEditModal_2.jsx#L88) |
| `perfil_publico` | `p_avatar_id` (sem licença) | Objeto inteiro com `ok`: `apelido`, `apelido_tag`, `avatar_url`, `banner_url`, `bio`, `chat_admin`, `comfort`, `expand`, `stars`, `redes`, `console_favorito`, `perfil_steam`, `perfil_epic`, `jogos_favoritos`, `estatisticas{…, tempo_favoritos}`, `top_jogo`, `top_console`, `recentes`, `aniversario`, `activated_at`, `perfil_opcoes`/`mostrar_recentes` | Mostra o perfil de outro jogador | [profileApi.js:544](../src/lib/api/profileApi.js#L544) ← [ProfilePage.jsx:15](../src/pages/ProfilePage.jsx#L15) |
| `perfil_estatisticas` | `p_key` (sem hwid) | `segundos`, `jogos`, `sessoes`, `top_jogo{nome,thumb_url,console_slug,segundos}`, `top_console{slug,nome,segundos}`, `tempo_favoritos`, `recentes`, `desde`. Se der erro, `null` | Números do próprio perfil e da saudação da Home | [profileApi.js:583](../src/lib/api/profileApi.js#L583) ← [ProfileImageEditor.jsx:52](../src/components/profile/ProfileImageEditor.jsx#L52), [PlayerGreeting.jsx:37](../src/components/layout/PlayerGreeting.jsx#L37) |
| `buscar_perfis` | `p_termo` (pelo menos 2 caracteres antes do `#`) | Array `{id (avatar_id), apelido, apelido_tag, avatar_url, chat_admin}`. Se der erro, `[]` | Busca perfis por apelido (aceita `apelido#tag`) | [profileApi.js:570](../src/lib/api/profileApi.js#L570) ← [ProcurarPerfil.jsx:29](../src/components/profile/ProcurarPerfil.jsx#L29) |
| edge `perfil-avatar`: foto estática | body `license_key`, `hwid`, `imagem` (data URL WebP 256×256, ≤ 380 KB) | `ok`, `url`. Erro: `{error:"rate_limit", mensagem}`, lido de `error.context.json()` | Troca a foto de perfil estática | [profileApi.js:228](../src/lib/api/profileApi.js#L228) ← [NicknameModal.jsx:132](../src/components/profile/NicknameModal.jsx#L132), [ProfileImageEditor.jsx:116](../src/components/profile/ProfileImageEditor.jsx#L116) |
| edge `perfil-avatar`: capa estática | igual à foto + `tipo: "banner"`; `imagem` WebP 3000×1200, ≤ 2500 KB | `ok`, `url`. HTTP 413 vira `{grande:true}` e o cliente reenvia com ≤ 860 KB | Troca a capa do perfil (só Comfort na UI) | [profileApi.js:383](../src/lib/api/profileApi.js#L383) ← [ProfileImageEditor.jsx:116-118](../src/components/profile/ProfileImageEditor.jsx#L116) |
| edge `perfil-avatar`: `acao:"animado_url"` | `license_key`, `hwid`, `tipo` (`avatar`/`banner`), `ext` (`gif`/`webp`/`webm`), `recorte` (`"x,y,w,h"` de 0 a 1), `acao` | `ok`, `caminho`, `token` (upload assinado no bucket `avatares`) | Passo 1 da mídia animada (Comfort): pede um slot de upload | [profileApi.js:755](../src/lib/api/profileApi.js#L755) ← [ProfileImageEditor.jsx:103](../src/components/profile/ProfileImageEditor.jsx#L103) |
| edge `perfil-avatar`: `acao:"animado_confirmar"` | mesmo body, com `acao:"animado_confirmar"` | `ok`, `url` (pode terminar em `#r=x,y,w,h`, lido por `parseCropFragment`, [profileApi.js:714](../src/lib/api/profileApi.js#L714)). Erros tratados em `G_`: `rate_limit`, `sem_plano`, `sem_comfort`, `grande`, `formato` | Passo 3: valida o arquivo enviado e publica a URL final | [profileApi.js:783](../src/lib/api/profileApi.js#L783) (erros: [profileApi.js:691](../src/lib/api/profileApi.js#L691)) |
| Storage bucket `avatares` | `uploadToSignedUrl(caminho, token, blob, {contentType, upsert:true})` | Só `error` | Recebe o arquivo animado bruto (GIF/WebP/WebM) | [profileApi.js:774](../src/lib/api/profileApi.js#L774) |
| edge `steam-capas` | `license_key` (do store), mais `appids[]` **ou** `nomes[]`. Lotes de 30, agrupados por 150 ms (`iv`) | `ok`, `capas{appid ou nome → url}`. Cache em localStorage `arena:capas-sgdb` (nomes com prefixo `nome:`) | Capas para jogos das lojas conectadas: por appid quando o cache local da Steam não tem; por nome para EA/Ubisoft/Battle.net/Xbox | [profileApi.js:912](../src/lib/api/profileApi.js#L912), [:928](../src/lib/api/profileApi.js#L928) ← `M7`/`D7` em [StoreConnectionScreen.jsx:236](../src/components/library/StoreConnectionScreen.jsx#L236) |
| edge `steam-biblioteca` | `license_key`, `steam_id` | `ok`, `privado`, `jogos[]`, `motivo` (`sem_chave`, `limite`, `steam_fora`, `licenca`, `sem_comfort`). Exceção vira `{ok:false, motivo:"steam_fora"}`. Cache em memória quando ok e não privado; `$7` limpa | Biblioteca Steam completa (inclui não instalados), mesclada com a local por `V5` | [profileApi.js:1045](../src/lib/api/profileApi.js#L1045) ← [StoreConnectionScreen.jsx:85](../src/components/library/StoreConnectionScreen.jsx#L85), [ConnectionsPage.jsx:69](../src/pages/ConnectionsPage.jsx#L69) |

**`R2_BUCKETS` e `buildBucketUrl`** ([profileApi.js:118-130](../src/lib/api/profileApi.js#L118)). `R2_BUCKETS` mapeia nome do bucket para a URL pública `pub-….r2.dev` (endereços na própria linha 118; não estão copiados aqui). `buildBucketUrl(bucket, key)` aplica `encodeURIComponent` em cada segmento da chave e lança `unknown bucket: …` para nome desconhecido. No bundle a função se chamava `E5`; o inventário a chama de `bucketUrl`.
- `arenabox`: pacote do sistema base. É o fallback de URL em [SystemInstallPage.jsx:317](../src/pages/SystemInstallPage.jsx#L317) quando `get_sistema_download` não traz `url`. Também vale para jogos cujo campo `bucket` seja `arenabox`.
- `retro` e `arenaboxmobile`: não aparecem literalmente em nenhum outro lugar. Só são usados quando o servidor devolve `bucket` com esse nome no jogo ou no download ([GamesModal.jsx:1416](../src/components/library/GamesModal.jsx#L1416); `store_games` tem as colunas `bucket` e `r2_prefix`, [profileApi.js:114](../src/lib/api/profileApi.js#L114)). A finalidade (ROMs retrô e conteúdo mobile) vem só do nome; o cliente não confirma.
- Se há `bucket`, o download é marcado como `source: "r2"` no analytics ([GamesModal.jsx:1447](../src/components/library/GamesModal.jsx#L1447)).

**Como funciona: upload de avatar e capa** ([ProfileImageEditor.jsx:58-130](../src/components/profile/ProfileImageEditor.jsx#L58))
1. Ao escolher o arquivo, `T7` lê os magic bytes ([profileApi.js:658](../src/lib/api/profileApi.js#L658)) e classifica como GIF, WebM, WebP animado ou estático.
2. **Estático** (ou animado sem Comfort, que entra parado). Limite do arquivo de origem: 8 MB para foto e 10 MB para capa (`validateImageFile`). O `ImageCropper` gera um data URL WebP: 256×256 e ≤ 380 KB para foto; 3000×1200 e ≤ 2500 KB para capa, baixando resolução e qualidade até caber.
3. O data URL vai em `perfil-avatar` como `imagem` (capa com `tipo:"banner"`). Se a capa voltar 413, o cliente gera de novo com ≤ 860 KB (`C7`) e reenvia uma vez.
4. **Animado** (Comfort, até 4 MB para foto e 8 MB para capa). O cropper devolve só o recorte normalizado `"x,y,w,h"`. O cliente chama `perfil-avatar` com `acao:"animado_url"` e recebe `caminho` e `token`.
5. O arquivo original sobe para o bucket `avatares` com `uploadToSignedUrl` (`upsert: true`).
6. O cliente chama `perfil-avatar` com `acao:"animado_confirmar"` e recebe a `url` final. O recorte vai no fragmento `#r=…` e é aplicado só na exibição, via CSS (`n1`).
7. Com `ok`, o cliente grava a `url` em `perfilPublico.avatar_url` ou `banner_url` no store. Nada mais é reconsultado.

### Catálogo e biblioteca

| RPC / função / tabela | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| tabela `consoles` (select) | `*` com `order(sort_order, nome)`; ou `slug, nome, thumb_url, banner_url`; `slug, nome, thumb_url`; `slug`; `game_count` | `slug`, `nome`, `thumb_url`, `banner_url`, `sort_order`, `is_active`, `game_count` | Lista de consoles. O cliente filtra `is_active !== false` e (`game_count > 0` ou console nativo); a tela de login soma `game_count` | [ConsoleSidebar.jsx:27](../src/components/nav/ConsoleSidebar.jsx#L27), [bigPictureData.js:47](../src/lib/api/bigPictureData.js#L47), [ConsolesPage.jsx:83](../src/pages/ConsolesPage.jsx#L83), [profileApi.js:501](../src/lib/api/profileApi.js#L501), [MyGamesPage.jsx:101](../src/pages/MyGamesPage.jsx#L101), [LoginScreen.jsx:32](../src/components/license/LoginScreen.jsx#L32), [HomePage.jsx:132](../src/pages/HomePage.jsx#L132) e outros |
| `get_console_games_for_license` | `p_license_key` (ou `null`), `p_console_slug` (`null` = todos), opcionais `p_busca` + `p_limite` | Linhas de jogo: `id`, `nome`, `thumb_url`, `console_slug`, `sort_order`, `locked`, `icon_url`, `fanart_url`, `files[]{key,…}` | Catálogo de ROMs por console com o estado de liberação da licença; também faz a busca global | [GamesModal.jsx:411](../src/components/library/GamesModal.jsx#L411), [:509](../src/components/library/GamesModal.jsx#L509) (limite 160), [ConsoleSidebar.jsx:62](../src/components/nav/ConsoleSidebar.jsx#L62), [MyGamesPage.jsx:28](../src/pages/MyGamesPage.jsx#L28), [bigPictureData.js:160](../src/lib/api/bigPictureData.js#L160) (80), [profileApi.js:597](../src/lib/api/profileApi.js#L597) (30) |
| `get_native_store_games_for_license` | `p_license_key`, `p_console_slug`, `p_expand_aware: true`, `p_lancamentos_aware: true` | `id`, `nome`, `thumb_url`, `locked`, `requires_expand`, `free_for_all`, `sort_order`, `icon_url`, `steam_app_id`… (o cliente marca `_isPs5Native`) | Jogos nativos (PS5/PS4/Xbox/PC) visíveis para a licença, considerando Expand e Lançamentos | [GamesModal.jsx:422](../src/components/library/GamesModal.jsx#L422), [:428](../src/components/library/GamesModal.jsx#L428), [ConsoleSidebar.jsx:57](../src/components/nav/ConsoleSidebar.jsx#L57), [MyGamesPage.jsx:28](../src/pages/MyGamesPage.jsx#L28) |
| `buscar_jogos_nativos` | `p_license_key`, `p_busca`, `p_limite` | Mesma forma dos nativos | Busca por texto nos jogos nativos | [GamesModal.jsx:514](../src/components/library/GamesModal.jsx#L514) (120), [bigPictureData.js:165](../src/lib/api/bigPictureData.js#L165) (40), [profileApi.js:602](../src/lib/api/profileApi.js#L602) (18) |
| `get_native_sort_order` | `p_console_slug` | `[{id, sort_order}]` (paginado); se falhar, usa o `sort_order` de `store_games` | Ordem de exibição dos nativos num console nativo | [GamesModal.jsx:439](../src/components/library/GamesModal.jsx#L439) (uso: [:454](../src/components/library/GamesModal.jsx#L454)) |
| `get_console_download` | `p_license_key`, `p_game_id` | Ver seção de downloads | Link e arquivos para baixar uma ROM | [GamesModal.jsx:1264](../src/components/library/GamesModal.jsx#L1264) |
| `get_artes_jogos` | `p_ids` (até 300, sem repetição, ordenados) | `[{id, background_url, fanart_url, …}]`, convertido em mapa por `id`; cache em memória por conjunto de ids | Artes de fundo do Big Picture | [bigPictureData.js:132](../src/lib/api/bigPictureData.js#L132) ← [BigPictureInicio.jsx:46](../src/components/library/BigPictureInicio.jsx#L46), [BigPictureShelf.jsx:17](../src/components/library/BigPictureShelf.jsx#L17) |
| tabela `colecoes` | `slug, nome, frase, termo, matiz, grupos, ordem`, `order(ordem)` | `grupos[]{nome, termo}` (o `termo` vira regex que filtra os jogos pelo nome); `matiz` é a cor | Abas de coleções temáticas | [CollectionsPage.jsx:79](../src/pages/CollectionsPage.jsx#L79) |
| `get_colecao_jogos` | `p_slug` | Array de jogos (`nome`, `console_slug`, `fanart_url`, …), agrupado no cliente por console e ano; cache por slug | Jogos de uma coleção | [CollectionsPage.jsx:90](../src/pages/CollectionsPage.jsx#L90) |
| `get_favorite_games` | `p_license_key` | `[{game_id, kind, nome, console_slug, thumb_url, favorited_at}]` | Favoritos no servidor. Na primeira carga, migra os favoritos locais (flag `arena:favoritos-no-servidor:<key>`) | [MyGamesPage.jsx:152](../src/pages/MyGamesPage.jsx#L152) ← [:185](../src/pages/MyGamesPage.jsx#L185), [bigPictureData.js:114](../src/lib/api/bigPictureData.js#L114) |
| `set_favorite_game` | `p_license_key`, `p_game_id`, `p_favorito` | Só `error` | Marca ou desmarca favorito. Atualização otimista, sem desfazer se falhar | [MyGamesPage.jsx:174](../src/pages/MyGamesPage.jsx#L174) ← `toggleFavorite` [:211](../src/pages/MyGamesPage.jsx#L211) ([BigPicturePage.jsx:372](../src/pages/BigPicturePage.jsx#L372)) |
| `get_game_playtime` | `p_license_key`, `p_game_id` | Linha (ou `data[0]`) com `total_seconds`, `sessions`, `last_played_at`; `sessions = 0` não mostra nada | "Você jogou X · última vez há Y" | [GamePlaytime.jsx:14](../src/components/game/GamePlaytime.jsx#L14) ← [GameDetailsModal.jsx:526](../src/components/modals/GameDetailsModal.jsx#L526), [DownloadConfirmModal.jsx:150](../src/components/modals/DownloadConfirmModal.jsx#L150), [BigPictureJogoDetalhe.jsx:23](../src/components/library/BigPictureJogoDetalhe.jsx#L23) |
| `get_recent_plays` | `p_license_key`, `p_limit` (padrão 12) | `[{kind, game_id, nome, console_slug, thumb_url, last_played_at, total_seconds, sessions}]`. Se der erro, `[]` | "Continuar jogando" e ordenação por recentes | [systemRequirements.js:123](../src/lib/systemRequirements.js#L123) ← [HomePage.jsx:38](../src/pages/HomePage.jsx#L38) (12), [MyGamesPage.jsx:330](../src/pages/MyGamesPage.jsx#L330) (200), [bigPictureData.js:102](../src/lib/api/bigPictureData.js#L102) (24) |
| tabela `system_config` (`id = 1`, `.single()`) | `latest_version, changelog` ou `support_whatsapp, support_message, tos_version` | Os mesmos campos. Se a leitura falhar, `legalApi` usa padrões (`tosVersion: 1`, mensagem de suporte fixa) e a instalação mostra erro | Configuração global: versão do sistema base, WhatsApp de suporte, versão dos termos | [SystemInstallPage.jsx:196](../src/pages/SystemInstallPage.jsx#L196), [legalApi.js:16](../src/lib/api/legalApi.js#L16) (← [App.jsx:466](../src/components/layout/App.jsx#L466), [SuportePage.jsx:208](../src/pages/SuportePage.jsx#L208)) |
| `get_sistema_download` | `p_license_key` (`""` se não houver) | `r2_key`, `url`, `size` → `arenabox_r2_key`, `arenabox_url`, `arenabox_size_bytes` | Pacote do sistema base (emuladores) que o launcher baixa e extrai | [SystemInstallPage.jsx:196](../src/pages/SystemInstallPage.jsx#L196) (uso: [:317](../src/pages/SystemInstallPage.jsx#L317)) |
| tabela `test_game_sources` | `*`, `order(nome, priority)` | `id, nome, priority, source_url, source_kind (buzzheavier/gofile/torrent/direct), expected_filename, expected_size_bytes, notes` | Tela de dev que testa resolvedores de hoster e downloads em `roms/_test`. Não achei navegação para `page="test_sources"` ([App.jsx:824](../src/components/layout/App.jsx#L824)) | [DevTestDownloads.jsx:42](../src/components/settings/DevTestDownloads.jsx#L42) |

Quais consoles contam como "nativos": `{ps5, ps4, xbox-one, xbox-series}` em [GamesModal.jsx:127](../src/components/library/GamesModal.jsx#L127) e [ConsoleSidebar.jsx:11](../src/components/nav/ConsoleSidebar.jsx#L11). O mesmo conjunto mais `steam` em [pcRequirementLevels.js:206](../src/lib/pcRequirementLevels.js#L206), usado por "Meus jogos" e pelo Big Picture. Em console nativo, o GamesModal junta `get_native_store_games_for_license`, a tabela `store_games` e `get_native_sort_order`. Nos demais, junta `get_console_games_for_license` com os nativos compatíveis.

### Estado de UI

| RPC / função / tabela | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `get_estado_ui` | `p_license_key` | `estado{…}`, `email`, `email_confirmado` | Restaura o estado de UI salvo no servidor e informa se o e-mail foi confirmado (o App usa isso para abrir o modal de confirmação) | [uiStateApi.js:128](../src/lib/api/uiStateApi.js#L128) ← [App.jsx:447](../src/components/layout/App.jsx#L447); versão só de leitura [uiStateApi.js:182](../src/lib/api/uiStateApi.js#L182) ← [SettingsPage.jsx:98](../src/pages/SettingsPage.jsx#L98) |
| `salvar_estado_ui` | `p_license_key`, `p_patch` (só as chaves que mudaram; em mapas, só as subchaves que mudaram) | Só `error` | Grava no servidor as mudanças de estado de UI | [uiStateApi.js:113](../src/lib/api/uiStateApi.js#L113) |

Chaves sincronizadas, store → servidor ([uiStateApi.js:4](../src/lib/api/uiStateApi.js#L4)): `tosAcceptedVersions→tos` (número; vale o maior), `tutorialDoneBy→tutorial`, `onboardingDoneBy→onboarding`, `seenCreatorWelcome→criador_boas_vindas` (valor; o local tem prioridade), `pageTourSeenBy→tours`, `seenAnnouncements→avisos_vistos`, `ackedAnnouncements→avisos_aceitos`, `votedAnnouncements→avisos_votados` (mapas mesclados, com o local por cima). Todas por licença.

Fluxo:
1. No login, `fetchUiState` mescla o `estado` remoto no store e envia o que só existe localmente.
2. Em seguida, `subscribeUiState` observa essas 8 chaves e envia o diff 1 s depois da última mudança.
3. Ao trocar de licença, envia o que estiver pendente.
4. Chaves removidas localmente nunca são propagadas.

### Analytics

| RPC / função / tabela | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `track_events` | `p_license_key`, `p_events[]` (até 50), cada um `{event_type, payload, occurred_at, session_id, device_id, app_version, os_platform}` | Só `error`. A mensagem `invalid or inactive license` faz o lote ser descartado | Telemetria de uso e de erros, enviada em lote | [analytics.js:143](../src/lib/analytics.js#L143) |
| `play_session_start` | `p_license_key`, `p_game_id`, `p_game_label`, `p_console`, `p_emulator` (`"native"` para PC/PS5), `p_device_id`, `p_app_version` | `data` é o id da sessão; erro → `null` | Abre uma sessão de jogo (tempo jogado, recentes) | [analytics.js:186](../src/lib/analytics.js#L186) ← [GamesModal.jsx:888](../src/components/library/GamesModal.jsx#L888) |
| `play_session_heartbeat` | `p_session_id` | Ignorado | Mantém a sessão viva enquanto o jogo roda | [analytics.js:218](../src/lib/analytics.js#L218) ← [runIdRegistry.js:45](../src/lib/runIdRegistry.js#L45) |
| `play_session_end` | `p_session_id`, `p_exit_code` | Ignorado | Fecha a sessão quando o jogo é encerrado | [analytics.js:207](../src/lib/analytics.js#L207) ← [App.jsx:295](../src/components/layout/App.jsx#L295) |
| `download_job_upsert` | `p_license_key`, `p_job_id` (UUID de `newDownloadJobId`), `p_payload` (`status` = `started`/`completed`/`failed`/`canceled`, `game_id`, `console_slug`, `kind`, `source`, `hoster`, `bytes_total`, `bytes_done`, `duration_ms`, `avg_speed_bps`, `error_code`, `error_message`, com `device_id` e `app_version` acrescentados) | Ignorado | Uma linha por download, atualizada em cada etapa do job | [analytics.js:228](../src/lib/analytics.js#L228) ← início: [GamesModal.jsx:1366](../src/components/library/GamesModal.jsx#L1366), [:1457](../src/components/library/GamesModal.jsx#L1457), [EmulatorPickerModal.jsx:177](../src/components/modals/EmulatorPickerModal.jsx#L177), [EmulatorDetail.jsx:61](../src/components/settings/EmulatorDetail.jsx#L61), [SystemInstallPage.jsx:304](../src/pages/SystemInstallPage.jsx#L304); fim: [App.jsx:682](../src/components/layout/App.jsx#L682), [:703](../src/components/layout/App.jsx#L703), [:736](../src/components/layout/App.jsx#L736) |

Também ficam em `analytics.js`, mas são documentadas na seção de downloads: `renovar_link_download` ([analytics.js:423](../src/lib/analytics.js#L423)), `report_broken_link` ([analytics.js:367](../src/lib/analytics.js#L367)) e `get_store_download` ([analytics.js:435](../src/lib/analytics.js#L435)).

**Como funciona: lote de eventos** ([analytics.js:108-171](../src/lib/analytics.js#L108))
1. `trackEvent(tipo, payload)` acrescenta o evento à fila em localStorage `arena:analytics:queue`. A fila guarda no máximo 500 eventos e descarta os mais antigos. O `session_id` vem do sessionStorage `arena:analytics:session-id`. `device_id` é o HWID e `app_version` vem de `initAnalytics` ([App.jsx:214](../src/components/layout/App.jsx#L214)).
2. `flushEvents` roda a cada 5 s, quando a fila chega a 10 eventos, no `initAnalytics` e no `beforeunload`. Só envia se houver licença (`lt.ready`) e se nenhum envio estiver em andamento.
3. Pega os 50 primeiros eventos e chama `track_events`.
4. Com sucesso, tira esses eventos da fila e agenda outro envio em 100 ms se sobrou algo.
5. Com erro de licença inválida, descarta o lote na hora. Com outros erros, tenta de novo e descarta o lote após 5 falhas seguidas.

**Como funciona: sessão de jogo (start → heartbeat → end)**
1. O jogador clica em Jogar. `Id()` ([GamesModal.jsx:887](../src/components/library/GamesModal.jsx#L887)) chama `play_session_start` e registra o evento `game_session_start` com o `play_session_id`.
2. O main abre o jogo (`arenaAPI.rom.launch` para emulador, `arenaAPI.ps5.launch` para nativo) e devolve um `runId`. O renderer registra o par `runId → sessionId` com `dk` ([GamesModal.jsx:940](../src/components/library/GamesModal.jsx#L940), [:1073](../src/components/library/GamesModal.jsx#L1073)).
3. Enquanto houver pelo menos uma sessão registrada, um `setInterval` global de **5 minutos** ([runIdRegistry.js:30-47](../src/lib/runIdRegistry.js#L30)) chama `play_session_heartbeat` para cada sessão. O primeiro heartbeat sai até 5 min depois, e o timer para quando não sobra nenhuma sessão.
4. Quando o jogo fecha, o main emite `rom.onClosed`. O App ([App.jsx:291-303](../src/components/layout/App.jsx#L291)) busca o `sessionId` pelo `runId`, chama `play_session_end` com `exitCode` (padrão 0) e registra `game_session_end` com `play_time_ms`, `exit_code` e `signal`.
5. Se o launcher fechar antes do jogo, o `end` nunca é enviado. O fechamento depende do servidor, provavelmente pela falta de heartbeat.

### Conteúdo

| RPC / função / tabela | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| tabela `announcements` | `id, title, body_markdown, banner_url, media_url, lock_seconds, cta_label, cta_url, cta_page, audience, audience_addon, tone, priority, updated_at, created_at, response_mode, recurring, poll_options, poll_multi, consent_label`, `order(priority desc, created_at desc)` | Todos os campos. O público é filtrado no cliente com `licenseFlags.has_<audience_addon>` (`todos`, `com_addon` ou o oposto) | Avisos do launcher: viram notificação (id `arv:<id>:<updated_at>`) e um modal (comum, enquete ou consentimento). Recarrega a cada 60 s | [announcementsApi.js:7](../src/lib/api/announcementsApi.js#L7) ← [App.jsx:504](../src/components/layout/App.jsx#L504) |
| `cast_announcement_vote` | `p_license_key`, `p_announcement_id`, `p_option_ids[]`, `p_device_id`, `p_app_version` | `{ok}` ou `{ok:false, error}`, mas o chamador ignora o resultado | Registra o voto de um aviso `response_mode = "poll"` | [announcementActionsApi.js:19](../src/lib/api/announcementActionsApi.js#L19) ← [App.jsx:630](../src/components/layout/App.jsx#L630) |
| `record_announcement_ack` | `p_license_key`, `p_announcement_id`, `p_device_id`, `p_app_version` | Igual ao voto; o chamador ignora o resultado | Registra o aceite de um aviso `response_mode = "consent"`, que abre um modal sem botão de fechar, só "aceitar" ([App.jsx:892](../src/components/layout/App.jsx#L892)) | [announcementActionsApi.js:55](../src/lib/api/announcementActionsApi.js#L55) ← [App.jsx:648](../src/components/layout/App.jsx#L648) |
| tabela `changelog_entries` | `*`, `is_active = true`, `order(published_at desc)`, `limit 60` (página) ou `limit 6` (Home) | `kind` (`feature`/`improvement`/`fix`/`note`), `published_at` e o conteúdo exibido por `ChangelogItem` | Novidades do launcher | [ChangelogPage.jsx:94](../src/pages/ChangelogPage.jsx#L94), [HomePage.jsx:132](../src/pages/HomePage.jsx#L132) |
| tabela `legal_documents` | `slug, title, body_markdown, version, updated_at` | Só os slugs `terms`, `privacy` e `refund`, nessa ordem | Textos de Termos, Privacidade e Reembolso. O aceite é gravado por `record_tos_acceptance` (outra seção), comparando com `system_config.tos_version` | [legalApi.js:38](../src/lib/api/legalApi.js#L38) ← [TermsAcceptModal.jsx:36](../src/components/modals/TermsAcceptModal.jsx#L36) |
| tabela `tutorials` | `id, title, description, body_markdown, youtube_url, thumb_url, category, sort_order, updated_at, created_at`, `order(sort_order, created_at desc)` | Todos. `youtube_url` vira embed `youtube.com/embed/<id>`; sem `thumb_url`, usa `hqdefault.jpg` | Página de tutoriais | [TutorialMedia.jsx:7](../src/components/common/TutorialMedia.jsx#L7) ← [TutoriaisPage.jsx:24](../src/pages/TutoriaisPage.jsx#L24) |

### Suporte

| RPC / função / tabela | Parâmetros | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| edge `arena-ai-support` | `license_key`, `messages[]{role:"user"/"agent", text}` (histórico sem a saudação), `pc` (`arenaAPI.system.specs()`: `os`, `cpu`, `gpu`, `ramGB`) | `reply` (texto; `**negrito**` é renderizado). Erro: `error` do JSON vira `Error.code`, mas a UI mostra uma mensagem genérica | Chat do "Agente Arena" na página de Suporte | [SuportePage.jsx:32](../src/pages/SuportePage.jsx#L32) ← [:250](../src/pages/SuportePage.jsx#L250) |
| edge `bug-report-presign` | `license_key`, `filename`, `content_type` (pela extensão), `size` | `uploadUrl` (PUT pré-assinado no R2) e `publicUrl`. Sem um dos dois, lança `data.error` ou `presign_failed` | Gera a URL de upload de cada print do bug report | [bugReportApi.js:29](../src/lib/api/bugReportApi.js#L29) |
| IPC `arenaAPI.bugReport.putFile` (`bugreport:put-file`) | `filePath`, `uploadUrl`, `contentType` | `{ok:true}`. O main lança erro se o arquivo passar de 20 MB ou se o PUT não for 2xx (`R2 PUT <status>`) | O main lê o arquivo do disco e faz o PUT, contornando o CORS do renderer | [bugReportApi.js:43](../src/lib/api/bugReportApi.js#L43) → [preload.js:55](../electron/preload.js#L55) → [main.js:4592](../electron/main.js#L4592) |
| `submit_bug_report` | `p_license_key`, `p_message` (`título\n\ndescrição`), `p_image_urls[]` (as `publicUrl`), `p_device_id` (HWID), `p_app_version` | `data` (não é lido); só o `error` importa | Grava o relato de bug | [BugReportPage.jsx:26](../src/pages/BugReportPage.jsx#L26) ← [:121](../src/pages/BugReportPage.jsx#L121) |
| `pedir_jogo` | `p_license_key`, `p_nome` (2–120 caracteres), `p_plataforma` (até 60 ou `null`), `p_obs: null` | `ok`, `prioridade` (Comfort). Falha: `erro` = `nome` ou `muitos_abertos` (limite de 10 pedidos abertos) | Pedido de jogo que ainda não está no catálogo | [PedirJogoForm.jsx:41](../src/components/support/PedirJogoForm.jsx#L41) (em [SuportePage.jsx:395](../src/pages/SuportePage.jsx#L395)) |
| `meus_pedidos_jogo` | `p_license_key` | Array `{id, nome, plataforma, status}`; mostra até 5 com `status = "novo"` como "na fila" | Lista os pedidos do usuário | [PedirJogoForm.jsx:21](../src/components/support/PedirJogoForm.jsx#L21) |
| `aviso_rapido_publicar` | `p_key`, `p_hwid`, `p_texto` (até 280), `p_minutos` (1–1440; atalhos de 5 min a 24 h) | `ok`, `aviso`. Falha: `motivo` = `sem_permissao`, `vazio` ou `longo`; também trata rate limit | Admin publica um banner no topo do launcher de todos | [avisoRapidoApi.js:14](../src/lib/api/avisoRapidoApi.js#L14) ← [AvisoRapidoAdmin.jsx:71](../src/components/modals/AvisoRapidoAdmin.jsx#L71) |
| `aviso_rapido_encerrar` | `p_key`, `p_hwid` | `ok` | Encerra o aviso rápido em vigor | [avisoRapidoApi.js:43](../src/lib/api/avisoRapidoApi.js#L43) ← [AvisoRapidoAdmin.jsx:83](../src/components/modals/AvisoRapidoAdmin.jsx#L83) |

O aviso em vigor não é lido por estas RPCs. Ele chega pelo campo `aviso{…, expira_em}` de `launcher_ping` ([chatStore.js:18](../src/store/chatStore.js#L18), a cada 30 s). Depois de publicar ou encerrar, o cliente chama `launcherPing` na hora.

**Como funciona: envio de bug report com imagens** ([BugReportPage.jsx:76-144](../src/pages/BugReportPage.jsx#L76))
1. "Anexar fotos" chama `arenaAPI.pickImages()` (IPC `fs:pick-images`, [main.js:4574](../electron/main.js#L4574)), que devolve `{path, name, size}`. O cliente ignora arquivos acima de 20 MB e duplicados e aceita até 6 (`MAX_ATTACHMENTS`, [bugReportApi.js:3-5](../src/lib/api/bugReportApi.js#L3)).
2. O botão de enviar só habilita com título e descrição de pelo menos 3 caracteres cada.
3. As fotos sobem uma por vez ("Enviando foto i de n"). Para cada uma, `uploadBugImage` chama `bug-report-presign` e recebe `uploadUrl` e `publicUrl`.
4. Em seguida chama `arenaAPI.bugReport.putFile`. O main lê o arquivo e faz `PUT uploadUrl` com o `content-type`.
5. Com todas as `publicUrl` em mãos, o cliente chama `submit_bug_report` com a mensagem `título + "\n\n" + descrição`, o HWID e a versão do app.
6. Sucesso: evento `bug_report_submitted` e tela "Recebemos seu report!". Qualquer falha em qualquer passo aborta tudo e dispara `bug_report_failed`. As fotos que já subiram ficam no R2 sem relato associado.

### Admin e chat

Todas as RPCs de admin e de conversa passam pelo wrapper `Wa(nome, params)` ([adminApi.js:22-54](../src/lib/api/adminApi.js#L22)), que:
- injeta `p_key` (licença do store) e `p_hwid`;
- devolve o `data` inteiro quando `data.ok`;
- caso contrário devolve `{ok:false, motivo, erro}`, com `erro` traduzido pela tabela `Xee` ([adminApi.js:5](../src/lib/api/adminApi.js#L5)): `sem_permissao`, `sem_licenca`, `sem_usuario`, `sem_conversa`, `sem_addon`, `voce`, `encerrada`, `vazia`, `longa` (1000), `tamanho`, `caracteres`, `proibido`, `tag`, `tag_ocupada`;
- em erro de transporte devolve `rede: true`. `PGRST202` (função inexistente) vira "O servidor ainda não tem esta função." com `rede: false`.

| RPC / função / tabela | Parâmetros (além de `p_key`, `p_hwid`) | Retorno usado pelo cliente | Para que serve | Chamado em |
|---|---|---|---|---|
| `admin_conectados` | — | `usuarios[]{id, avatar_id, apelido, tag, nome, nome_publico, avatar_url, admin, comfort, expand, stars, conversa}` | Lista quem está online. Polling de 15 s com a aba visível | [adminApi.js:56](../src/lib/api/adminApi.js#L56) ← [AdminConectados.jsx:33](../src/components/support/AdminConectados.jsx#L33) |
| `admin_ver_usuario` | `p_alvo` | `id, avatar_id, apelido, tag, nome, avatar_url, is_active, visto_em, conversa, key, created_at, activated_at, friend_code, invite_code, indicado_por, criador, chat_admin, modo_launcher, chat_silenciado_ate, notes, email, email_confirmado_em, telefone, nascimento, hwid, ip, cloud_active, cloud_until, addons[]{slug,titulo,desde,origem}, pedidos[]{id,criado_em,addon,valor_cents,status}` | Ficha completa de uma licença (modal "Dados") | [adminApi.js:58](../src/lib/api/adminApi.js#L58) ← [AdminUsuarioDetalhe.jsx:74](../src/components/support/AdminUsuarioDetalhe.jsx#L74) |
| `admin_conversa_abrir` | `p_alvo` | `id` da conversa. O cliente abre a aba "Privados" nela | Inicia ou reabre a conversa privada com um usuário | [adminApi.js:62](../src/lib/api/adminApi.js#L62) via `abrirConversaComUsuario` [:114](../src/lib/api/adminApi.js#L114) ← [AdminConectados.jsx:63](../src/components/support/AdminConectados.jsx#L63), [AdminUsuarioDetalhe.jsx:97](../src/components/support/AdminUsuarioDetalhe.jsx#L97), [ProfileLicencaAdmin.jsx:34](../src/components/profile/ProfileLicencaAdmin.jsx#L34) |
| `admin_conversas` | — | `conversas[]{id, encerrada_em, aberta_por, nao_lidas, usuario{…}, ultima{de_admin, texto}}` | Lista as conversas abertas e encerradas. Polling de 5 s | [adminApi.js:66](../src/lib/api/adminApi.js#L66) ← [AdminConversasPrivadas.jsx:21](../src/components/support/AdminConversasPrivadas.jsx#L21) |
| `admin_conversa_ler` | `p_id`, `p_depois` (maior `id` de mensagem já visto; 0 na primeira vez) | `mensagens[]{id, de_admin, autor, avatar_url, criado_em, texto}`, `usuario{…}`, `encerrada_em`, `encerrada_por` (`"tempo"` ou nome), `usuario_viu_em`, `usuario_online` | Leitura incremental de uma conversa pelo admin. Polling de 3 s | [adminApi.js:68](../src/lib/api/adminApi.js#L68) ← [AdminConversa.jsx:27](../src/components/support/AdminConversa.jsx#L27) |
| `admin_conversa_enviar` | `p_id`, `p_texto` (até 1000) | `ok` | O admin envia uma mensagem | [adminApi.js:73](../src/lib/api/adminApi.js#L73) ← [AdminConversa.jsx:75](../src/components/support/AdminConversa.jsx#L75) |
| `admin_conversa_encerrar` | `p_id` | `ok` | Encerra a conversa (a janela do usuário fecha) | [adminApi.js:78](../src/lib/api/adminApi.js#L78) ← [AdminConversa.jsx:88](../src/components/support/AdminConversa.jsx#L88) |
| `admin_meus_addons` | — | `addons[]{slug, titulo, ativo}` | Lista os extras da própria licença do admin | [adminApi.js:82](../src/lib/api/adminApi.js#L82) ← [AdminMinhaLicenca.jsx:18](../src/components/support/AdminMinhaLicenca.jsx#L18) |
| `admin_meu_addon` | `p_slug`, `p_ativo` | `ok`. Depois o cliente chama `get_license_profile` e atualiza `licenseFlags` | Liga ou desliga um extra na própria licença para testar o produto, sem gerar pedido | [adminApi.js:99-112](../src/lib/api/adminApi.js#L99) ← [AdminMinhaLicenca.jsx:38](../src/components/support/AdminMinhaLicenca.jsx#L38) |
| `admin_meu_apelido` | `p_apelido`, `p_tag` (4 dígitos) | `ok`, `apelido`, `tag` | O admin escolhe apelido e tag sem o intervalo de 60 dias | [adminApi.js:84](../src/lib/api/adminApi.js#L84) ← [AdminMinhaLicenca.jsx:61](../src/components/support/AdminMinhaLicenca.jsx#L61) |
| `conversa_minha` | `p_id` (ou `null`), `p_depois` | `conversa{encerrada_em, por_tempo}`, `mensagens[]{id, de_admin, autor, avatar_url, criado_em, texto}` | Lado do usuário: lê a conversa aberta pela equipe. Polling de 3 s | [adminApi.js:89](../src/lib/api/adminApi.js#L89) ← [ChatPrivadoJanela.jsx:29](../src/components/chat/ChatPrivadoJanela.jsx#L29) |
| `conversa_responder` | `p_id`, `p_texto` (até 1000) | `ok`. Falha: `motivo: "encerrada"` marca a conversa como fechada | Usuário responde à equipe | [adminApi.js:94](../src/lib/api/adminApi.js#L94) ← [ChatPrivadoJanela.jsx:97](../src/components/chat/ChatPrivadoJanela.jsx#L97) |

Do lado do usuário, `launcher_ping` (a cada 30 s, [chatStore.js:14-31](../src/store/chatStore.js#L14)) devolve `conversa` (id). O `ChatPrivadoHost` ([ChatPrivadoHost.jsx:9](../src/components/chat/ChatPrivadoHost.jsx#L9)) então abre a janela modal `ChatPrivadoJanela`. Essa janela marca `#root` como `inert` e só fecha quando a conversa é encerrada.

**Quem vê as telas de admin (checagem do cliente).** A flag é `perfilPublico.chat_admin`, preenchida com `chat_admin` de `get_license_profile` ([App.jsx:388](../src/components/layout/App.jsx#L388), [:411](../src/components/layout/App.jsx#L411)). Lugares que olham essa flag:
- Item "Admin" do trilho: só aparece com `chat_admin` e fora do modo criativo ([NavRail.jsx:148](../src/components/nav/NavRail.jsx#L148)).
- `AdminPage` só renderiza com `K?.chat_admin` ([App.jsx:809](../src/components/layout/App.jsx#L809)).
- Modal de aviso rápido e modal de dados do usuário: [App.jsx:895](../src/components/layout/App.jsx#L895), [:897](../src/components/layout/App.jsx#L897).
- Botões "Dados da licença" e "Conversar" no perfil público: [ProfileLicencaAdmin.jsx:25](../src/components/profile/ProfileLicencaAdmin.jsx#L25).
- Categoria "admin" nas configurações (modo launcher): [SettingsPage.jsx:270](../src/pages/SettingsPage.jsx#L270).
- Isenção do intervalo de troca de apelido: [NicknameModal.jsx:44-46](../src/components/profile/NicknameModal.jsx#L44).
- Selo "equipe": [PlayerGreeting.jsx:28](../src/components/layout/PlayerGreeting.jsx#L28).

Durante a manutenção, o botão "Entrar no launcher admin" depende de `admin` no retorno de `manutencao_entrar` ([profileApi.js:267](../src/lib/api/profileApi.js#L267), [MaintenanceAdminLogin.jsx:28](../src/components/layout/MaintenanceAdminLogin.jsx#L28)). Tudo isso só esconde UI. A autorização real é do servidor, que responde `motivo: "sem_permissao"` tanto nas RPCs de admin ([adminApi.js:6](../src/lib/api/adminApi.js#L6)) quanto no aviso rápido ([avisoRapidoApi.js:5](../src/lib/api/avisoRapidoApi.js#L5)).


## Bugs e inconsistências encontrados

Achados durante a leitura do código para este documento. Os marcados com ✔ foram conferidos linha a linha. Os demais vêm da leitura de cada seção e valem uma segunda olhada antes de mexer. As seções [Downloads](#downloads-e-instalação-de-jogos) e [Backend — licença](#backend--licença-conta-loja-e-pagamentos) têm, cada uma, uma lista própria de "Pontos de atenção" mais detalhada.

### Afetam o usuário

| # | Problema | Onde |
|---|---|---|
| 1 ✔ | **Logout em queda de rede.** Quando o cache de 6 h da licença vence, `refreshLicense` chama `validateLicense`, que em falha de rede *devolve* `{ ok:false, reason:"network" }` em vez de lançar. O código trata isso como licença inválida e chama `clearLicense`. Abrir um jogo sem internet desloga a pessoa. | [licenseGate.js:289-293](../src/lib/api/licenseGate.js#L289-L293); chamado em [GamesModal.jsx:914](../src/components/library/GamesModal.jsx#L914), [GamesModal.jsx:1040](../src/components/library/GamesModal.jsx#L1040) |
| 2 ✔ | **Torrent não funciona.** O sidecar aponta para `electron/binaries/hydra-python-rpc/hydra-python-rpc.exe`, que não existe no fonte nem no app instalado. O `electron-builder.yml` exclui `electron/binaries/**`. Todo magnet falha. | [main.js:266](../electron/main.js#L266), [electron-builder.yml:17](../electron-builder.yml#L17), [libtorrent-manager.js:82](../electron/libtorrent-manager.js#L82) |
| 3 ✔ | **`rom:error` sem ninguém ouvindo.** Se o spawn do emulador falha, o main emite `rom:error`, mas nenhum código em `src/` registra `rom.onError`. O "jogando" não limpa e a `play_session` não fecha. Relacionado: `play_session_start` roda antes do launch, e o `catch` do launch não encerra a sessão. | [main.js:1283](../electron/main.js#L1283); [GamesModal.jsx:920](../src/components/library/GamesModal.jsx#L920), [GamesModal.jsx:947](../src/components/library/GamesModal.jsx#L947) |
| 4 ✔ | **Eventos de analytics se perdem.** `flushEvents` tira um retrato da fila, espera o `track_events` e regrava a fila a partir desse retrato. O que entrou durante o envio é sobrescrito. | [analytics.js:136-161](../src/lib/analytics.js#L136-L161) |
| 5 ✔ | **Desinstalar ROM pode apagar outro jogo.** Quando o arquivo exato não existe, `fs:delete-game-item` cai num "fingerprint" que corta o nome em 20 caracteres alfanuméricos. Ex.: dois jogos "Pokemon Mystery Dungeon Explorers of …" colidem. | [main.js:2252-2254](../electron/main.js#L2252-L2254), handler em [main.js:2589](../electron/main.js#L2589) |
| 6 | **Desinstalar jogo de PC pelo modal de detalhes deixa arquivos.** O modal manda `legacyName` sem `exePath`. O handler descarta `legacyName`, e sem `exePath` só a pasta do exe é apagada. Num exe em `Binaries/Win64`, o resto do jogo fica no disco. Pelo `GamesModal` funciona. | [GameDetailsModal.jsx:464-469](../src/components/modals/GameDetailsModal.jsx#L464-L469), [main.js:4759](../electron/main.js#L4759), [ps5-installer.js:395](../electron/ps5-installer.js#L395) |
| 7 | **Cancelar durante a extração não para o 7z.** A linha some com `dl:canceled` e volta como concluída no `dl:done`. `clear` também emite `canceled`, e o analytics marca jogos já concluídos como cancelados. | [DownloadJobRow.jsx:40](../src/components/downloads/DownloadJobRow.jsx#L40), [download-manager.js:1760-1762](../electron/download-manager.js#L1760-L1762), [App.jsx:729](../src/components/layout/App.jsx#L729) |
| 8 | **"Saldo insuficiente" para qualquer erro** em "Usar saldo", inclusive falha de rede: o fallback é `data?.error \|\| "insufficient_balance"`. | [PurchaseModal.jsx:341](../src/components/store/PurchaseModal.jsx#L341), [CheckoutPage.jsx:312](../src/components/store/CheckoutPage.jsx#L312) |
| 9 | **Jogo de PC com caminho acentuado pode aparecer como não instalado.** `readShortcutTargetsBatch` não aplica o `FORCA_UTF8` que o próprio comentário acima dele descreve. | [ps5-installer.js:337-347](../electron/ps5-installer.js#L337-L347) |
| 10 | **`gamepad:resume` pode não sair.** Se o spawn lançar de forma síncrona em `ps5:launch` ou `recomp:jogar`, o `suspend` já foi enviado e o `catch` não manda o `resume`: o controle do launcher fica mudo. | [main.js:1591](../electron/main.js#L1591), [main.js:1612-1615](../electron/main.js#L1612-L1615), [main.js:1647-1650](../electron/main.js#L1647-L1650) |
| 11 | **Trava `emuLancando` não é solta em erro** antes do spawn. Segura a atualização automática daquele emulador por até 60 s. | [main.js:1358](../electron/main.js#L1358), [main.js:2047](../electron/main.js#L2047) |
| 12 | **Link quebrado reportado sem URL e sem filtro.** Lê `.url`, que o snapshot do download não tem, e reporta em qualquer erro. | [App.jsx:718](../src/components/layout/App.jsx#L718), [download-manager.js:616](../electron/download-manager.js#L616) |
| 13 | **Senha do servidor escolhido é descartada.** O map de fontes não copia `password`. | [GameDetailsModal.jsx:245](../src/components/modals/GameDetailsModal.jsx#L245), [GameDetailsModal.jsx:440](../src/components/modals/GameDetailsModal.jsx#L440) |
| 14 | **PIX pendente se perde** no carrinho e na compra avulsa: fechar o modal perde o QR, e a próxima tentativa recebe `pending_purchase_exists`. Add-ons e troca de PC retomam. | [CheckoutPix.jsx:131](../src/components/store/CheckoutPix.jsx#L131), [PcSwapScreen.jsx:109](../src/components/license/PcSwapScreen.jsx#L109) |
| 15 | **Aceite de termos, voto e ciência de aviso ficam gravados mesmo se a RPC falhar.** O estado local é marcado antes e o retorno é ignorado. | [App.jsx:479-489](../src/components/layout/App.jsx#L479-L489), [App.jsx:628](../src/components/layout/App.jsx#L628), [App.jsx:646](../src/components/layout/App.jsx#L646) |
| 16 | **Cloud de jogo nativo sempre responde `ludusavi_missing`**: o `ludusavi.exe` não está em `electron/bin`. É um fallback previsto no código, mas, como está, o recurso não funciona. | [cloud-saves.js:8-11](../electron/cloud-saves.js#L8-L11), [cloud-saves.js:172-185](../electron/cloud-saves.js#L172-L185) |

### Segurança

| # | Problema | Onde |
|---|---|---|
| S1 ✔ | **Cloud sem validação de caminho.** `item.relPath` vem do renderer e vai direto para `path.join(base, relPath)`. O restore extrai o zip baixado por cima de `sistema/` inteiro. | [cloud-saves.js:215](../electron/cloud-saves.js#L215), [cloud-saves.js:245](../electron/cloud-saves.js#L245) |
| S2 | **`hoster:resolve` devolve os headers inteiros ao renderer**, incluindo o `Cookie: accountToken` do gofile. É só para debug, mas está exposto no `arenaAPI`. | [main.js:3165](../electron/main.js#L3165) |
| S3 | **Instalação manual de emulador não confere o sha256**: só guarda. Só a atualização automática confere. | [emulator-manager.js:290-327](../electron/emulator-manager.js#L290-L327), [emulador-atualizacao.js:152](../electron/emulador-atualizacao.js#L152) |
| S4 | **A janela não define `setWindowOpenHandler` nem `will-navigate`.** Um link mal tratado no renderer poderia navegar a janela principal. | [main.js](../electron/main.js) (criação da janela) |
| S5 | **Telas de admin decididas no cliente** por `chat_admin` (de `get_license_profile`). Está certo *só se* cada RPC `admin_*` revalidar no servidor; vale conferir isso no Supabase. | [adminApi.js:22](../src/lib/api/adminApi.js#L22) |

### Código sem uso

- **Canais IPC que ninguém chama:** `fs:recommended-install-root` (nem está no preload), `fs:read-console`, `fs:pick-archive`, `ps5:install-from-archive`, `theme:get-root`, `theme:list-available`, `theme.urlFor` e o protocolo `arena-theme://`, `sgdb:grids`, `sgdb:search`, `sgdb:icon`, `sgdb:game-assets`, `presence:clear`, `rom:list-running`, `emulator:is-installed`, `gamepad:save-mapping`, `conquistas:ler`, `ra:estado`.
- **API que não existe:** `arenaAPI.vitrine` é usada em [GamesModal.jsx:723](../src/components/library/GamesModal.jsx#L723), [GameDetailsModal.jsx:275](../src/components/modals/GameDetailsModal.jsx#L275) e [profileApi.js:857](../src/lib/api/profileApi.js#L857), mas não está no preload nem no main. Os usos têm `?.`, então não quebra.
- **Dependências sem uso:** `extract-zip` e `node-7z` (a extração usa só o binário 7z).
- **Opções ignoradas:** `gamepads` no `rom:launch` ([main.js:1290](../electron/main.js#L1290)); `swap` e `romInstall.extensions` no `dl:start`.

### Contratos e comentários divergentes

- `update_license_profile` sempre manda `p_friend_code: null`, mesmo recebendo `friendCode` ([licenseGate.js:140](../src/lib/api/licenseGate.js#L140)). Quem troca o código de fato é o `set_friend_code`.
- O checkout lê `balance_cents` de `get_referral_state`, e o painel do criador lê `withdrawable_cents`/`earned_cents`/`locked_cents` ([CheckoutPage.jsx:150](../src/components/store/CheckoutPage.jsx#L150)). Confira qual dos dois o servidor devolve.
- `get_addon_offer` é tratado de 4 jeitos diferentes (com `ok`, só `price_cents > 0`, só `ok === false`, só `already_owned`).
- O rate limit é detectado de 3 jeitos diferentes, e as edge functions chamadas por `fetch` direto não passam pelo `m7`, então um 429 delas não mostra o aviso.
- `isLinkExpiring` devolve `true` quando o link **ainda vale** ([analytics.js:391](../src/lib/analytics.js#L391)).
- `p_alvo` das RPCs de admin recebe `usuarios[].id` em umas telas e `avatar_id` em outras.
- `emulator:download` devolve o snapshot do DownloadManager, não o `jobId` que o cabeçalho de `emulator-manager.js` promete.
- `dl:start` devolve `'cancelled'`, e os jobs usam `'canceled'`.
- [updater.js:41-42](../electron/updater.js#L41-L42) fala em checagem a cada 30 min, mas o intervalo é 60 s ([updater.js:32](../electron/updater.js#L32)).
- `ps5:default-install-path`: o comentário diz "maior drive livre", mas o código pega o primeiro que existe entre D, E, F e C.


