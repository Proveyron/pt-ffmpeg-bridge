# ponte pt-ffmpeg

Um substituto de código aberto apoiado por FFmpeg para o auxiliar QuickTime que o Pro Tools usa para importar áudio que não pode ser lido nativamente. Ele remove a dependência do QuickTime 7 para Windows (abandonado em 2016, com vulnerabilidades não corrigidas) e permite que a caixa de diálogo Importar áudio aceite qualquer coisa que o FFmpeg decodifica: FLAC, OGG Vorbis, Opus, WavPack, WMA, AC-3/E-AC-3, DTS, TTA, Matroska/WebM, ALAC, AAC/M4A, áudio MP4/MOV, multicanal, Taxa de amostragem de 24 bits/alta,… (consulte [Formats](#formats) ).

Testado ao vivo com Pro Tools 12.5 no Windows 10: FLAC, ALAC, AAC/M4A, áudio MP4/MOV, OGG, Opus, WavPack e importação de MP3 através da caixa de diálogo normal Importar áudio. Um FLAC de 24 bits de 31 minutos importa bits exatos em sua duração exata e os arquivos 5.1 chegam aos canais certos.

## Formatos

### Recentemente suportado: o Pro Tools não pôde importá-los através do QuickTime

| Formatar | Arquivos | Com QuickTime 7 | Com ponte pt-ffmpeg |
|---|---|---|---|
| **FLAC** (16/24 bits, até 96 kHz, 5.1) | `.flac` | ❌ "ilegível pelo Pro Tools" | ✅ importado, bit exato |
| **Ogg Vorbis** | `.ogg` | ❌ ilegível | ✅ importado |
| **Opus** | `.opus` | ❌ ilegível | ✅ importado |
| **FLAC em MP4** | `.mp4`, `.m4a` | ❌ ilegível | ✅ importado, bit exato |
| **Opus em MP4** | `.mp4` | ❌ ilegível | ✅ importado |
| **WavPack** | `.wv` | ❌ sem decodificador | ✅ importado |
| **WMA** | `.wma` | ❌ sem decodificador | 🧪 decodificado |
| **AC-3/E-AC-3** (Dolby Digital/Plus) | `.ac3`, `.eac3` | ❌ sem decodificador | 🧪 decodificado |
| **DTS** | `.dts` | ❌ sem decodificador | 🧪 decodificado |
| **TTA** (Áudio Verdadeiro) | `.tta` | ❌ sem decodificador | 🧪 decodificado, bit exato |
| **Áudio Matroska/WebM** (Vorbis, Opus, FLAC…) | `.mka`, `.mkv`, `.webm` | ❌ sem decodificador | 🧪 decodificado |
| **Onda64** | `.w64` | ❌ sem decodificador | 🧪 decodificado |
| **CAF**(formato de áudio principal),**MPEG-1 Layer II** | `.caf`, `.mp2` | não testado | 🧪 decodificado |

### Suportado antes, agora melhor

| Formatar | Com QuickTime 7 | Com ponte pt-ffmpeg |
|---|---|---|
| **AAC**( `.m4a `, `.mp4 `, `.aac ` ),**áudio de `.mov`** | Somente 16 bits; as primeiras 2.112 amostras descartadas; +0,4% de cauda silenciosa | ✅ 24 bits; atraso do codificador tratado na lista de edição; comprimento exato |
| **ALAC** ( `.m4a` ) | +0,4% de cauda silenciosa (7,5 s em 31 min) | ✅ bit exato no comprimento exato |
| **Multicanal** (5.1) | n/a para os formatos acima | ✅ ordem correta dos canais do Pro Tools (L C R Ls Rs LFE) |

✅ = importado no Pro Tools 12.5 e verificado na fonte. 🧪 = decodificado pela ponte no teste automatizado ponta a ponta ( `tools/verify_server.py`: mesmas chamadas feitas pelo Pro Tools, saída comparada com uma decodificação direta do FFmpeg); O Pro Tools roteia essas extensões para a ponte da mesma maneira, mas elas ainda não foram importadas ao vivo. “Ilegível” foi o que o QuickTime respondeu em uma sessão capturada do Pro Tools. Qualquer outra coisa que o FFmpeg decodifica (APE, AMR, DSD,…) também deve funcionar. WAV, AIFF e MP3 ainda são lidos pelo próprio Pro Tools.

## Como funciona

O Pro Tools nunca chama o QuickTime diretamente. Ele inicia `QuickTimeServer\ProToolsQuickTimeServer.exe ` e se comunica com ele por meio de pipes nomeados usando um protocolo protobuf; PCM decodificado volta através da memória compartilhada. Qualquer arquivo que os leitores do Pro Tools não reconheçam é enviado para esse auxiliar. Este projeto reimplementa o lado de áudio do auxiliar com ` ffprobe ` / ` ffmpeg`, portanto, nenhum código QuickTime é executado. O protocolo está documentado em [docs/PROTOCOL.md](docs/PROTOCOL.md).

Detalhes de decodificação:

- Amostra precisa: o fluxo solicitado é decodificado uma vez em um cache PCM temporário e servido por
intervalo de amostra. O atraso do codificador é tratado pelo FFmpeg na lista de edição do arquivo (o QuickTime eliminou cegamente 2.112 amostras do AAC).
- A saída é exatamente o que o Pro Tools pede (profundidade de bits, endianness, taxa de amostragem). Usos de reamostragem
SoX ( `soxr`, precisão 28); reduzir para 16 bits aplica pontilhamento TPDF; sem perdas → profundidade de bits igual ou superior é exata em termos de bits.
- O Pro Tools solicita qualquer tamanho de amostra que o servidor reporte, portanto, tudo, exceto 16 bits sem perdas
as fontes são relatadas como 24 bits (o QuickTime relatou AAC como 16 bits, limitando as importações com perdas a 16 bits).
- Os arquivos cujo contêiner indica um comprimento exato são importados exatamente nesse comprimento. QuickTime
chamou todas as faixas de VBR, e o Pro Tools preenche as importações de VBR em 0,4% (7,5 s de silêncio em um arquivo de 31 minutos).
- O áudio multicanal é reordenado para a ordem dos filmes do Pro Tools (L C R Ls Rs LFE).

## Instalar

1. Saia do Pro Tools.
2. Baixe `pt-ffmpeg-bridge-setup-<version>.exe` de
[Releases](https://github.com/Proveyron/pt-ffmpeg-bridge/releases) e execute-o (pede direitos de administrador). O instalador não é assinado por código, portanto o SmartScreen pode avisar: escolha *Mais informações → Executar mesmo assim*.
3. Inicie o Pro Tools e importe normalmente (**Arquivo → Importar → Áudio**). FLAC, OGG, Opus,… agora converta.

A instalação instala a ponte e um FFmpeg empacotado (compilação LGPL não modificada de [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) ) em `C:\Program Files\pt-ffmpeg-bridge `, faz backup do auxiliar do Avid como ` QuickTimeServer\ProToolsQuickTimeServer.orig.exe` e coloca a ponte em seu lugar. A desinstalação de **Apps e recursos** restaura o original do Avid. O QuickTime 7 não é mais necessário e pode ser desinstalado.

Instalação silenciosa: `pt-ffmpeg-bridge-setup-<version>.exe /VERYSILENT `, mais `/PTDIR="D:\Avid\Pro Tools"` para uma pasta Pro Tools não padrão.

Requisitos: Windows 10/11 x64 e uma versão Pro Tools fornecida `QuickTimeServer\ProToolsQuickTimeServer.exe` (Pro Tools 12.x para Windows).

### Configuração

O instalador escreve `QuickTimeServer\bridge.json`:

```json
{ "ffmpegPath": "C:\\...\\ffmpeg.exe", "ffprobePath": "C:\\...\\ffprobe.exe", "exactLengths": true, "debugLog": false }
```

- `exactLengths: false` relata todas as faixas como VBR, como o QuickTime fez (as importações recebem uma cauda silenciosa de 0,4%).
- `debugLog: true` registra todas as solicitações e respostas.

Registros: `%LOCALAPPDATA%\pt-ffmpeg-bridge\logs`.

## Construir

Precisa do Pro Tools instalado (o esquema do protocolo é lido em seu auxiliar),.NET 8 SDK, Python 3 com `protobuf ` e Inno Setup 6 ( ` winget install JRSoftware.InnoSetup` ).

```powershell
.\build-installer.ps1 -Version 0.1.0 # tests, publish, fetch pinned FFmpeg (SHA-256 checked), build build\out\*-setup-*.exe
```

O esquema extraído para `proto/QuickTimeWrapper.proto` vem do binário do Avid, portanto é gerado na máquina de construção e nunca confirmado. Loop de desenvolvimento sem o instalador:

```powershell
python tools\extract_proto.py
dotnet test
dotnet publish src\Bridge.Server -c Release -o dist
.\install.ps1 # installs dist\ using FFmpeg from PATH; .\uninstall.ps1 restores Avid's helper
```

As ferramentas de teste precisam de `pip install protobuf pywin32 numpy ` (e ` frida ` para ` trace_server.py` ).

## Verifique sem Pro Tools

`tools/dipc_client.py ` desempenha o papel do Pro Tools (mesmo handshake e sequência de chamadas) contra qualquer exe de servidor; ` tools/verify_server.py` executa-o em um conjunto de arquivos e compara o PCM com uma decodificação direta do FFmpeg:

```powershell
python tools\verify_server.py dist\ProToolsQuickTimeServer.exe testmedia\*
```

## Limitações

- Apenas áudio. As chamadas de decodificação de vídeo (usadas pelo Video Engine para filmes QuickTime) são atendidas com
erros, portanto, a importação de *vídeo * de arquivos.mov precisa de outro caminho depois que o QuickTime for removido. Importar o *áudio* de um arquivo de vídeo funciona.
- A exportação do QuickTime (Bounce to QuickTime) não está implementada.
- Arquivos sem comprimento declarado (ADTS bruto `.aac`, MP3 sem cabeçalho Xing/LAME) mantêm um breve silêncio
cauda, porque sua duração é apenas uma estimativa. O Pro Tools lê WAV, AIFF e MP3 nativamente de qualquer maneira.

## Layout do projeto

```
src/Bridge.Protocol DIPC framing, named pipes, shared memory, protobuf messages (generated)
src/Bridge.Decode ffprobe probing, ffmpeg PCM cache, channel selection
src/Bridge.Server ProToolsQuickTimeServer.exe: method handlers
installer/ Inno Setup script (build-installer.ps1 builds the single setup exe)
tests/Bridge.Tests unit tests (framing checked against captured Pro Tools traffic)
tools/ schema extractor, DIPC test client, end-to-end verifier, Frida traffic tracer
```

Não afiliado ou endossado pela Avid Technology ou Apple. "Pro Tools" e "QuickTime" são marcas registradas de seus respectivos proprietários; este projeto existe para interoperabilidade.
