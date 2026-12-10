# PDV Pro — aplicativo Android do PDV

O PDV Pro é o PDV atual do Bruno (https://brendoteco.github.io/13IMPRIMIR2/)
rodando como aplicativo Android. Ele abre o PDV ao vivo dentro do aplicativo,
então tudo que muda no PDV (cardápio, preços, taxas) aparece no aplicativo
sem precisar atualizar nada — basta publicar no GitHub como sempre.

- Pacote: `com.brendoteco.pdvpro`
- Versão: 1.0 (versionCode 1)
- Android mínimo: 8.0 (API 26) · Alvo: Android 16 (API 36)

## O que o aplicativo faz

- Abre o PDV em tela cheia, com ícone na tela inicial.
- JavaScript e armazenamento local ativados (o PDV precisa dos dois).
- Links de WhatsApp (`wa.me`) abrem no WhatsApp, fora do aplicativo.
- Botão de voltar do celular volta no histórico do PDV.
- Importação de arquivo/backup funciona (abre o seletor de arquivos).
- Downloads comuns vão para a pasta Downloads.
- Sem internet, mostra uma tela de erro com botão "Tentar novamente".

## Instalar o APK de teste no celular

1. Copie `out/app-debug.apk` para o celular (WhatsApp, Drive, cabo USB...).
2. No celular, toque no arquivo para instalar. Se pedir, permita
   "Instalar de fontes desconhecidas" para o aplicativo usado (arquivos,
   navegador etc.).
3. Abra o "PDV Pro" e use normalmente, com internet ligada.

## Gerar o aplicativo de novo

### Em uma máquina normal (recomendado)

```bash
./gradlew assembleDebug bundleRelease
```

- APK de teste: `app/build/outputs/apk/debug/app-debug.apk`
- AAB para a Play Store: `app/build/outputs/bundle/release/app-release.aab`
  (assinado com o keystore de release)

### Nesta VM (build manual, sem Gradle)

O Gradle não funciona nesta VM porque as conexões TCP do Java são
interceptadas pelo sandbox e o protocolo cliente-daemon do Gradle falha.
Por isso o projeto também tem `build-manual.sh`, que usa só ferramentas
locais (`javac`, `d8`, `aapt2`, `zipalign`, `apksigner`, `bundletool`):

```bash
./build-manual.sh
```

- APK de teste: `out/app-debug.apk`
- AAB assinado: `out/app-release-signed.aab`

Pré-requisitos do build manual: JDK 17 e o Android SDK com
`platforms;android-36` e `build-tools;36.0.0` (ver `local.properties`).
O `bundletool.jar` usado está em `/tmp/bundletool.jar` (versão 1.18.1).

> Desvio do plano original: o projeto foi convertido de Kotlin para Java
> puro (sem AndroidX), porque o compilador Kotlin também usa um daemon
> por TCP. O comportamento do aplicativo é idêntico.

## Publicar na Play Store

1. **Conta de desenvolvedor do Google:** criar em
   https://play.google.com/console — custa US$ 25, uma vez só.
   A conta nova **pessoal** precisa passar por um **teste fechado de
   14 dias com pelo menos 12 testadores** antes de poder publicar para
   todo mundo. (Conta de organização não tem essa exigência.)
2. **Enviar o AAB:** na Play Console, crie o aplicativo "PDV Pro" e
   envie `out/app-release-signed.aab` (já assinado com o keystore de
   release deste projeto).
3. **Ficha da loja:** ícone 512×512, imagem de destaque, capturas de
   tela do celular, descrição e categoria.
4. **Política de privacidade:** a Play Store exige um link de política
   de privacidade (pode ser uma página simples no GitHub Pages).
   O aplicativo só acessa a internet para carregar o PDV; não coleta
   dados por conta própria.
5. **Classificação de conteúdo:** responder o questionário da Play
   Console (o PDV não tem conteúdo sensível).
6. Depois da aprovação, o aplicativo aparece na Play Store e as
   atualizações são novos AABs com `versionCode` maior,
   **sempre assinados com o mesmo keystore**.

## Keystore de release — guardar com cuidado

- Arquivo: `pdvpro-release.keystore` (neste diretório, fora do Git)
- Senhas: só no arquivo `KEYSTORE_CREDENTIALS.txt` (também fora do Git)
- Sem o keystore e as senhas, **não dá para atualizar o aplicativo na
  Play Store depois** — o Google exige a mesma assinatura para sempre.
  Faça backup dos dois arquivos num lugar seguro.

## Limitações honestas da versão 1.0

1. **A impressão Bluetooth da MPT-II NÃO funciona dentro do
   aplicativo.** O WebView do Android não tem Web Bluetooth. Para
   imprimir dentro do aplicativo seria preciso uma ponte nativa
   (código Android conversando com a impressora via Bluetooth e
   expondo isso para a página). Isso fica para uma versão futura.
2. **O aplicativo abre o PDV DO BRUNO** (cardápio, pedidos e Firebase
   dele). Para vender para outras pizzarias, cada cliente vai precisar
   dos próprios dados isolados — o mesmo modelo do CAMISA11-MÁRIO.
3. **Precisa de internet para abrir.** O aplicativo carrega o PDV ao
   vivo; sem internet, mostra a tela de erro.
4. A exportação de backup do PDV usa download de arquivo gerado na
   página (blob), que o WebView não repassa ao gerenciador de
   downloads. Para exportar o backup, use o PDV no navegador.
