# YT Salvar

App Android (Kotlin + Jetpack Compose) para baixar **só o áudio (MP3)** ou **vídeo + áudio (MP4)** de links do YouTube, salvando numa pasta própria.

## Como usar

1. Instale o **Android Studio** e abra a pasta `YTSalvar` (File > Open).
2. Aguarde o *Gradle Sync* terminar (ele baixa as dependências; precisa de internet).
3. Conecte o celular com a depuração USB ligada e clique em **Run**, ou gere o APK em *Build > Build APK(s)*.
4. No YouTube, toque em **Compartilhar > YT Salvar**. O link chega preenchido; escolha áudio ou vídeo (e a qualidade) e toque em **Baixar**.

Também dá para abrir o app, tocar em **Colar** e baixar.

## Onde os arquivos ficam

- Áudio: `Música/YTSalvar`
- Vídeo: `Filmes/YTSalvar`

Aparecem no gerenciador de arquivos e nos apps de música e galeria. Não precisa de permissão de armazenamento (usa MediaStore, Android 10+).

## Como funciona

| Arquivo | Função |
|---|---|
| `MainActivity.kt` | Tela, recebe o link do menu Compartilhar, lista de downloads com progresso e cancelamento |
| `DownloadWorker.kt` | Roda o yt-dlp em segundo plano (WorkManager + notificação), com progresso e cancelamento |
| `Storage.kt` | Copia o arquivo final para a pasta própria via MediaStore |
| `Engine.kt` | Inicializa o yt-dlp/FFmpeg e atualiza o yt-dlp |

- **MP3**: o yt-dlp baixa o melhor áudio e o FFmpeg converte para MP3.
- **MP4**: o yt-dlp baixa vídeo e áudio separados (preferindo H.264 + AAC) e o FFmpeg junta tudo num MP4. A qualidade escolhida é o teto (se o vídeo não tiver 1080p, vem a melhor abaixo disso).

## "Rodar por cima de outros apps"

Nesta versão isso é feito pelo menu **Compartilhar**, que é a forma mais estável: você está no app do YouTube, compartilha o vídeo, e o YT Salvar abre já com o link. Um botão flutuante (permissão `SYSTEM_ALERT_WINDOW`) pode ser adicionado depois, mas depende de o usuário copiar o link antes.

## Se algo der errado

- **Erro ao extrair / vídeo não baixa**: o YouTube muda com frequência. Toque em **Atualizar yt-dlp** no app. Se não resolver, suba a versão `ytdl` em `app/build.gradle.kts` (veja a última em https://github.com/yausername/youtubedl-android).
- **Primeiro download demora**: na primeira abertura o app extrai os binários do yt-dlp e do FFmpeg.
- **Erro de compilação ao sincronizar**: este código foi escrito sem poder compilar no ambiente onde foi gerado. Assinaturas da biblioteca yt-dlp (por exemplo `execute` e `UpdateChannel`) podem variar um pouco entre versões; o Android Studio vai apontar a linha exata.
- **APK grande (~100 MB)**: normal, o yt-dlp e o FFmpeg vão dentro do app. Só as ABIs `arm64-v8a` e `armeabi-v7a` estão incluídas.

## Aviso

Baixar vídeos do YouTube viola os Termos de Serviço da plataforma, e o Google remove esse tipo de app da Play Store. Use este projeto só para uso pessoal (instalando o APK direto) e para conteúdo que você tem direito de baixar: vídeos seus, Creative Commons ou domínio público.
