# Empacotar o OS Fácil como App Android

O **OS Fácil** já é um PWA completo (`manifest.json`, `sw.js`, `icon-192.png` e `icon-512.png`). Você pode transformá-lo em um app Android instalável (.APK / .AAB) usando **Trusted Web Activity (TWA)** com o **Bubblewrap** e a **Android CLI**.

## Pré-requisitos
- App publicado em HTTPS (ex.: **GitHub Pages** em `https://wallace79.github.io/os-facil/`).
- Node.js 18+ e JDK 17+.
- Android SDK (pode ser gerenciado pelo `android` CLI).

## Passo 1 — Publicar o PWA via GitHub Pages
1. No repositório `wallace79/os-facil`, acesse **Settings → Pages**.
2. Em **Source**, selecione `Deploy from a branch`.
3. Escolha a branch `main` e a pasta `/ (root)` e clique em **Save**.
4. Aguarde a URL pública ficar ativa (ex.: `https://wallace79.github.io/os-facil/`).

## Passo 2 — Gerar o projeto Android (TWA) com Bubblewrap
```bash
npm install -g @bubblewrap/cli
mkdir os-facil-android && cd os-facil-android
bubblewrap init --manifest https://wallace79.github.io/os-facil/manifest.json
```

Durante o `init`, confirme:
- **Package ID**: `br.com.osfacil.app`
- **App name**: `OS Fácil`
- **Theme color**: `#0f5132`

## Passo 3 — Compilar APK de teste e AAB para Play Store
```bash
bubblewrap build
```
Isso gera:
- `app-release-signed.apk` (para instalar e testar direto no celular)
- `app-release-bundle.aab` (para enviar à **Google Play Console**)

## Passo 4 — Testar no celular ou emulador
```bash
adb install app-release-signed.apk
```

## Passo 5 — Remover a barra do navegador (Digital Asset Links)
Após criar a keystore de assinatura, gere o `assetlinks.json` e publique em:
`/.well-known/assetlinks.json` no mesmo domínio do app para que o Android abra o OS Fácil em tela cheia nativa.
