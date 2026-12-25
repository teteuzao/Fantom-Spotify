# Fantom Spotify — VRChat

Aplicativo para Windows que transmite ao vivo o áudio do Spotify (ou de qualquer som
do PC) para dentro do VRChat como um stream de rádio. Aqui ficam apenas o executável,
o manifesto de atualização, o alias de compatibilidade e este README. O código-fonte
do programa é privado e não fica neste repositório.

## O que ele faz

- **Transmite o som do PC para o VRChat** — o áudio que sai do Spotify (ou de
  qualquer app) vira um stream ao vivo que o player do VRChat abre direto.
- **Painel** (janela única, 700×816, tema escuro): status vivo (PARADO / INICIANDO /
  TRANSMITINDO / RECONECTANDO / ERRO), relógio, chips de telemetria (SRC, AAC, VIDEO,
  ON AIR) e link com **Copiar link**.
- **Escolha da fonte de áudio**: lista os dispositivos de captura do Windows,
  detecta loopback (CABLE Output / Voicemeeter / Stereo Mix) e tem botão **Testar (2s)**
  com `mean/max dB` para confirmar que está saindo som.
- **Bitrate AAC**: 128k, 192k, 256k ou 320k.
- **Capa do vídeo**: o padrão é o `logo.png` do Fantom Spotify em 640×360 @ 15 fps
  (ajustado com bordas pretas); dá para escolher PNG/JPG/BMP/WebP (imagem parada) ou GIF
  animado, e o botão **Padrão** volta ao logo (o rótulo mostra só `padrão`). Trocar a
  capa com a transmissão rodando aplica ao vivo, sem reiniciar.
- **Microfone com push-to-talk**: seção 3 do painel; escolha o microfone (troca ao vivo
  sem parar a transmissão), configure a tecla ou botão do mouse e segure **Falar
  (segure)** no painel — ou a tecla/botão configurado — para falar. Enquanto fala, a
  fonte principal abaixa (ducking) e a voz é somada ao stream; soltou, corta.
- **Botão chave do microfone (MIC chave: OFF/ON)**: um clique liga o microfone e ele
  fica no ar; clicar de novo desliga (serve para clicar uma vez só, ex.: controle do
  Quest). O push-to-talk e a tecla/botão do mouse continuam funcionando igual.
- **Amplificador de volume**: 100% (normal), 125%, 150%, 200% ou 300% (`Volume
  (Amplificador)` na seção 2). Ganho linear em float com limitador lookahead (0.95)
  antes do AAC — aumenta o volume sem clipar; em 100% o ganho fica 1 e o limitador em 1
  (transparente). Trocar com a transmissão rodando aplica na hora, sem reiniciar.
- **Chave / link**: chave `teu-…` gerada e editável; gera o link, copia para o
  clipboard e grava `url.txt`.
- **Iniciar / parar** a qualquer hora (o app não transmite sozinho ao abrir).
- **Reconexão automática** em 2 s se a transmissão cair; console de log com níveis de
  cor (ok/warn/erro) e botão Limpar.
- **Guia "Como usar"** embutido (instalar VB-Cable, mandar o Spotify para o CABLE
  Input, ouvir no fone pelo "Ouvir este dispositivo", gerar link e colar no player do
  VRChat).
- **Configuração persistente** em `%APPDATA%\Fantom Spotify\config.json` (device,
  bitrate, key, cover, auto_reconnect), com `last.log` na mesma pasta; `url.txt` fica
  em `%LOCALAPPDATA%\Fantom Spotify`.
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
  baixa o exe, valida MZ/PE + SHA-256, renomeia o exe em uso para .old, copia o novo e
  reabre com `--wait-pid`.
- **Contador de uso silencioso e anônimo**: um hit por dia, sem dados pessoais (versão,
  arquitetura `PC x64` e nome/release do Windows quando há o modo detalhado).

## Como usar

1. **VB-Audio Virtual Cable** (uma vez por PC): instale o VB-Cable e aponte o Spotify
   para `CABLE Input (VB-Audio Virtual Cable)` (Spotify → Configurações → Áudio →
   Saída de áudio do dispositivo). Para continuar ouvindo no fone, use
   Windows → Som → Gravação → `CABLE Output` → Propriedades → aba "Ouvir".
2. Baixe o `Fantom_Spotify_1.0.4.exe` da raiz do repositório (ou o asset do GitHub
   Release correspondente) e abra.
3. Na seção 1, confira a fonte (`CABLE Output`) e clique em **Testar (2s)** — precisa
   aparecer "áudio detectado: mean -xx dB". Se aparecer "silêncio", o Spotify não está
   tocando nessa saída.
4. (Opcional) Seção 2: escolha o bitrate, o **Volume (Amplificador)** (100% a 300%) e
   a **capa do vídeo** (PNG/JPG/GIF); sem escolher capa, o vídeo usa o logo do Fantom
   Spotify.
5. Clique em **Iniciar transmissão**. O status vai para **TRANSMITINDO** e o
   cronômetro ON AIR começa.
6. Clique em **Copiar link** e cole o link inteiro no player do VRChat (modo
   Stream / Live).
7. O vídeo padrão é o logo do Fantom Spotify; o som é o Spotify.
8. Para parar, clique em **Parar transmissão** (ou feche o app).

**Não ouve nada no VRChat?** Confira o volume do mundo (menu Audio → World > 0%), o
volume da TV do mundo e o botão **Testar (2s)** no painel.

## Requisitos

- Windows 10 ou 11 (x64 ou x86).
- Spotify Desktop (PC) tocando na saída escolhida.
- VB-Audio Virtual Cable (grátis, vb-audio.com/Cable) — ou Stereo Mix / Voicemeeter.
- Player do VRChat com suporte a stream (ProTV, USharpVideo, VideoTXL).

## Arquivos neste repositório

- `Fantom_Spotify_1.0.4.exe` — app único nativo (C++ Win32, ffmpeg/x264 estáticos
  embutidos). O nome do arquivo segue
  `Fantom_Spotify_<versão>.exe`.
- `spotify-link-version.txt` — manifesto de atualização: `version=`, `exe=`, `notes=`,
  `sha256=`.
- `release/spotify-link-version.txt` — alias de compatibilidade (instalações antigas).
- `README.md` — este texto.

## Atualização

Ao abrir, a janela de verificação lê o manifesto no GitHub, compara com a versão local
e só libera o botão **Entrar** quando a consulta dá certo e o app está atualizado. Se
houver versão mais nova, ela baixa o exe, valida PE + SHA-256, aplica (renomeia o exe
em uso para .old, copia o novo e reabre com `--wait-pid`) — o painel só abre depois disso. Sem acesso ao GitHub ou
com manifesto inválido, o botão **Entrar** fica bloqueado e a janela pede para falar
pelo Discord (**teteuzao_**) ou GitHub (**github.com/teteuzao**).

Depois de entrar, o app recheca o manifesto a cada 10 minutos. O binário é nativo
(C++ Win32, ffmpeg/x264 estáticos embutidos), sem packer nem ofuscador.

## Contador de uso

Silencioso e anônimo: sem e-mail, sem IP salvo, sem arquivos, sem conteúdo. O app gera
um id aleatório (`dev-` + 32 hex) e envia um ping ao abrir e no máximo 1 por hora para
o Worker de telemetria (o mesmo esquema do Fantom SkinsVRChat PC), com a versão do app,
a arquitetura (`PC x64`/`PC x86`) e o nome/release do Windows. O painel de leitura é
local (`tools\painel-uso`, fora deste repositório): cards de ativos (5 min / 1h / 24h /
7 dias / 30 dias) e lista por PC. Sem conexão com o Worker, cai no contador diário
anônimo (abacus, um hit por PC por dia).

## Criador

- **Teteuzao**
- Discord: **teteuzao_**
- GitHub: **github.com/teteuzao**
