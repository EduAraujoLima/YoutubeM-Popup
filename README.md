# ytm-popup

Mini player popup do **YouTube Music** para **Linux Mint 22 MATE**, aberto por
atalho de teclado (**Super+M**).

![screenshot](docs/screenshot.png)

- Capa do álbum, título/artista e barra de progresso clicável
- Anterior · voltar 10s · tocar/pausar · avançar 10s · próxima
- Volume (lembrado entre sessões)
- **♥ Curtir** a música tocando: ela vai para as *Músicas curtidas* da sua
  conta do YouTube Music (precisa estar logado no Firefox, veja abaixo).
  O coração fica vermelho nas músicas que você já curtiu
- **Copiar link** da música tocando (`https://music.youtube.com/watch?v=…`)
  para colar onde quiser
- Busca enquanto você digita (sem precisar de Enter); Enter toca o 1º
  resultado. Também aceita colar um link do YouTube
- Fila automática ("rádio") a partir da música escolhida
- **Lista de reprodução:** o botão de lista ao lado da busca (ou `Ctrl+Q`) mostra
  a música atual e as próximas; clique numa faixa para tocá-la ou no ✕ para
  tirá-la da fila
- **Tocar a seguir com um clique:** cada resultado da busca tem um botão **＋**
  que põe a música logo depois da atual (várias seguem a ordem dos cliques),
  sem fechar a busca e sem menu de botão direito
- Música começa quase na hora (~0,3 s): a URL do áudio vem direto da API
  interna do YouTube (InnerTube) numa única requisição, sem a extração
  completa do yt-dlp. Se o YouTube recusar, o yt-dlp assume sozinho
- Pré-carregamento: os primeiros resultados da busca e as 2 próximas faixas são
  pré-carregados em segundo plano, então a música começa assim que você clica;
  a última música tocada fica pronta para continuar quando o player abre
- **Sem digitar login:** se você estiver logado no YouTube no **Firefox**, o
  player usa essa sessão automaticamente (YouTube Premium: áudio em qualidade
  Premium, recomendações da sua conta). Sem login, funciona em modo anônimo.
  O indicador no topo mostra `● conta do Firefox` ou `anônimo`.

A busca usa [ytmusicapi](https://github.com/sigma67/ytmusicapi) e o áudio toca no
[mpv](https://mpv.io). A URL do áudio vem da API InnerTube do YouTube (cliente
visionOS, que entrega as URLs prontas, sem o desafio JavaScript; mesma ideia do
`youtube-source` do Lavalink), com o [yt-dlp](https://github.com/yt-dlp/yt-dlp)
como reserva.

## Instalação (.deb)

Baixe o `.deb` mais recente em [Releases](../../releases/latest) e instale:

```bash
sudo apt install ./ytm-popup_*_all.deb
```

Depois abra **YT Music Popup** no menu uma vez (ou saia e entre na sessão).
Na primeira execução ele baixa o yt-dlp/ytmusicapi para
`~/.local/share/ytm-popup` (leva ~30 s) e registra o atalho **Super+M**.

## Atalhos

**Globais** (funcionam com o popup fechado):

| Ação | Atalho |
|---|---|
| Abrir / esconder o popup | **Super+M** |
| Próxima / anterior | **Super+Alt+→ / ←** |
| Tocar / pausar | **Super+Alt+Espaço** |
| Volume do player + / − | **Super+Alt+↑ / ↓** |
| Curtir / descurtir a música atual | **Super+Alt+L** |
| Teclas de mídia do teclado (▶❚❚ ⏭ ⏮) | funcionam via MPRIS; o player também aparece no applet de som do MATE |

**Com o popup aberto:**

| Ação | Tecla |
|---|---|
| Tocar / pausar | `Espaço` (com a busca vazia) |
| Próxima / anterior | `Ctrl+→` / `Ctrl+←` |
| Voltar / avançar 10 s | `Alt+←` / `Alt+→` |
| Volume + / − | `Ctrl+↑` / `Ctrl+↓` |
| Curtir / descurtir | `Ctrl+L` |
| Copiar o link da música | `Ctrl+Shift+C` |
| Mostrar / esconder a lista de reprodução | `Ctrl+Q` |
| Esconder | `Esc` ou clicar fora |
| Mover a janela | arrastar pelo topo (onde está "▶ YT MUSIC") |
| Voltar a abrir perto do mouse | duplo clique no topo |
| Encerrar o player | botão ⏻ |

O popup abre perto do ponteiro do mouse. Depois que você o arrasta, ele passa
a abrir sempre onde foi deixado (a posição fica em
`~/.config/ytm-popup/config.json`, em `window_pos`).

Os atalhos globais podem ser trocados em *Centro de Controle → Atalhos de
teclado → Atalhos personalizados*, ou pelo terminal:

```bash
ytm-popup-shortcut --list                # ver atalhos
ytm-popup-shortcut '<Primary><Alt>m'     # trocar o de abrir/fechar (Ctrl+Alt+M)
ytm-popup-shortcut                       # restaurar todos os padrões
```

Comandos (para usar em outros atalhos ou scripts):
`ytm-popup play-pause | next | prev | vol-up | vol-down | like | copy-link | quit`

## Login / YouTube Premium

Nada para configurar: faça login normalmente em youtube.com ou
music.youtube.com no Firefox. O ytm-popup lê os cookies do YouTube do perfil
padrão do Firefox ao abrir (e a cada 3 horas), copia **apenas** os cookies do
YouTube/Google para um arquivo privado em `$XDG_RUNTIME_DIR` (permissão 600,
apagado ao desligar) e os usa no yt-dlp e no ytmusicapi. Nenhuma senha é
lida ou digitada.

Para usar outro navegador, ou desligar, edite `~/.config/ytm-popup/config.json`:

```json
{ "cookies_from_browser": "auto" }
```

`"auto"` (Firefox, padrão) · `"chrome"` · `"chromium"` · `"brave"` · `"none"` (sempre anônimo).
Reinicie o player (⏻ e Super+M) depois de mudar.

**Áudio Premium x início rápido:** por padrão (`"fast_stream": true`) o áudio
vem pelo caminho rápido, que é anônimo (Opus ~160 kbps); a conta continua
valendo para busca e recomendações. Para usar sempre o áudio Premium da sua
conta (256 kbps) pelo yt-dlp, mais lento para começar, use
`{ "fast_stream": false }`.

Outras opções no mesmo arquivo: `volume`, `hide_on_focus_out` (true/false),
`language` (padrão `"pt"`).

## Problemas

- **Não toca / pula faixas:** o motivo exato fica em
  `~/.local/share/ytm-popup/player.log`. O yt-dlp é atualizado sozinho toda
  semana; para forçar: encerre o player (⏻), rode `ytm-popup --reset` e abra
  de novo. Se a sessão do Firefox falhar, o player toca sem a conta e avisa.
- **Depois de atualizar o .deb:** encerre o player (⏻) e abra de novo.
- **Atalho não funciona:** confira em *Centro de Controle → Atalhos de teclado*
  se outra ação usa a mesma tecla.

## Compilar o .deb

```bash
packaging/build-deb.sh          # gera dist/ytm-popup_<versão>_all.deb
```

Cada tag `v*` enviada ao GitHub gera o `.deb` e publica a Release automaticamente.

## Desinstalar

```bash
ytm-popup-shortcut --remove
```
```bash
sudo apt remove ytm-popup && rm -rf ~/.local/share/ytm-popup ~/.config/ytm-popup
```

## Licença

MIT
