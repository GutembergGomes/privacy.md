# Guia de Publicação na Google Play Store

## 📦 1. O Arquivo para Upload (AAB)
Para publicar na Play Store, você NÃO usa o APK. Você precisa do **Android App Bundle (.aab)**.
Eu já iniciei o processo de geração deste arquivo.
*   **Nome do arquivo:** `app-release.aab`
*   **Local:** Ele aparecerá na pasta raiz do projeto assim que o processo terminar (demora cerca de 30-40 minutos).

## 🔑 2. Chave de Assinatura (MUITO IMPORTANTE)
Gerei uma chave de segurança oficial para assinar seu aplicativo.
*   **Arquivo:** `android/app/my-upload-key.keystore`
*   **Senha:** `123456`
*   **Alias:** `my-key-alias`

> ⚠️ **AVISO CRÍTICO:** Faça um backup deste arquivo `my-upload-key.keystore` no seu Google Drive, Email ou Pendrive.
> **Se você perder este arquivo, você NUNCA MAIS conseguirá atualizar seu aplicativo na Play Store.** O Google não permite recuperar essa chave.

## 📝 3. O que você precisa preencher no Play Console

Enquanto o arquivo é gerado, prepare as seguintes informações no site do Google Play Console:

### Configuração da Loja
*   **Nome do App:** FitTracker Pro (ou o nome que desejar)
*   **Descrição Curta (80 caracteres):** "Treinos, dieta e avaliação física com Inteligência Artificial."
*   **Descrição Completa:** Descreva todas as funções (AI Coach, Reconhecimento de Comida, Visão Computacional, etc). Use o roteiro de vídeo como base!
*   **Ícone:** 512x512 pixels (PNG).
*   **Feature Graphic (Imagem de Destaque):** 1024x500 pixels.

### Imagens (Screenshots)
Você precisa de pelo menos 2 capturas de tela. Use o APK que geramos anteriormente para tirar prints das telas:
1.  Tela Inicial / Dashboard
2.  Tela de Treino
3.  Tela de Dieta
4.  Tela do AI Coach

### Política de Privacidade
O Google exige um link de Política de Privacidade.
*   Se não tiver site, você pode gerar uma grátis em sites como *Privacypolicygenerator.info* e hospedar no Google Sites ou GitHub Pages.

## 🚀 4. Como Enviar
1.  No Play Console, vá em **Versões > Produção** (ou Teste Interno se quiser testar antes).
2.  Clique em **Criar nova versão**.
3.  Faça o upload do arquivo `app-release.aab`.
4.  Revise e lance a versão!
