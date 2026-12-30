# Smartphone e tablet

Toda melhoria deve funcionar nas duas classes de tamanho. Não use largura fixa de tela nem cheque modelo de aparelho.

## Classes de largura

| Classe | Largura | Aparelhos típicos | Margem lateral | Colunas |
|---|---|---|---|---|
| Compact | < 600dp/pt | smartphone em retrato | 16 | 1 |
| Medium | 600–839 | tablet retrato, dobrável aberto, iPad em Split View | 24 | 1–2 |
| Expanded | ≥ 840 | tablet paisagem, iPad tela cheia | 24–32 | 2–3 |

- **Compose / CMP**: `currentWindowAdaptiveInfo().windowSizeClass` (material3-adaptive). Prefira `NavigationSuiteScaffold` e `ListDetailPaneScaffold` a ifs manuais.
- **SwiftUI**: `@Environment(\.horizontalSizeClass)`, `NavigationSplitView`, `ViewThatFits`, `.containerRelativeFrame`. iPad em Split View/Slide Over vira `compact` — por isso nunca decida por `UIDevice.userInterfaceIdiom`.

## Regras

- **Largura de leitura**: texto corrido e formulários limitados a ~600–700 de largura, centralizados; não estique linhas de texto por um tablet inteiro.
- **Mais espaço, não coisas maiores**: em tablet aumente margens, colunas e respiro; não escale fonte e componentes proporcionalmente.
- **Navegação**: barra inferior em compact; rail/sidebar em medium/expanded.
- **Imagem e luz**: fundo de ponta a ponta deve recortar bem em retrato e paisagem (ponto focal definido); efeitos de luz posicionados por fração do tamanho, nunca por coordenada absoluta.
- **Alvos de toque**: 44×44pt no iOS, 48×48dp no Android, em qualquer tamanho.
- Teste: phone retrato, tablet retrato, tablet paisagem, e fonte grande (Dynamic Type / fontScale 1.3+).
