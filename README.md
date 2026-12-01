# Arena Launcher — funcionalidades

> # ⚠️ RISCO DE VÍRUS
>
> ## Os jogos que o app baixa vêm de fontes de terceiros, não oficiais, e nada é verificado antes de executar.
>
> - 🔴 **Origem:** os jogos de PC são repacks da **SteamRIP**. No propio código está: *"é de onde vêm os nossos links" em megadb.js*. Os arquivos ficam em servidores públicos de upload (gofile, buzzheavier, pixeldrain, mediafire…), e as ROMs vêm de sites de ROM.
> - 🔴 **Sem verificação:** nenhum hash nem assinatura. O `.exe` baixado é extraído e executado como veio.
> - 🔴 **Já aconteceu:** o código registra uma detecção real, **`Trojan:Win32/Suschil!rfn`**, num download de 30/08/2026.
> - 🔴 **O app desliga a proteção:** quando o antivírus apaga um arquivo, o app pede para **adicionar as pastas do Arena às exclusões do Windows Defender**. Depois disso, nada baixado ali é examinado.
>
> **Prova no código e detalhes:** [Origem dos downloads e risco de malware](#origem-dos-downloads-e-risco-de-malware)

---

Descrição do app tela por tela, levantada do código em `source-reconstruido/` em 30/11/2026. Cada parte linka o código e a API que usa. O contrato técnico de cada chamada (IPC, RPCs, edge functions, chaves) está em [APIS.md](APIS.md).

## O que é o app

O Arena Launcher é um launcher de jogos para Windows, vendido por licença. Ele reúne três coisas numa interface só:

- **Jogos de console** (ROMs) rodando em emuladores. O app baixa e configura um "sistema" baseado no RetroBat, instala os emuladores sob demanda e abre cada jogo direto no emulador certo, sem mostrar o EmulationStation.
- **Jogos de PC**, chamados no código de "nativos" (o catálogo os agrupa como PS5, PS4, Xbox One e Xbox Series). O app baixa, extrai, cria um atalho e abre o `.exe`. Também lista a biblioteca do Steam e da Epic do usuário.
- **Uma loja**: licenças, planos (Comfort, Expand, Lançamentos, Combo), presentes, jogos avulsos e pacotes, com pagamento por PIX e saldo de indicação.

Por baixo:

| Parte | Tecnologia | Detalhes |
|---|---|---|
| Janela e sistema | Electron 31 (`electron/`) | Downloads, extração com 7z, emuladores, controle via SDL2 e ViGEm, atualização automática. Ver [Sistema, janela, arquivos e serviços do app](APIS.md#sistema-janela-arquivos-e-serviços-do-app). |
| Interface | React 18 + zustand (`src/`) | Remontada do bundle publicado. Idiomas: português, espanhol e inglês ([i18n.js](../src/lib/i18n.js)). |
| Backend | Supabase (RPCs + edge functions) + Cloudflare R2 | A identidade é a chave da licença. Ver [Como o app se autentica](APIS.md#como-o-app-se-autentica). |

## Origem dos downloads e risco de malware

Detalhe do aviso do topo. O que o código mostra:

- **Os links dos jogos de PC vêm da SteamRIP**, um site de repacks. O comentário em [megadb.js:7](../electron/hosters/megadb.js#L7) diz: "steamrip.com passa (é de onde vêm os nossos links)". Quando um link morre, o app pede o link atual do post da SteamRIP pela edge function `steamrip-link` ([downloadRefreshProviders.js:63](../src/lib/downloadRefreshProviders.js#L63)). O extrator trata os formatos e os arquivos de crédito desses repacks ([extractor.js:24-31](../electron/extractor.js#L24-L31), [extractor.js:225](../electron/extractor.js#L225)).
- **O arquivo em si é baixado de servidores públicos de upload:** buzzheavier, gofile, datanodes, mediafire, pixeldrain, fuckingfast, rootz, vikingfile e megadb ([hosters/index.js:10-23](../electron/hosters/index.js#L10-L23)). ROMs vêm de sites de ROM: blueroms, romsns, coolrom, romsfun e The ROM Depot (edge function `romdepot-sessao`).
- **Torrent:** o app aceita `magnet:` e `.torrent` ([main.js:3550](../electron/main.js#L3550), [GameDetailsModal.jsx:212](../src/components/modals/GameDetailsModal.jsx#L212)), mas o executável do cliente de torrent não está no fonte nem no app instalado ([main.js:266](../electron/main.js#L266)), então esse caminho falha. **Não dá para afirmar pelo código que a maior parte do catálogo é torrent.** Quantos jogos usam cada tipo de link só aparece consultando a tabela `store_games` e as fontes de download no Supabase.
- **Não há verificação de integridade dos jogos.** Não encontrei hash, assinatura nem checagem de conteúdo em [download-manager.js](../electron/download-manager.js), [extractor.js](../electron/extractor.js), [rom-installer.js](../electron/rom-installer.js) ou [ps5-installer.js](../electron/ps5-installer.js). O arquivo baixado é extraído e o `.exe` é executado como veio. Só os emuladores, que vêm do R2 da própria Arena, têm sha256, e só na atualização automática.
- **Detecção real registrada no código:** [antivirus.js:11-13](../electron/antivirus.js#L11-L13) documenta um caso de produção em 30/08/2026, `Trojan:Win32/Suschil!rfn`, num `.zip.part` que estava sendo baixado.
- **A resposta do app ao antivírus é pedir exclusão.** Quando o Defender apaga um arquivo, o app oferece "liberar as pastas", com o texto "Alguns antivírus confundem arquivos de jogo com ameaça" ([AntivirusExclusionModal.jsx:96](../src/components/modals/AntivirusExclusionModal.jsx#L96)). Com a confirmação do UAC, ele roda `Add-MpPreference -ExclusionPath` ([antivirus.js:252](../electron/antivirus.js#L252)). Depois disso, o Defender deixa de examinar tudo o que for baixado nessas pastas, inclusive um arquivo malicioso de verdade. A opção também fica em Configurações ([DefenderExclusionRow.jsx:32](../src/components/settings/DefenderExclusionRow.jsx#L32)).

Na prática: quem joga pelo app executa programas de origem de terceiros, sem verificação, e o app incentiva tirar o antivírus do caminho. Alguns alertas podem ser falsos positivos comuns em repacks, mas o app não tem como distinguir um caso do outro.

## Mapa de telas

O app não usa rotas: a tela ativa é o valor de `page` no store, e [App.jsx:792-824](../src/components/layout/App.jsx#L792-L824) escolhe o componente. O menu lateral ([NavRail.jsx](../src/components/nav/NavRail.jsx)) mostra parte dessas telas.

| `page` | No menu como | Tela | Seção |
|---|---|---|---|
| `home` | Início | [HomePage.jsx](../src/pages/HomePage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `meus_jogos` | Meus jogos | [MyGamesPage.jsx](../src/pages/MyGamesPage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `consoles` | Consoles | [ConsolesPage.jsx](../src/pages/ConsolesPage.jsx) / [ConsoleSidebar.jsx](../src/components/nav/ConsoleSidebar.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `conexoes` | Conexões (só com Steam/Epic conectado) | [ConnectionsPage.jsx](../src/pages/ConnectionsPage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `recompilados` | Recompilados | [RecompiledPage.jsx](../src/pages/RecompiledPage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `downloads` | Downloads | [DownloadsPage.jsx](../src/pages/DownloadsPage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `install` | — | [SystemInstallPage.jsx](../src/pages/SystemInstallPage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) |
| `expand_catalogo`, `lanc_catalogo` | — | [ExpandCatalogoPage.jsx](../src/pages/ExpandCatalogoPage.jsx) | [Biblioteca](#biblioteca-jogos-e-downloads) / [Loja](#loja-planos-pagamentos-e-criadores) |
| `emulators` | Emuladores | [EmulatorsPage.jsx](../src/pages/EmulatorsPage.jsx) | [Emuladores](#emuladores-controle-saves-e-conquistas) |
| `controller` | Controle | [ControllerPage.jsx](../src/pages/ControllerPage.jsx) | [Emuladores](#emuladores-controle-saves-e-conquistas) |
| `cloud` | — (nenhum item de menu nem `setPage("cloud")` literal no código; o backup automático roda ao fechar o jogo, em [App.jsx:336](../src/components/layout/App.jsx#L336)) | [CloudSavesPage.jsx](../src/pages/CloudSavesPage.jsx) | [Emuladores](#emuladores-controle-saves-e-conquistas) |
| `tutorials` | — | [TutoriaisPage.jsx](../src/pages/TutoriaisPage.jsx) | [Emuladores](#emuladores-controle-saves-e-conquistas) |
| (modo à parte) | Big Picture | [BigPicturePage.jsx](../src/pages/BigPicturePage.jsx) | [Entrada](#entrada-navegação-configurações-e-big-picture) |
| `settings` | Configurações (menu da conta) | [SettingsPage.jsx](../src/pages/SettingsPage.jsx) | [Entrada](#entrada-navegação-configurações-e-big-picture) |
| `loja` | Loja | [LojaLicencasPage.jsx](../src/pages/LojaLicencasPage.jsx) | [Loja](#loja-planos-pagamentos-e-criadores) |
| `store` | Loja (**escondido**: `hidden = true` em [profileApi.js:1085](../src/lib/api/profileApi.js#L1085)) | [StorePage.jsx](../src/pages/StorePage.jsx) | [Loja](#loja-planos-pagamentos-e-criadores) |
| `premium`, `loja_mobile`, `loja_licenca` | — | [LojaCombo.jsx](../src/components/store/LojaCombo.jsx), [ArenaMobilePage.jsx](../src/pages/ArenaMobilePage.jsx), [LicencaAdicionalPage.jsx](../src/pages/LicencaAdicionalPage.jsx) | [Loja](#loja-planos-pagamentos-e-criadores) |
| `expand_checkout`, `lanc_checkout`, `combo_checkout`, `comfort_checkout`, `presente_checkout` | Presente (só com oferta ativa) | [PlanoPagina.jsx](../src/components/store/PlanoPagina.jsx) | [Loja](#loja-planos-pagamentos-e-criadores) |
| `redeem` | — | [RedeemCodePage.jsx](../src/pages/RedeemCodePage.jsx) | [Loja](#loja-planos-pagamentos-e-criadores) |
| `indication` | Indique e ganhe (vira o painel de criador para criadores) | [ReferralPage.jsx](../src/pages/ReferralPage.jsx) / [CreatorPanelPage.jsx](../src/pages/CreatorPanelPage.jsx) | [Loja](#loja-planos-pagamentos-e-criadores) |
| `perfil` | Perfil (menu da conta) | [ProfileData.jsx](../src/components/profile/ProfileData.jsx) | [Perfil](#perfil-social-suporte-e-administração) |
| `chat` | Chat (**escondido**: `Xo = false` em [i18n.js:3](../src/lib/i18n.js#L3)) | definido em `App.jsx` | [Perfil](#perfil-social-suporte-e-administração) |
| `suporte` | Suporte (menu da conta) | [SuportePage.jsx](../src/pages/SuportePage.jsx) | [Perfil](#perfil-social-suporte-e-administração) |
| `bug` | — | [BugReportPage.jsx](../src/pages/BugReportPage.jsx) | [Perfil](#perfil-social-suporte-e-administração) |
| `novidades` | — | [ChangelogPage.jsx](../src/pages/ChangelogPage.jsx) | [Perfil](#perfil-social-suporte-e-administração) |
| `admin` | Admin (só com `chat_admin`) | [AdminPage.jsx](../src/pages/AdminPage.jsx) | [Perfil](#perfil-social-suporte-e-administração) |
| `test_sources` | — (ferramenta de dev) | [DevTestDownloads.jsx](../src/components/settings/DevTestDownloads.jsx) | [Entrada](#entrada-navegação-configurações-e-big-picture) |

As regras de visibilidade do menu ficam em [NavRail.jsx:147-149](../src/components/nav/NavRail.jsx#L147-L149). Com o `modoCriativo` ligado, os itens que vendem (Loja, Indique e ganhe, Presente) e o Admin somem.

**Índice**
1. [Entrada, navegação, configurações e Big Picture](#entrada-navegação-configurações-e-big-picture)
2. [Biblioteca, jogos e downloads](#biblioteca-jogos-e-downloads)
3. [Emuladores, controle, saves e conquistas](#emuladores-controle-saves-e-conquistas)
4. [Loja, planos, pagamentos e criadores](#loja-planos-pagamentos-e-criadores)
5. [Perfil, social, suporte e administração](#perfil-social-suporte-e-administração)
6. [Funcionalidades escondidas, mortas ou quebradas](#funcionalidades-escondidas-mortas-ou-quebradas)
