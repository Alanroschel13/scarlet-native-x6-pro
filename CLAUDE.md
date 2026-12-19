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

## Privacidade
O e-mail e os dados pessoais do usuário nunca vão para serviços externos.
