# mobile-visual

Plugin do Claude Code para melhorar o visual de apps Android e iOS, em smartphone e tablet. Cobre SwiftUI, Jetpack Compose e Kotlin/Compose Multiplatform. Cada skill audita as telas primeiro e depois aplica as correções no código.

| Skill | O que faz |
|---|---|
| `/mobile-visual:polish` | Passada completa: audita e aplica as cinco skills abaixo, nesta ordem |
| `/mobile-visual:grid-type` | Grade de 8pt e escala tipográfica |
| `/mobile-visual:hierarchy` | Hierarquia visual (primário, secundário, terciário) |
| `/mobile-visual:backdrop` | Imagem de ponta a ponta ligada ao tema do app |
| `/mobile-visual:layers` | Visual em camadas; Liquid Glass no iOS, elevação tonal e blur no Android |
| `/mobile-visual:ambient-light` | Luz ambiente derivada da imagem ou da paleta |

As skills também são acionadas sozinhas quando o pedido combina com a descrição delas.

## Instalação

```
/plugin marketplace add eusener/skill-visual-mobile
/plugin install mobile-visual@skill-visual-mobile
```

Para testar a partir de um clone local, sem instalar: `claude --plugin-dir ./mobile-visual`.

## Estrutura

- `mobile-visual/skills/*/SKILL.md` — uma skill por melhoria, mais a orquestradora `polish`.
- `mobile-visual/references/` — detecção de stack e regras de smartphone/tablet, compartilhadas pelas skills.

## Licença

MIT — veja [LICENSE](LICENSE).
