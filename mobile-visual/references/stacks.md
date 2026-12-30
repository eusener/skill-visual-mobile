# Detecção de stack e convenções

Descubra a stack antes de tocar em qualquer tela. Um projeto pode ter mais de uma.

| Sinal no repositório | Stack | Onde fica a UI |
|---|---|---|
| `*.xcodeproj` / `Package.swift` + arquivos com `import SwiftUI` | SwiftUI nativo | `**/*.swift` |
| `build.gradle(.kts)` com `com.android.application` e `androidx.compose` (sem `kotlin("multiplatform")`) | Jetpack Compose nativo | `app/src/main/**/*.kt` |
| `kotlin("multiplatform")` + `org.jetbrains.compose` | Compose Multiplatform (UI compartilhada) | `composeApp/src/commonMain/**` (ou `shared/`) |
| `kotlin("multiplatform")` sem `org.jetbrains.compose`, com `iosApp/` em SwiftUI | KMP com UI nativa | Compose em `androidMain`/`androidApp`, SwiftUI em `iosApp/` |

Depois de detectar, levante antes de editar:

- **Tema existente**: `Theme.kt`, `Color.kt`, `Type.kt`, `MaterialTheme`, asset catalogs, `Color("...")`, extensões de `Font`/`ShapeStyle`. Estenda o que existe; não crie um segundo sistema de tokens ao lado.
- **Alvo mínimo**: `IPHONEOS_DEPLOYMENT_TARGET` e `minSdk`. Eles decidem quais APIs precisam de `if #available` / checagem de `Build.VERSION.SDK_INT`.
- **Versões das bibliotecas**: Compose BOM, Compose Multiplatform, Material 3. Antes de usar uma API recente (Liquid Glass, Haze, `MeshGradient`, adaptive layouts), confirme a assinatura na documentação oficial da versão instalada — essas APIs mudaram entre versões.
- **Telas**: liste as telas/composables de nível de tela e comece pelas de maior tráfego (home, detalhe, onboarding).

## Em Compose Multiplatform

- Tokens e componentes vão em `commonMain`. Só use `expect/actual` quando o efeito exigir API de plataforma (ex.: shader AGSL no Android, material nativo no iOS).
- Recursos: `composeResources/drawable` + `painterResource(Res.drawable.nome)`.
- No iOS, o Compose é hospedado num `ComposeUIViewController`; para ir de ponta a ponta o wrapper SwiftUI precisa de `.ignoresSafeArea()` e o conteúdo deve tratar `WindowInsets.safeDrawing` no lado Compose.
- Liquid Glass de verdade só existe em views nativas. Em UI compartilhada, use blur (Haze) no conteúdo e, se o projeto quiser vidro real, deixe barras de navegação/tab a cargo do SwiftUI nativo.

## Verificação

Sempre que o ambiente permitir, compile e capture a tela antes e depois:

- Android: `./gradlew :app:assembleDebug` (ou `:composeApp:assembleDebug`), `adb exec-out screencap -p > depois.png`.
- iOS (somente macOS com Xcode): `xcodebuild ... build`, `xcrun simctl io booted screenshot depois.png`.
- Previews: mantenha/adicione `#Preview` e `@Preview` em phone e tablet para cada tela alterada.

Se não for possível compilar uma das plataformas (ex.: iOS fora do macOS), diga isso explicitamente no relatório final em vez de afirmar que foi verificado.
