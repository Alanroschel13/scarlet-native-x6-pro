# Scarlet Native X6 Pro — notas para o Claude

Fork pessoal de teste do Paldea Native v1.1.13 (Pokémon Scarlet / Violet), ajustado para o **POCO X6 Pro** do usuário:
Dimensity 8300 Ultra (MT6897), Mali-G615 MC6, HyperOS / Android 16, driver da Arm r44p1, 12 GB de RAM.
O usuário escreve em **português do Brasil**: responda em português.

Leia primeiro:
- `docs/ESTADO_ATUAL.md`: onde o trabalho parou, o que já foi medido e os próximos passos.
- `docs/LICOES_MALI_RECOMPS.md`: as lições do Mali tiradas do X6 Native (Sword), o projeto irmão.

## Como compilar e publicar
- Os builds rodam no GitHub Actions (`.github/workflows/build-apk.yml`, GAME=01008F6008C5E000).
- Neste repositório o push **não** dispara o workflow. Dispare à mão:
  `gh api -X POST repos/Alanroschel13/scarlet-native-x6-pro/actions/workflows/build-apk.yml/dispatches -f ref=main`
- O release sai como `build-<n>`, com o arquivo `ScarletNativeX6Pro.apk`. Para conferir, use REST: `gh api repos/Alanroschel13/scarlet-native-x6-pro/releases/tags/build-<n>`.
  GraphQL (`gh release view`) não funciona nas sessões do Claude Code.
- Push a partir de um clone raso: `git -c push.negotiate=true push`. O aviso "push negotiation failed" é inofensivo.
- Não há android.jar no container. Para checar o Java: `javac *.java` e procurar só erros de sintaxe; os erros de símbolo do Android são esperados.
- Nunca faça commit de keystore. A assinatura usa o cache do Actions, ou o secret opcional KEYSTORE_B64.

## Android Squad (use em toda tarefa Android)
Em qualquer tarefa de construir, corrigir, revisar, auditar, otimizar ou analisar o app, use a skill **android-squad** (`.claude/skills/android-squad/SKILL.md`).
- Ela ativa só os especialistas necessários. Cada especialista segue a sua skill de papel em `.claude/skills/android-squad/roles/`:
  - ux-designer, ui-engineer, frontend-android, backend-api, database-android
  - reverse-engineering, recompilation-android, programmer-android
  - process-auditor, supervisor-orchestrator
- Mudanças grandes ou de risco vão para o agente `android-auditor` (`.claude/agents/android-auditor.md`): código nativo, assinatura, segurança.
- Stack real deste projeto, que prevalece sobre o padrão do squad (Kotlin / Compose / Room):
  - app Android em **Java puro, sem Gradle** (`dm/android/app/java/com/nxnative`, UI feita em código, sem XML);
  - APK montado por `dm/android/tools/build_apk.py` via `scripts/build_apk_pc.sh`;
  - motor nativo em **C** com NDK (`dm/gfx`, `dm/host`, `dm/android/app/jni`) e Vulkan.
  - O `detect_stack.sh` responde "project: none" aqui por não haver Gradle; isso é esperado.
- O usuário lê as respostas: o YAML do squad pode vir junto, mas a explicação principal deve ser em português claro.

## Privacidade
O e-mail e os dados pessoais do usuário nunca vão para serviços externos.
