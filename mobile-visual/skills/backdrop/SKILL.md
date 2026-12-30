---
name: backdrop
description: Aplica uma imagem de fundo de ponta a ponta (edge-to-edge, full-bleed) relacionada ao tema do app em telas SwiftUI, Jetpack Compose e Compose Multiplatform, com tratamento de legibilidade, insets e recorte para smartphone e tablet. Use quando pedirem imagem de fundo, hero image, tela imersiva, fundo temático, wallpaper do app, ou "edge to edge".
---

# Imagem de ponta a ponta

Leia `../../references/stacks.md` e `../../references/adaptive.md` se ainda não leu nesta sessão.

## 1. Descobrir o tema do app

Deduza do código antes de perguntar: nome do app, README, textos das telas, ícone, paleta. Resuma em uma linha o tema e o clima (ex.: "app de trilhas — natureza, amanhecer, tons verdes e âmbar"). Isso guia a escolha da imagem.

## 2. Obter a imagem — nesta ordem de prioridade

1. **Imagem fornecida pelo usuário.** Procure no projeto (asset catalogs, `res/drawable*`, `composeResources/drawable`, pastas `assets/`, `design/`) e na conversa. Se houver candidata plausível, use-a.
2. **Banco gratuito.** Se não houver, busque uma foto ligada ao tema em banco de licença livre (Unsplash, Pexels, Pixabay). Antes de baixar, mostre ao usuário 2–3 candidatas (link + por que combina) e confirme a escolha. Confira a licença na página da própria imagem, baixe em resolução adequada e registre origem, autor e licença em `ATTRIBUTION.md` (ou `CREDITS.md`) do projeto. Não use imagens com pessoas identificáveis, marcas ou logotipos.
3. **Fundo temático gerado em código.** Se não houver rede, nada adequado, ou o usuário preferir: crie um fundo derivado da paleta — gradiente mesh (`MeshGradient`, iOS 18+), gradientes lineares/radiais sobrepostos, formas vetoriais desfocadas ou shader. Sem dependência nem licença.

Critérios de escolha, em qualquer fonte: área calma onde o conteúdo vai ficar (pouco detalhe atrás do texto), ponto focal que sobreviva a recorte retrato **e** paisagem, cores coerentes com a paleta do app.

## 3. Preparar o asset

- Resolução: lado maior ~2400–3000 px cobre tablets; não embarque originais de 20 MB. Alvo: < ~500 KB (WebP no Android, HEIC/JPEG no iOS).
- iOS: asset catalog (`Assets.xcassets`). Android: `res/drawable-nodpi/` (foto não deve ser redimensionada por densidade). CMP: `composeResources/drawable/`.
- Se o clima mudar muito entre claro e escuro, tenha variante escura (ou escureça por scrim, ver abaixo).

## 4. Aplicar de ponta a ponta

A imagem ocupa a tela inteira, por trás das barras do sistema. **Só o fundo ignora a safe area; o conteúdo continua respeitando os insets.**

```swift
// SwiftUI
ZStack {
    Image("backdrop")
        .resizable()
        .scaledToFill()
        .ignoresSafeArea()
        .accessibilityHidden(true)
    conteudo            // respeita a safe area
}
// ou: conteudo.background { Image("backdrop").resizable().scaledToFill().ignoresSafeArea() }
```

- Com `NavigationStack`/`TabView`, deixe as barras transparentes sobre a imagem (`.toolbarBackground(.hidden, for: .navigationBar)` quando fizer sentido) — no iOS 26 as barras já são vidro e deixam a imagem transparecer.
- iOS 26: em layouts com sidebar/inspector, `backgroundExtensionEffect()` estende a imagem sob os painéis laterais.

```kotlin
// Compose (Android): na Activity, antes de setContent
enableEdgeToEdge()

Box(Modifier.fillMaxSize()) {
    Image(
        painter = painterResource(R.drawable.backdrop),   // CMP: Res.drawable.backdrop
        contentDescription = null,
        contentScale = ContentScale.Crop,
        alignment = Alignment.Center,                     // ajuste ao ponto focal
        modifier = Modifier.fillMaxSize(),
    )
    Conteudo(Modifier.windowInsetsPadding(WindowInsets.safeDrawing))
}
```

- Em `Scaffold`, use `containerColor = Color.Transparent` e passe os `innerPadding` ao conteúdo; barras com `TopAppBarDefaults` de container transparente.
- Ícones da status bar legíveis: `enableEdgeToEdge(statusBarStyle = SystemBarStyle.dark(...))` ou `.light(...)` conforme a imagem; no SwiftUI, `.toolbarColorScheme` / `.preferredColorScheme` conforme o caso.
- CMP no iOS: o wrapper SwiftUI do `ComposeUIViewController` precisa de `.ignoresSafeArea()`.

## 5. Garantir legibilidade

Uma foto crua atrás de texto quase nunca passa em contraste. Trate sempre:

- **Scrim em gradiente** nas zonas com texto (topo e/ou base), não um véu uniforme que mata a imagem: transparente → cor de fundo do tema a 60–85%.
- **Escurecer/dessaturar levemente** a imagem inteira em modo escuro; clarear em modo claro, se o conteúdo for extenso.
- **Conteúdo denso vai sobre superfícies** (cards, sheets, vidro — ver skill `layers`), não direto na foto. Direto na imagem só títulos grandes e poucos elementos.
- Verifique contraste ≥ 4.5:1 no pior ponto da imagem atrás do texto, em phone e tablet (o recorte muda o que fica atrás).

## 6. Tablet e orientação

- `scaledToFill` / `ContentScale.Crop` com alinhamento no ponto focal. Confira retrato e paisagem: o assunto não pode ser cortado nem ficar sob o conteúdo principal.
- Em expanded com dois painéis, a imagem continua por trás dos dois (painéis translúcidos) ou fica só no painel hero — não repita/ladrilhe.
- Evite imagem em **todas** as telas: use nas telas de impacto (home, onboarding, detalhe hero, login). Listas longas e formulários funcionam melhor com fundo calmo ou versão bem desfocada da mesma imagem.

## 7. Desempenho

- Não decodifique a imagem em tamanho original a cada recomposição; use o asset do catálogo/`painterResource` (cacheados). Para imagens remotas, Coil / `AsyncImage` com tamanho limitado.
- Parallax e zoom são opcionais, sutis, e desligados com Reduce Motion.

## Entregar

Informe a origem da imagem (fornecida / banco + crédito registrado / gerada), onde o asset foi salvo, em quais telas foi aplicada e como a legibilidade foi garantida.
