---
name: polish
description: Passada completa de polimento visual em um app mobile (SwiftUI, Jetpack Compose ou Kotlin/Compose Multiplatform), para smartphone e tablet. Audita as telas e depois aplica, em ordem, grade de 8pt e escala tipográfica, hierarquia visual, imagem de ponta a ponta, camadas/Liquid Glass e luz ambiente. Use quando pedirem para "melhorar o visual", "deixar o app bonito", "polir a UI", "dar cara premium" ou "redesign" de um app Android/iOS.
argument-hint: "[tela ou caminho opcional]"
---

# Polimento visual mobile

Orquestra as cinco skills do plugin. Se `$ARGUMENTS` indicar uma tela ou caminho, limite o trabalho a ela; caso contrário, cubra as telas principais.

## 1. Reconhecer

Leia `../../references/stacks.md` e `../../references/adaptive.md`. Detecte a stack, o tema existente, os alvos mínimos (iOS / minSdk) e liste as telas. Se puder compilar, capture screenshots "antes" em phone e tablet.

## 2. Auditar (antes de editar qualquer coisa)

Apresente um diagnóstico curto, por tela, em tabela:

| Tela | Área | Problema encontrado | Correção proposta |
|---|---|---|---|

Áreas: grade/tipografia, hierarquia, fundo, camadas, luz. Cite `arquivo:linha`. Liste só problemas reais — se uma área já está boa, diga que está. Inclua no diagnóstico qualquer decisão que dependa do usuário (ex.: qual imagem usar, se não houver nenhuma no projeto).

Mostre o diagnóstico e siga para a aplicação, a menos que o usuário tenha pedido só auditoria ou exista uma decisão que só ele pode tomar.

## 3. Aplicar, nesta ordem

A ordem importa: cada etapa depende da anterior.

1. **`grid-type`** — tokens de espaçamento e escala tipográfica. É a fundação; o resto usa esses tokens.
2. **`hierarchy`** — o que é primário, secundário e terciário em cada tela.
3. **`backdrop`** — imagem de ponta a ponta ligada ao tema do app.
4. **`layers`** — superfícies em camadas sobre o fundo; Liquid Glass no iOS.
5. **`ambient-light`** — luz ambiente derivada do fundo e da paleta.

Carregue cada skill ao chegar na etapa e siga as instruções dela. Aplique tela por tela, mantendo o app compilando entre etapas.

## 4. Verificar e relatar

- Compile cada plataforma que o ambiente permitir e capture os screenshots "depois" (phone e tablet, claro e escuro).
- Confira os itens que quebram com mais frequência: texto sobre imagem com contraste ≥ 4.5:1, fonte grande sem corte, Reduce Motion / Reduce Transparency respeitados, insets corretos sob status bar e barra de gestos.
- Relate: o que mudou por tela, o que foi verificado visualmente, e o que **não** pôde ser verificado (ex.: iOS fora do macOS).

## Princípios

- Estenda o design system do projeto; não crie um paralelo.
- Contenção: imagem + vidro + luz juntos saturam rápido. O conteúdo é o protagonista; os efeitos servem a ele.
- Não mude fluxo, textos ou comportamento — só a apresentação.
