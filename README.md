# Fantom Spotify — VRChat

Repositório de distribuição e atualização do **Fantom Spotify**, o app para Windows que
manda o áudio do Spotify (ou de qualquer som do PC) para dentro do VRChat como um
stream ao vivo, via **topaz.chat** — host da allowlist global do VRChat, sem túnel e
sem conta. Aqui ficam apenas o executável, o manifesto de atualização, o alias de
compatibilidade e este README. O código-fonte do programa é privado e não fica neste
repositório.

## O que ele faz

- **Transmite o som do PC para o VRChat** — o áudio que sai do Spotify (ou de qualquer
  app) vira um stream de rádio ao vivo: `rtspt://topaz.chat/live/<chave>`.
- **Painel HUD WinForms** (janela única, 700×680, tema ciano/verde neon): status vivo
  (OFF / INICIANDO / NO AR / ERRO), orbe animado, equalizador, relógio, chips de
  telemetria (SRC, AAC, VIDEO, ON AIR), link com **COPIAR LINK**.
- **Escolha da fonte de áudio**: lista os dispositivos de captura do Windows (dshow),
  detecta loopback (CABLE Output / Voicemeeter / Stereo Mix) e tem botão **TESTAR (2s)**
  com `mean/max dB` para confirmar que está saindo som.
- **Bitrate AAC**: 128k, 192k, 256k ou 320k.
- **Capa do vídeo**: PNG/JPG/BMP/WebP (imagem parada) ou GIF animado em 640×360 @ 15 fps
  com borda preta; sem capa, vai tela preta 320×180 (só áudio). Trocar a capa com o
  stream rodando reinicia a transmissão sozinho.
- **Chave / link**: chave `teu-…` gerada e editável; gera `rtspt://topaz.chat/live/<chave>`,
  copia para o clipboard e grava `url.txt`.
- **Iniciar / parar** a qualquer hora (o app não transmite sozinho ao abrir).
- **Reconexão automática** em 2 s se o ffmpeg cair; console de log com níveis de cor
  (ok/warn/erro) e botão LIMPAR.
- **Guia "Como usar"** embutido (instalar VB-Cable, mandar o Spotify para o CABLE Input,
  ouvir no fone pelo "Ouvir este dispositivo", gerar link e colar no player do VRChat).
- **Configuração persistente** em `%APPDATA%\Fantom Spotify\config.json` (device, bitrate,
  key, cover, auto_reconnect), com `last.log` na mesma pasta; `url.txt` fica em `%LOCALAPPDATA%\Fantom Spotify`.
- **ffmpeg embutido** (comprimido em gzip dentro do exe) — não precisa instalar nada;
  na primeira execução é extraído para `%LOCALAPPDATA%\Fantom Spotify\bin\ffmpeg.exe`
  (tamanho + SHA-256 conferidos).
- **Janela de entrada com verificação obrigatória**: antes de abrir o painel, uma janela
  confere a atualização no GitHub. Só libera o botão **Entrar** se conseguir acessar o
  GitHub e confirmar que você está na versão mais recente; se estiver desatualizado, ela
  baixa, valida MZ/PE + SHA-256, troca o exe, reabre e só então libera. Se der erro, o
  botão não libera e aparece o pedido de contato pelo Discord (**teteuzao_**) ou GitHub
  (**github.com/teteuzao**).
- **Atualização automática**: depois de entrar, o app recheca o manifesto
  `spotify-link-version.txt` no GitHub a cada 10 minutos; se a versão for mais nova,
  baixa o exe, valida MZ/PE + SHA-256, troca o arquivo por script oculto e reabre.
- **Contador de uso silencioso e anônimo**: id aleatório (`dev-` + 32 hex) em
  `%LOCALAPPDATA%\Fantom Spotify\device-id.json`, versão, arquitetura (`PC x64`) e nome/release
  do Windows. Um ping ao abrir e no máximo 1 por hora; falha é ignorada. Sem dados
  pessoais. Com Worker configurado envia `POST /ping`; sem Worker cai no contador
  diário do abacus (`teteuzao-spotify-link`).

## Como funciona

1. **VB-Audio Virtual Cable** (uma vez por PC): instale o VB-Cable e aponte o Spotify
   para `CABLE Input (VB-Audio Virtual Cable)` (Spotify → Configurações → Áudio →
   Saída de áudio do dispositivo). Para continuar ouvindo no fone, use
   Windows → Som → Gravação → `CABLE Output` → Propriedades → aba "Ouvir".
2. O app abre, lista os dispositivos e escolhe sozinho o `CABLE Output`.
3. Ao clicar **INICIAR TRANSMISSÃO**, o exe chama o ffmpeg embutido com:
   `-f dshow -audio_buffer_size 50 -i audio="<dispositivo>"` + vídeo (capa 640×360 15 fps
   ou preto 320×180) → `-c:a aac -b:a <bitrate> -ar 44100 -ac 2` + `-c:v libx264 -preset
   ultrafast -pix_fmt yuv420p -g 15 -f flv rtmp://topaz.chat/live/<chave>`.
4. O player do VRChat (ProTV / USharpVideo / VideoTXL) abre o link
   `rtspt://topaz.chat/live/<chave>` em modo Stream/Live. O áudio chega como AAC
   44,1 kHz stereo e o vídeo é a capa (ou a tela preta).
5. Se o ffmpeg sair, o app mostra o código, aguarda 2 s e reconecta (se "Reconectar se
   cair" estiver marcado).
6. Ao abrir (e a cada 10 min) o app lê `spotify-link-version.txt`; havendo versão maior,
   troca o exe e reinicia.

## Como usar

1. Baixe o `Fantom_Spotify_1.0.0.exe` da raiz do repositório (ou o asset do GitHub
   Release correspondente).
2. Abra o arquivo. O painel mostra o link atual (formato `rtspt://topaz.chat/live/<chave>`).
3. Na seção 1, confira a fonte (`CABLE Output`) e clique em **TESTAR (2s)** — precisa
   aparecer "áudio detectado: mean -xx dB". Se aparecer "silêncio", o Spotify não está
   tocando nessa saída.
4. (Opcional) Seção 2: escolha o bitrate e a **capa do vídeo** (PNG/JPG/GIF).
5. Clique em **» INICIAR TRANSMISSÃO**. O status vai para **NO AR** e o cronômetro ON AIR
   começa.
6. Clique em **COPIAR LINK** e cole o link inteiro no player do VRChat (modo Stream/Live).
7. Tela preta é normal: o vídeo é preto de propósito; o som é o Spotify.
8. Para parar, clique em **■ PARAR TRANSMISSÃO** (ou feche o app).

**Não ouve nada no VRChat?** Confira o volume do mundo (menu Audio → World > 0%), o
volume da TV do mundo e o botão **TESTAR (2s)** no painel.

## Requisitos

- Windows 10 ou 11 (x64 ou x86; .NET Framework 4.x nativo do Windows).
- Spotify Desktop (PC) tocando na saída escolhida.
- VB-Audio Virtual Cable (grátis, vb-audio.com/Cable) — ou Stereo Mix / Voicemeeter.
- Player do VRChat com suporte a stream (ProTV, USharpVideo, VideoTXL).

## Arquivos neste repositório

- `Fantom_Spotify_1.0.0.exe` — app único (WinForms, C#/.NET 4.x, protegido com ConfuserEx)
  com o ffmpeg embutido em gzip. O nome do arquivo segue `Fantom_Spotify_<versão>.exe`.
- `spotify-link-version.txt` — manifesto de atualização:
  `version=`, `exe=`, `notes=`, `sha256=`.
- `release/spotify-link-version.txt` — alias de compatibilidade (instalações antigas).
- `README.md` — este texto.

## Atualização

Ao abrir, a janela de verificação lê o manifesto no GitHub (`raw.githubusercontent.com`),
compara com a versão local (`BuildInfo.AppVersion`) e só libera o botão **Entrar** quando
a consulta dá certo e o app está atualizado. Se houver versão mais nova, ela baixa o exe,
valida PE + SHA-256, aplica (troca o arquivo por script oculto e reabre) — o painel só
abre depois disso. Sem acesso ao GitHub ou com manifesto inválido, o botão **Entrar** fica
bloqueado e a janela pede para falar pelo Discord (**teteuzao_**) ou GitHub
(**github.com/teteuzao**).

Depois de entrar, o app recheca o manifesto a cada 10 minutos. O exe é ofuscado (rename
unicode, control flow, constants, ref proxy, resources, anti debug/dump/ildasm, anti
tamper, harden, compressor).

## Contador de uso

Silencioso e anônimo: um id aleatório, a versão do app, a arquitetura (`PC x64`/`PC x86`)
e o nome/release do Windows. Sem e-mail, sem IP salvo, sem arquivos, sem conteúdo. Um
ping ao abrir e depois no máximo 1 por hora. O painel de leitura é local
(`tools\painel-uso`, fora deste repositório).

## Criador

- **Teteuzao**
- Discord: **teteuzao_**
- GitHub: **github.com/teteuzao**
