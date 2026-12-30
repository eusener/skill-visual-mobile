---
name: hierarchy
description: Ajusta a hierarquia visual de telas mobile em SwiftUI, Jetpack Compose e Compose Multiplatform — o que o olho vê primeiro, segundo e terceiro. Use quando a tela parecer "chapada", poluída, sem foco, com tudo no mesmo peso, com vários botões competindo, ou quando pedirem para destacar a ação principal, organizar a tela ou melhorar a leitura em smartphone ou tablet.
---

# Hierarquia visual

Depende dos tokens de `grid-type`; se o projeto ainda não tem escala de espaçamento e de tipos, aplique aquela skill antes. Leia `../../references/adaptive.md` para tablet.

## Auditar cada tela

Responda por escrito, para cada tela:

1. **Qual é o propósito da tela em uma frase?** (ex.: "ver o saldo e pagar uma conta")
2. **Qual é o único elemento primário?** O dado ou a ação que serve a esse propósito.
3. **O que o olho pega primeiro hoje?** Olhe o screenshot desfocado/de longe (teste do olho semicerrado). Se não for o elemento do item 2, há problema.

Sintomas comuns: vários botões preenchidos na mesma tela; todos os textos com o mesmo tamanho/peso/cor; cor de destaque usada em decoração; cards idênticos para conteúdos de importância diferente; espaçamento uniforme que não agrupa nada; bordas e divisores em tudo.

## Corrigir

Distribua os elementos em **três níveis**, e use as alavancas abaixo de forma combinada — um nível acima difere em pelo menos duas delas.

| Alavanca | Primário | Secundário | Terciário |
|---|---|---|---|
| Tamanho | estilo de título/hero | corpo | legenda |
| Peso | semibold/bold | regular | regular |
| Cor do texto | `.primary` / `onSurface` | `.secondary` / `onSurfaceVariant` | `.tertiary` / `onSurfaceVariant` reduzido |
| Cor de destaque | sim (accent/`primary`) | não | não |
| Espaço ao redor | mais | médio | menos |
| Posição | topo ou zona do polegar | meio | periferia |

Regras:

- **Uma ação primária por tela.** Um único botão preenchido (`.borderedProminent` / `.glassProminent`; `Button` filled). As demais viram tonal/contorno/texto (`.bordered`, `.plain`; `FilledTonalButton`, `OutlinedButton`, `TextButton`). Ações destrutivas não são primárias por padrão.
- **Cor de destaque é escassa.** Reserve-a para a ação primária e estado selecionado. Remova-a de ícones decorativos, títulos e divisores.
- **Rebaixar também é hierarquia.** Muitas vezes a correção é enfraquecer o resto (cor secundária, peso regular, tamanho menor), não inflar o principal.
- **Agrupe por proximidade** antes de recorrer a caixas e linhas: espaço pequeno dentro do grupo, grande entre grupos. Remova divisores e bordas que o espaçamento já resolve.
- **Números e dados-chave** podem ser o hero: grande, com rótulo pequeno em cor secundária acima ou abaixo.
- **Alinhamento**: uma borda esquerda comum por tela; centralize apenas blocos hero e estados vazios.
- **Zona do polegar (phone)**: ação primária no terço inferior ou em barra inferior; ações raras/destrutivas no topo ou em menu.
- **Use cores semânticas do sistema**, nunca cinzas com opacidade fixa — elas se adaptam a modo escuro, alto contraste e a fundos com vidro/imagem.

## Tablet

- Não estique a hierarquia do phone. Em medium/expanded use lista-detalhe (`NavigationSplitView`, `ListDetailPaneScaffold`): o painel de detalhe é o primário; a lista é secundária.
- Grades de cards: destaque um item (span de 2 colunas ou card maior) em vez de N cards iguais.
- Ação primária próxima ao conteúdo a que se refere, não perdida num canto distante da tela.

## Acessibilidade (não negociável)

- Contraste: texto ≥ 4.5:1 (≥ 3:1 para texto grande e ícones essenciais). Rebaixar um texto não pode derrubá-lo abaixo disso.
- Hierarquia não pode depender só de cor: combine com tamanho, peso ou posição.
- A ordem de leitura do VoiceOver/TalkBack deve seguir a hierarquia visual; marque títulos (`.accessibilityAddTraits(.isHeader)`, `Modifier.semantics { heading() }`).

## Entregar

Por tela: propósito, elemento primário escolhido, e o que foi promovido/rebaixado/removido. Refaça o teste do olho semicerrado no screenshot final quando houver.
