# Scarlet Native X6 Pro

Fork do **Paldea Native v1.1.13** (https://github.com/simipoB/Paldea-Native-Android), que roda Pokémon Scarlet / Violet de forma
nativa no Android, ajustado para o **POCO X6 Pro** (Dimensity 8300 Ultra, GPU Mali-G615 MC6, HyperOS).

Os ajustes são os mesmos que deixaram o Pokémon Sword em 30 fps cravados no X6 Native
(https://github.com/Alanroschel13/x6-native). Os detalhes de cada um estão em
[docs/LICOES_MALI_RECOMPS.md](docs/LICOES_MALI_RECOMPS.md). O README original está em
[docs/UPSTREAM_README.md](docs/UPSTREAM_README.md).

O app tem pacote próprio (`com.scarletx6.*`) e pasta própria (`Documents/Scarlet Native X6 Pro`), então instala ao lado do
Paldea Native e do X6 Native sem conflito.

## O que muda

Todas as mudanças estão marcadas com `X6 Native` nos comentários do código. Os ajustes de perfil valem só no Dimensity 8300 / 8350
(MT6897 / MT6896); os outros celulares ficam como no Paldea Native.

| Mudança | Onde | Como desfazer |
|---|---|---|
| Threads principais só nos núcleos fortes (4 a 7); clock ilegível conta como núcleo ligado | `android_main.c` `pin_update` | menu: Testes X6 → Núcleos do jogo → Como antes (`DM_CPU_NO_LITTLE=0`) |
| Sem modo eco da CPU | `android_main.c` `quality_tier` | `DM_CPU_ECO=1` no env.txt |
| Gravação de comandos em 2 threads | `quality_tier` | Testes X6 → Gravação → 1 thread (`DM_NR_MT=0`) |
| Barreiras estreitas entre passes | `quality_tier` (`DM_NR_NARROW_BARRIER=1`) | Testes X6 → Barreiras entre passes → Completas |
| 3 threads para montar pipelines; até 1600 pipelines guardados | `nr_shader.c`, `quality_tier` | `DM_NR_ASYNC_THREADS=1`, `DM_VK_PIPE_KEEP=800` |
| Passes em camadas (cubos / camadas da mesma imagem) | `quality_tier` (`DM_GR_LAYERED=1`, `DM_GR_CBFWD=1`) | Testes X6 → Reflexos (cubos) → Separados |
| Shaders em 32 bits no driver da Arm (evita chamas e brilhos brancos) | `nr_shader.c` | Testes X6 → Precisão dos shaders |
| Steady picture ligado por padrão no driver da Arm (anti-cintilação) | `nr_scale.c`, `nvn_vk.c` | Display → Steady picture → Off |
| PanVK na Mali: `Q_NVN_ASYNC` e `Q_FRAME_HOLD` | `vk_quirks.h` | — |
| Menu "Testes X6 Native (Mali)" na página Sistema, com medição de GPU por etapa | `GameMenu.java` | — |

Os ajustes vieram de medições no Pokémon Sword. O Scarlet / Violet usa outra engine do jogo (Trinity), então cada um precisa
ser medido de novo aqui: use **Testes X6 → Medir GPU por etapa → On** e mande o debug report.

## Build

Cada push no `main` compila o APK no GitHub Actions (`.github/workflows/build-apk.yml`, com `GAME=01008F6008C5E000`) e publica uma
release `build-<n>` com o `ScarletNativeX6Pro.apk`.

Para instalar builds novos por cima dos antigos, todos precisam da mesma chave de assinatura. A chave fica no cache do Actions; para
fixá-la, crie o secret `KEYSTORE_B64` (base64 de um keystore com senha `android` e alias `debug`).

Licença: a do projeto original (veja `LICENSE`, `LICENSE-MIT` e `NOTICE`).
