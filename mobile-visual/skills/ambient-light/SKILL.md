---
name: ambient-light
description: Aplica efeitos de luz ambiente em apps mobile (SwiftUI, Jetpack Compose, Compose Multiplatform) — brilhos difusos de cor derivados da imagem ou da paleta, glow atrás de elementos-chave, gradientes mesh animados, sombras coloridas. Use quando pedirem luz ambiente, ambient light, glow, aura, brilho, atmosfera, fundo "vivo", gradiente animado ou iluminação na interface.
---

# Luz ambiente

Luz ambiente é cor difusa que parece emanar do conteúdo e banhar o que está em volta. Ela dá atmosfera e liga fundo, camadas e conteúdo numa cena só. É o último passo: depende do fundo (`backdrop`) e das superfícies (`layers`).

Leia `../../references/adaptive.md` se ainda não leu nesta sessão.

## Princípios

- **A luz tem origem.** Ela vem de algo na tela: a imagem de fundo, a capa de um álbum, o card em destaque, a cor da marca. Luz sem fonte é só mancha.
- **Cores derivadas, não inventadas**: 2–3 cores extraídas da imagem/conteúdo ou da paleta do tema.
- **Sutil**: opacidade típica 0.15–0.35, blur grande (60–120), bordas nunca visíveis. Se alguém nota o efeito antes do conteúdo, está forte demais.
- **Fica na camada 0–1**, atrás do conteúdo; superfícies translúcidas acima dela pegam a cor de graça.
- **Uma ou duas fontes por tela.** Mais que isso vira ruído.
- Modo escuro aceita luz mais saturada; em modo claro reduza saturação e opacidade (vira um tingimento suave).

## Receitas

### 1. Aura do conteúdo (a mais eficaz)

Uma cópia ampliada e muito desfocada da imagem atrás dela mesma — a "luz" que a capa/foto projeta.

```swift
// SwiftUI
Image(capa).resizable().scaledToFit()
    .clipShape(.rect(cornerRadius: 16))
    .background {
        Image(capa).resizable().scaledToFit()
            .blur(radius: 60).opacity(0.6).scaleEffect(1.2)
            .accessibilityHidden(true)
    }
```

```kotlin
// Compose (Modifier.blur exige API 31+; abaixo disso use a receita 2)
Box(contentAlignment = Alignment.Center) {
    Image(painter, null, Modifier.matchParentSize().scale(1.2f).blur(60.dp).alpha(0.6f))
    Image(painter, descricao, Modifier.clip(RoundedCornerShape(16.dp)))
}
```

### 2. Focos de luz no fundo

Gradientes radiais grandes e suaves, posicionados por **fração** da tela (funciona em phone e tablet, retrato e paisagem).

```swift
// SwiftUI
ZStack {
    Color(.systemBackground)
    Circle().fill(cor1.opacity(0.30)).blur(radius: 100)
        .containerRelativeFrame(.horizontal) { w, _ in w * 0.9 }
        .offset(x: -80, y: -220)
    Circle().fill(cor2.opacity(0.22)).blur(radius: 120)
        .containerRelativeFrame(.horizontal) { w, _ in w * 0.8 }
        .offset(x: 120, y: 260)
}
.ignoresSafeArea()
```

```kotlin
// Compose / commonMain — gradiente radial já é difuso; não precisa de blur (funciona em qualquer API)
Box(
    Modifier.fillMaxSize().drawBehind {
        drawRect(Brush.radialGradient(
            listOf(cor1.copy(alpha = 0.30f), Color.Transparent),
            center = Offset(size.width * 0.2f, size.height * 0.15f),
            radius = size.maxDimension * 0.6f,
        ))
        drawRect(Brush.radialGradient(
            listOf(cor2.copy(alpha = 0.22f), Color.Transparent),
            center = Offset(size.width * 0.85f, size.height * 0.8f),
            radius = size.maxDimension * 0.55f,
        ))
    }
)
```

### 3. Gradiente mesh (iOS 18+)

`MeshGradient(width:height:points:colors:)` com 3×3 pontos e as cores da paleta dá um campo de luz orgânico; animar levemente os pontos internos cria respiração. Abaixo do iOS 18, caia para a receita 2.

### 4. Sombra colorida / glow do elemento primário

O elemento primário projeta a própria cor em vez de sombra preta:

```swift
.shadow(color: Color.accentColor.opacity(0.35), radius: 24, y: 12)
```

```kotlin
// Android API 28+; em CMP confirme o suporte no alvo iOS
Modifier.shadow(16.dp, shape, ambientColor = primary, spotColor = primary)
```

Use em **um** elemento por tela (o primário da skill `hierarchy`).

### 5. Luz sobre imagem de fundo

Com `backdrop` aplicado, a luz ambiente vem da própria imagem: extraia a cor dominante (Android: Palette / `material-kolor`; iOS: média via `CIAreaAverage`; ou escolha manualmente 2 cores da imagem) e use-a para tingir scrims, bordas de cards e a sombra colorida. Assim as superfícies parecem iluminadas pela foto.

### 6. Shader (opcional, avançado)

Android 13+ (`RuntimeShader`/AGSL) e iOS 17+ (`.colorEffect`/`.layerEffect` com Metal) permitem luz procedural. Só use se o projeto já tem shaders ou o usuário pedir; exige fallback para as receitas acima.

## Movimento

- Luz parada já funciona. Se animar: deriva lenta (ciclos de 8–20 s), amplitude pequena, easing suave — "respirar", não "pulsar".
- SwiftUI: `TimelineView(.animation)` ou `withAnimation(.easeInOut(duration: 12).repeatForever(autoreverses: true))`. Compose: `rememberInfiniteTransition` animando centros/alpha.
- **Reduce Motion**: luz estática. SwiftUI `@Environment(\.accessibilityReduceMotion)`; Android, verifique `Settings.Global.ANIMATOR_DURATION_SCALE == 0` (em CMP, via `expect/actual`).
- Pause quando a tela não está visível; não anime em telas de lista longa ou durante rolagem pesada.

## Limites

- Contraste do texto medido **com** a luz aplicada, no ponto mais claro/saturado atrás dele.
- Nada de luz em telas de tarefa densa (formulários, tabelas, configurações): no máximo um tingimento estático muito leve.
- Custo: blur grande em view grande é caro. Prefira gradiente radial a blur quando o resultado for equivalente; rasterize camadas estáticas (`.drawingGroup()` / `graphicsLayer`) e meça em aparelho modesto se houver animação.
- Em tablet, não escale a intensidade com a tela: mesma opacidade, raios proporcionais.

## Entregar

Por tela: qual é a fonte da luz, de onde vieram as cores, receita usada, comportamento com Reduce Motion e fallback por versão de sistema.
