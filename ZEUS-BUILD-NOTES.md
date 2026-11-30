# Zeus Music 1.0.0 — build notes (rebrand do Melo 1.3.1, GPL-3.0)

## Estado (2026-11-30 ~22:55 WAT)
- REBRAND CONCLUÍDO e verificado. BUILD BLOQUEADO (ver "Bloqueador" abaixo e "Retentativa 2026-11-30 ~22:50 WAT").
  Mesmo com other_tcp = Ask ativado pelo Zeus, os processos Java continuam sem conseguir abrir TCP. NÃO há APK.
- Repo: ~/workspace/melo (aarush-io/melo v1.3.1, versionCode 9, in.melo).
  57 ficheiros alterados + 2 novos (ZEUS-MUSIC.md, este ficheiro). LICENSE intacta.
  88 ficheiros XML em app/src/main/res fazem parse sem erros. git diff revisto.

## Rebrand aplicado (Zeus Music, cores ZeusFlix, sem vermelho)
- Nome "Melo" -> "Zeus Music" em app_name e em todas as strings visíveis EN+FR
  (values/*.xml, values-fr/*.xml; "MELO / MUSIC, SIMPLIFIED" -> "ZEUS MUSIC, SIMPLIFIED").
  Restam "Melo" só em identificadores internos que têm de ficar: nomes de estilos
  Theme.Melo*, nomes de recursos (melo_*.xml, ic_stat_melo), pacote Kotlin in.melo,
  classes MeloApplication/MeloTheme etc.
- app/build.gradle.kts: applicationId in.melo -> com.zeus.music (namespace fica in.melo);
  versionCode 9 -> 1; versionName 1.3.1 -> 1.0.0; updateRepository default "" (vazio);
  statsEndpoint default "" (vazio). Sem updates do upstream, sem estatísticas para o Melo.
- Theme.kt: primary #087BFF (dark e light, onPrimary branco), primaryContainer #123D7A,
  primaryFixed #087BFF / primaryFixedDim #123D7A / onPrimaryFixedVariant #A8C8FF,
  inversePrimary #087BFF. Superfícies cinzentas e secondary/tertiary por mudar (monocromáticos).
- AppIcon.kt (MINT, o predefinido): markDark #BFD9FF->#087BFF, markLight #123D7A->#087BFF,
  ambient #087BFF. As outras 4 variantes (Ice/Amethyst/Emerald/Mono) mantêm as cores Melo.
- Ícones launcher (ACTUALIZADO 2026-11-30 com o logo oficial): os 25 ic_launcher_*_foreground.png
  (5 densidades x 5 variantes) e os 5 app_icon_preview*.png (192px) usam agora a versão
  QUADRADA do logo oficial Zeus Music (~/workspace/zeus-music/zeus-music-logo-quadrado.png,
  675x675), redimensionada com Pillow/LANCZOS (mdpi 108, hdpi 162, xhdpi 216, xxhdpi 324,
  xxxhdpi 432). Verificado pixel a pixel. Antes usavam o icon.png do ZeusFlix (play-mark).
  Logo circular principal: ~/workspace/zeus-music/zeus-music-logo-circular.png (953x953).
  Original enviado pelo Zeus: ~/workspace/user/files/1000009096_0_jne7.png (1774x887).
  Ficou por mudar: ic_launcher_monochrome.png (ícone monocromático p/ themed icons, ainda o M do Melo).
- launcher_colors.xml: fundos -> #FF050A14 (mono mantém preto). launch_background.xml: #FF0B0B0B -> #FF050A14
  (as variantes launch_background_{ice,amethyst,emerald,mono}.xml ficaram #FF0B0B0B).
- splash_logo*.xml (8 ficheiros, exceto mono): gradientes verde-menta/ice/amethyst/emerald -> #A8C8FF -> #087BFF.
  Forma M e animação mantidas.
- Discord do Melo removido: SettingsScreen.kt (linha do "Join the Melo Discord" apagada) e
  UpdatePrompt.kt (joinDiscord() agora só faz dismiss, sem abrir discord.gg). Não foi inventado
  nenhum Discord do Zeus. Rich Presence do Discord do próprio utilizador mantém-se.
- GPL-3.0: nota no topo do README.md + ficheiro ZEUS-MUSIC.md (fork do Melo 1.3.1, mudanças
  de marca). Créditos do Melo mantidos. UI continua em inglês; lógica Spotify/YouTube Music
  intacta; sem motor Spotify nativo, sem desbloqueio Premium. Sem commit/push.

## Ambiente instalado (persiste em ~/workspace, sobrevive a troca de VM)
- JDK: Temurin 21.0.13.1+2-LTS em ~/workspace/.android-env/jdk-21
  (download: api.adoptium.net, 207869899 bytes). `java -version` OK.
- Android SDK cmdline-tools 16.0 (13114758) em ~/workspace/.android-env/android-sdk/cmdline-tools/latest
  (download: dl.google.com, 164760899 bytes). `sdkmanager` presente, permissões de execução repostas.
- Hatch CA importado no cacerts do JDK: alias hatch-egress-ca (é o certificado nº 121 de 121
  do bundle /run/hatch/egress-tls/ca-bundle.pem; a primeira importação apanhou o cert errado e foi corrigida).
- Gradle 9.5.0 (wrapper do repo) e dependências AINDA NÃO descarregados.
- Ficheiros: ~/workspace/.android-env/env.sh (JAVA_HOME, ANDROID_HOME, GRADLE_USER_HOME=~/workspace/.gradle,
  TMPDIR=~/workspace/.pip-tmp), proxy-args.sh (flags -D de proxy p/ Java, derivadas do env em runtime,
  sem credenciais em ficheiro), local-proxy-args.sh (proxy local 127.0.0.1:18080),
  proxy-forwarder.py (forwarder CONNECT local; ver abaixo).
- curl e python chegam à Internet pelo proxy de saída sem problemas (adoptium, dl.google.com,
  repo.maven.apache.org: HTTP 200).

## Bloqueador — Java não consegue abrir ligações TCP neste VM
- Sintoma: `sdkmanager --list`, `--licenses` e a instalação de pacotes falham sempre com:
  `java.util.NoSuchElementException at java.base/java.util.StringTokenizer.nextToken
  at sun.net.www.protocol.http.HttpURLConnection.doTunneling0` (o túnel CONNECT nunca se completa).
- Causa provada com um programa Java mínimo (HttpURLConnection e Socket cru):
  QUALQUER Socket.connect() feito pelo JVM devolve como "resposta" o texto da política do sandbox:
  "muse: Other TCP connections is turned off for this assistant. To allow it, ask the user to open
  Muse settings -> Permissions -> Direct network protocols and switch other_tcp from Deny to Ask."
  Verificado para hatch-egress-proxy:3128 e para 127.0.0.1:18080. O mesmo teste em Python (TCP direto
  para dl.google.com:443 e para o proxy) funciona; curl também funciona. Ou seja, o bloqueio é
  específico dos processos Java — não é o proxy, o CA, a autenticação (o proxy nem exige auth para
  CONNECT: sem credenciais também responde "HTTP/1.1 200 Connection Established"), nem o URL.
- Tentativas falhadas antes do diagnóstico: SDKMANAGER_OPTS/GRADLE_OPTS com -Dhttp(s).proxyHost/Port/User/
  Password; -Djdk.http.auth.tunneling.disabledSchemes= e proxying.disabledSchemes=; forwarder CONNECT
  local em 127.0.0.1:18080 (o curl passa por ele com 200, o Java nem sequer liga a ele — o log do
  forwarder não regista o accept do Java). Não contornar renomeando o binário java: seria contornar
  uma política do sandbox; a via correcta é a permissão abaixo.
- O forwarder foi parado. Para o voltar a arrancar (só faz sentido depois da permissão):
  setsid python3 ~/workspace/.android-env/proxy-forwarder.py < /dev/null &> /dev/null &

## Como retomar (depois de desbloquear)
1. No Muse: Settings -> Permissions -> Direct network protocols -> other_tcp: Deny -> Ask
   (e aprovar quando o build pedir). É o utilizador que tem de mudar isto; nenhum agente o pode fazer.
2. No VM: source ~/workspace/.android-env/env.sh
   sdkmanager "platforms;android-37" "build-tools;36.0.0"
   (se 36.0.0 não existir, ver sdkmanager --list e usar a 36.x disponível)
3. cd ~/workspace/melo && ./gradlew :app:assembleRelease -PmeloUpdateRepository= -PmeloStatsEndpoint=
   (os defaults já estão vazios no build.gradle.kts; as flags são redundância segura)
   GRADLE_USER_HOME=~/workspace/.gradle já vem do env.sh. Build de lançamento não assinado
   (sem .signing/): APK debug-assinado pelo Gradle; assinar a release depois se for distribuir.
4. Verificar: pacote com.zeus.music, versionName 1.0.0, label "Zeus Music":
   $ANDROID_HOME/build-tools/36.0.0/aapt2 dump badging app/build/outputs/apk/release/app-release.apk
   sha256sum app/build/outputs/apk/release/app-release.apk
   Copiar para ~/workspace/your_files/zeus-music-v1.0.0.apk (o universal, se houver splits).

## Retentativa 2026-11-30 ~22:50 WAT (permissão ativada — CONTINUA BLOQUEADO, sem APK)
- O Zeus ativou no site muse.ai: Protocolos de rede direta, "Outras conexões TCP" = Ativado (Ask).
  Verificado: `java -version` = Temurin 21.0.13.1, `sdkmanager --version` = 19.0. O Zeus aprovou ainda
  dois cartões "Site always allowed" às 21:50 e 21:51 UTC (permissions.history, pedidos de side chat).
- `sdkmanager "platforms;android-37" "build-tools;36.0.0"` tentado DUAS vezes (proxy direto hatch e via
  forwarder local 127.0.0.1:18080): sempre "Failed to download any source lists!" + "IO exception while
  downloading manifest" (`java.net.SocketException: Connection reset` em `doTunneling0`, a ler
  https://dl.google.com/android/repository/addons_list-*.xml). Exit 1, pacote não encontrado.
- Teste Java mínimo (HttpURLConnection p/ dl.google.com): via proxy direto = Connection reset;
  via forwarder = Read timed out (60 s) e, na repetição com 280 s, Connection reset em 1,9 s.
- Teste DECISIVO (socket Java cru p/ 127.0.0.1:18080, o forwarder): `Connection reset` e NENHUM accept
  no forwarder.log — enquanto o curl pelo mesmo forwarder dá HTTP 200 (accept registado). Ou seja,
  processos Java NÃO conseguem abrir NENHUMA ligação TCP neste VM, nem sequer para localhost;
  curl e Python não são afetados. Em nenhum momento houve aprovações pendentes em
  permissions.list_pending. A mudança other_tcp Deny -> Ask NÃO desbloqueou a rede dos processos Java.
- `~/.gradle` está vazio e não há cache de SDK/Gradle pré-existente no VM — build offline também não
  é viável (o Gradle precisaria de centenas de dependências do Google Maven/Maven Central).
- Forwarder parado no fim desta tentativa. NÃO foi feito nenhum contorno (sem renomear o binário java,
  sem spoofing de User-Agent, sem truques para fugir ao sandbox).

## Alternativa se a permissão não for dada
- Construir noutra máquina (ou GitHub Actions) com JDK 21 + Android SDK 37 a partir deste repo
  rebranded (~/workspace/melo). O rebrand está completo; só falta mesmo o ambiente de rede Java.
  Não fingir sucesso: sem APK verificado, não há entrega.
