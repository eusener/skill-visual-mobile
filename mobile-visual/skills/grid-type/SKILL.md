---
name: grid-type
description: Aplica grade de 8 pontos e ajusta a escala tipográfica em apps SwiftUI, Jetpack Compose e Compose Multiplatform. Use quando pedirem para alinhar espaçamentos, padronizar paddings/margens, corrigir "números mágicos" de layout, ajustar tamanhos de fonte, criar tokens de espaçamento ou escala de tipos, ou quando a UI parecer desalinhada ou com fontes inconsistentes.
---

# Grade de 8pt e escala tipográfica

Leia `../../references/stacks.md` (detecção) e `../../references/adaptive.md` (tablet) se ainda não leu nesta sessão.

## Auditar

Procure valores fora da grade e tipografia avulsa:

```bash
# SwiftUI
grep -rnE '\.(padding|frame|offset|cornerRadius)\(|spacing: *[0-9]|\.font\(\.system\(size:' --include='*.swift' .
# Compose
grep -rnE '[0-9]+(\.[0-9]+)?\.(dp|sp)' --include='*.kt' .
```

Sinalize: espaçamentos que não são múltiplos de 4 (5, 10, 14, 15, 18, 20, 30…), tamanhos de fonte literais, mais de ~6 estilos de texto numa tela, alvos de toque menores que 44pt/48dp.

## Grade de espaçamento

Escala única, em pt (iOS) / dp (Android):

| Token | Valor | Uso |
|---|---|---|
| `xxs` | 4 | ícone↔texto, ajustes finos (meio passo) |
| `xs` | 8 | itens dentro de um grupo |
| `sm` | 12 | padding interno compacto (meio passo) |
| `md` | 16 | padding padrão, margem lateral em phone |
| `lg` | 24 | entre grupos, margem lateral em tablet |
| `xl` | 32 | entre seções |
| `xxl` | 48 | respiro de topo, blocos hero |
| `xxxl` | 64 | separações maiores em tablet |

Regras:

- Arredonde cada valor encontrado para o token mais próximo; decida pelo papel (dentro do grupo < entre grupos < entre seções), não só pela proximidade numérica.
- **Proximidade comunica relação**: o espaço dentro de um grupo deve ser claramente menor que o espaço entre grupos (ex.: 8 dentro, 24 entre).
- Tamanhos de componentes também na grade: alturas 40/48/56, ícones 16/20/24/32, avatares 32/40/48/64.
- Raios: 8, 12, 16, 24. Raios aninhados concêntricos: `raio interno = raio externo − padding`. No iOS 26 prefira `ConcentricRectangle` / `.rect(corners: .concentric)` quando disponível.
- Alvos de toque: mínimo 44×44pt (iOS) e 48×48dp (Android), mesmo que o ícone seja menor.
- Valores ditados pelo sistema (hairline de 1px, alturas de barras nativas, insets de safe area) ficam fora da grade — não force.

### Onde colocar os tokens

Se o projeto já tem tokens, estenda-os. Senão:

```swift
// SwiftUI
enum Spacing {
    static let xxs: CGFloat = 4, xs: CGFloat = 8, sm: CGFloat = 12, md: CGFloat = 16
    static let lg: CGFloat = 24, xl: CGFloat = 32, xxl: CGFloat = 48, xxxl: CGFloat = 64
}
```

```kotlin
// Compose / commonMain
object Spacing {
    val xxs = 4.dp; val xs = 8.dp; val sm = 12.dp; val md = 16.dp
    val lg = 24.dp; val xl = 32.dp; val xxl = 48.dp; val xxxl = 64.dp
}
```

Substitua os literais pelas constantes em todas as telas tocadas.

## Escala tipográfica

Use a escala **da plataforma**; ela já vem com line-height, tracking e acessibilidade corretos.

**iOS — text styles (Dynamic Type)**

| Papel | Estilo | Tamanho padrão |
|---|---|---|
| Título de tela | `.largeTitle` (bold) | 34 |
| Título de seção | `.title2` / `.title3` | 22 / 20 |
| Ênfase em linha | `.headline` | 17 semibold |
| Corpo | `.body` | 17 |
| Secundário | `.subheadline` / `.callout` | 15 / 16 |
| Legendas, metadados | `.footnote` / `.caption` | 13 / 12 |

- Troque `.font(.system(size: N))` pelo text style de papel equivalente. Se precisar mesmo de um tamanho fora da escala (número hero, por exemplo), use `.font(.system(size: N)).dynamicTypeSize(...)` consciente ou `@ScaledMetric` para que escale.
- Dimensões que acompanham o texto (ícone ao lado de label, altura de chip): `@ScaledMetric`.

**Android / Compose — Material 3**

| Papel | Estilo | sp / line-height |
|---|---|---|
| Hero | `displaySmall` | 36 / 44 |
| Título de tela | `headlineMedium` / `headlineSmall` | 28 / 36 · 24 / 32 |
| Título de seção | `titleLarge` | 22 / 28 |
| Título de item | `titleMedium` | 16 / 24 |
| Corpo | `bodyLarge` / `bodyMedium` | 16 / 24 · 14 / 20 |
| Rótulos, botões | `labelLarge` | 14 / 20 |
| Legendas | `bodySmall` / `labelSmall` | 12 / 16 · 11 / 16 |

- Troque `fontSize = N.sp` por `MaterialTheme.typography.<estilo>`. Personalizações (fonte da marca, pesos) vão em `Typography(...)` no tema, uma vez.
- Sempre `sp` para texto, nunca `dp`. Line-heights múltiplos de 4.

**Nas duas plataformas**

- Máximo de ~4–6 estilos por tela. Se dois estilos diferem em 1–2 pontos, funda-os.
- Saltos visíveis entre níveis (razão ≥ ~1.2); títulos distinguem-se por tamanho **e** peso.
- No máximo dois pesos além do regular (ex.: semibold e bold).
- Em tablet a escala é a mesma; ganhe hierarquia com espaço e colunas, não inflando fontes. Limite a largura de leitura (~600–700).
- Teste com fonte grande (Dynamic Type XXL / `fontScale = 1.5`): nada cortado, linhas quebram, layouts horizontais viram verticais quando preciso (`ViewThatFits`, `FlowRow`).

## Entregar

Liste os tokens criados/estendidos e, por tela, os valores normalizados. Compile e compare screenshots quando possível.
