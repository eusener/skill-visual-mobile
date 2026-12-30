---
name: layers
description: Cria visual em camadas (profundidade, elevação, superfícies translúcidas) em apps mobile — Liquid Glass / vidro em camadas no iOS com SwiftUI, elevação tonal e blur no Android com Jetpack Compose, e blur multiplataforma em Compose Multiplatform. Use quando pedirem vidro, glass, glassmorphism, Liquid Glass, blur, profundidade, cards flutuantes, elevação, ou quando a interface parecer plana.
---

# Visual em camadas

Leia `../../references/stacks.md` e `../../references/adaptive.md` se ainda não leu nesta sessão. Confira os alvos mínimos (iOS / minSdk) — eles definem os fallbacks.

## Modelo de camadas (vale para todas as plataformas)

Pense a tela como planos empilhados, de trás para frente:

| # | Camada | Conteúdo |
|---|---|---|
| 0 | Fundo | imagem de ponta a ponta, gradiente, luz ambiente |
| 1 | Conteúdo | listas, cards, texto, mídia |
| 2 | Controles flutuantes | barras, tab bar, botões flutuantes, toolbars, chips de filtro |
| 3 | Transitórios | sheets, menus, diálogos, toasts |

Regras:

- Cada camada acima deve ser distinguível da de baixo por **um** meio principal: translucidez/blur, tom de superfície, ou sombra. Não empilhe os três no mesmo elemento.
- Translucidez só faz sentido quando há algo interessante atrás (imagem, cor, conteúdo rolando). Sobre fundo liso, use tom/sombra.
- Mantenha poucos níveis: 3–4 planos no máximo por tela.
- O conteúdo rola **por baixo** dos controles flutuantes — é isso que vende a profundidade.

## iOS — Liquid Glass (iOS 26+)

Liquid Glass é o material da **camada de controles e navegação** (camada 2 e 3), flutuando sobre o conteúdo. Não é material de conteúdo.

**Primeiro, deixe o sistema trabalhar.** Compilando com o SDK do iOS 26, `NavigationStack`, `TabView`, toolbars, sheets, menus e alerts já usam vidro. Antes de adicionar qualquer coisa, remova o que atrapalha: fundos opacos customizados em barras (`.toolbarBackground(cor, ...)`, `UINavigationBarAppearance` opaca), `.presentationBackground` opaco em sheets, tab bars customizadas imitando a nativa.

**Depois, vidro em controles próprios:**

```swift
// Controle flutuante customizado
HStack(spacing: Spacing.sm) { ... }
    .padding(Spacing.md)
    .glassEffect(.regular, in: .rect(cornerRadius: 24))

// Interativo (reage ao toque) e com tinta para ação de destaque
Label("Tocar", systemImage: "play.fill")
    .padding()
    .glassEffect(.regular.tint(.accentColor).interactive())

// Botões
Button("Editar") { }.buttonStyle(.glass)
Button("Salvar") { }.buttonStyle(.glassProminent)   // a ação primária

// Vários vidros próximos: sempre dentro de um container
GlassEffectContainer(spacing: 16) {
    HStack(spacing: 16) {
        ForEach(acoes) { acao in
            BotaoAcao(acao).glassEffect().glassEffectID(acao.id, in: namespace)
        }
    }
}
```

- `GlassEffectContainer` agrupa vidros vizinhos para que amostrem o fundo juntos e se fundam/separem em transições (`glassEffectID` + `@Namespace`). Vidro não amostra outro vidro — elementos soltos lado a lado ficam errados sem o container.
- **Nunca vidro sobre vidro.** Dentro de uma superfície de vidro (sheet, barra), use preenchimentos e vibrância, não outro `.glassEffect`.
- **Não use vidro em conteúdo**: células de lista, cards de feed, blocos de texto. Para cards de conteúdo sobre a imagem, use material (`.regularMaterial`, `.thinMaterial`) ou superfície sólida.
- Tinta (`.tint`) só para sinalizar a ação primária; vidro colorido em tudo destrói a hierarquia.
- Formas: cápsula para controles, raios concêntricos em relação ao container/tela.
- Com rolagem, use o efeito de borda do sistema (`scrollEdgeEffectStyle`) em vez de gradientes/blur caseiros sob as barras.
- Sobre o vidro, use estilos semânticos (`.primary`, `.secondary`): o sistema aplica vibrância e ajusta ao fundo.

**Fallback para iOS < 26** — encapsule uma vez e use em todo o app:

```swift
extension View {
    @ViewBuilder
    func vidro(cornerRadius: CGFloat = 24) -> some View {
        if #available(iOS 26.0, *) {
            self.glassEffect(.regular, in: .rect(cornerRadius: cornerRadius))
        } else {
            self.background(.ultraThinMaterial, in: .rect(cornerRadius: cornerRadius))
        }
    }
}
```

As APIs de Liquid Glass são recentes: confirme nomes e assinaturas na documentação da Apple para o SDK instalado antes de assumir que compilam.

## Android — Jetpack Compose

O Android não tem vidro de sistema. A profundidade nativa vem de **tom de superfície**; blur é um tempero opcional sobre fundos ricos.

- **Elevação tonal (padrão)**: use os papéis de superfície do Material 3, do mais fundo ao mais alto: `surfaceContainerLowest` → `surfaceContainerLow` → `surfaceContainer` → `surfaceContainerHigh` → `surfaceContainerHighest`. Fundo da tela em `surface`, cards um degrau acima, sheets/menus mais acima. Não invente cinzas.
- **Sombra**: reserve para o que realmente flutua (FAB, menus, cards arrastáveis). `Surface(shadowElevation = …)`; em modo escuro a sombra quase não aparece — o tom faz o trabalho.
- **Translucidez com blur sobre imagem**: a biblioteca Haze (`dev.chrisbanes.haze`) desfoca o que está atrás de um composable e funciona em Android e Compose Multiplatform. Padrão: o fundo/conteúdo é marcado como fonte e a barra/card aplica o efeito, compartilhando um `HazeState`. Verifique a API da versão instalada (ela mudou entre versões) e adicione a dependência só com concordância do usuário.
- Sem biblioteca: superfície semitransparente (`surface.copy(alpha = 0.7–0.85f)`) com borda fina clara (`outlineVariant` a baixa opacidade) dá leitura de camada sem blur. `Modifier.blur` desfoca o **próprio** conteúdo, não o que está atrás, e só existe a partir da API 31.
- Barras: `TopAppBar` com `scrollBehavior` (cor muda ao rolar conteúdo por baixo); barra inferior/FAB flutuantes sobre o conteúdo com `contentPadding` na lista para o último item não ficar escondido.
- Material 3 Expressive, se o projeto já usa: toolbars flutuantes e formas mais marcadas reforçam a leitura de camada.

## Kotlin / Compose Multiplatform

- UI compartilhada: mesmas regras do Android (tom + Haze) em `commonMain`, valendo para os dois sistemas.
- Liquid Glass real só em views nativas. Se o app quiser a cara do iOS 26, mantenha a casca de navegação (tab bar, navigation bar, sheets) em SwiftUI e hospede as telas Compose dentro dela; não tente imitar o vidro líquido com blur — fica um pastiche.
- KMP com UI nativa por plataforma: aplique a seção iOS no `iosApp/` e a seção Android no módulo Android, mantendo o mesmo modelo de camadas nos dois.

## Tablet

- Sidebars e painéis laterais são camada 2: translúcidos sobre o fundo (no iOS 26 a sidebar do `NavigationSplitView` já é vidro).
- Painéis lado a lado ficam no mesmo plano; não crie degraus de elevação entre lista e detalhe.
- Sheets em telas grandes: tamanho de formulário/popover, não largura total.

## Acessibilidade e desempenho

- **Reduce Transparency** (`@Environment(\.accessibilityReduceTransparency)`) e **Increase Contrast**: o vidro do sistema se adapta sozinho; superfícies translúcidas feitas à mão precisam virar opacas. No Android, ofereça o caminho opaco quando o blur não estiver disponível.
- Contraste do texto sobre superfície translúcida medido contra o **pior** fundo possível atrás dela.
- Blur custa GPU: poucas superfícies desfocadas por tela, nunca por célula de lista. Em aparelhos Android antigos, caia para tom sólido.

## Entregar

Por tela: mapa de camadas (o que está em cada plano), onde entrou vidro/blur/tom, e os fallbacks implementados.
