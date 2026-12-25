# Registro de todas as ações nos 4 repositórios X6

Registro feito em 2026-12-25 a partir do histórico de commits e dos releases de cada repositório no GitHub.

**Aparelho-alvo de todos:** POCO X6 Pro, com Dimensity 8300 Ultra (MT6897), GPU Mali-G615 MC6, HyperOS / Android 16, driver da Arm r44p1 e 12 GB de RAM.

| Jogo | Repositório | Base | Pacote | Builds | Situação |
|---|---|---|---|---|---|
| Sword / Shield | [x6-native](https://github.com/Alanroschel13/x6-native) | Galar Native 1.1.16 | `com.x6native.pokemonshield` | build-1 a build-22 | **30 fps cravados**, inclusive na Wild Area; interface nova |
| Scarlet / Violet | [scarlet-native-x6-pro](https://github.com/Alanroschel13/scarlet-native-x6-pro) | Paldea Native 1.1.13 | `com.scarletx6.pokemonviolet` | build-1 a build-28 | Imagem e menu corrigidos; ~22–30 fps, limitado pela GPU |
| Let's Go Eevee | [letsgo-native-x6-pro](https://github.com/Alanroschel13/letsgo-native-x6-pro) | motor `dm` do x6-native (df9f748) | `com.x6native.pokemonletsgoeevee` | build-2 a build-20 | **Jogável**; ~27–28 fps fora de casa; crash na escada em investigação |
| Legends: Arceus | [arceus-x6-native](https://github.com/Alanroschel13/arceus-x6-native) | Arceus Native 1.1.16 | `com.x6native.pokemonarceus` | build-2 a build-8 (tags) | Otimizações do Mali e interface nova aplicadas |

Todos compilam no GitHub Actions e publicam o APK num release `build-<n>`. A ordem dos trabalhos foi: Sword primeiro, depois Scarlet; Let's Go e Arceus começaram do motor e das lições do Sword.

---

## Ações para rodar na GPU Mali, jogo por jogo

Todas as correções abaixo estão **no código do próprio app**: no motor C/Vulkan e nos padrões do MT6897 em `android_main.c` `quality_tier()`. Elas funcionam com o **driver de fábrica da Arm (r44p1)** que já vem no celular. Nenhuma depende de PanVK, Turnip ou outro driver instalado: o PanVK foi testado no começo e ficou mais lento e travando, por isso foi abandonado.

Cada correção pode ser desfeita pelo menu ou pelo `env.txt`, e o que o jogador escolhe sempre vence o padrão.

### Base comum: correções de Mali que já vêm no motor
Todos os quatro apps partem do mesmo motor `dm`, que já trazia estas proteções para o driver da Arm (do upstream):

| Correção | O que resolve |
|---|---|
| Texturas BC convertidas na CPU no driver da Arm (`Q_G615_SAFE`, `DM_VK_BC_TRANSCODE`) | A Mali não tem BC; o conversor na GPU travava (tela preta depois do título) |
| Conversão das texturas uma vez no setup (texture prefill) | Mali, Xclipse e PowerVR sem BC |
| 4 causas de tela preta no driver da Arm corrigidas; verificação de tela branca (`Q_B10_STANDIN`, `Q_MALI_WHITE_CHECK`, `nr_mali.c`) | Telas pretas ou brancas |
| Desenhos em mais de 8 camadas feitos de 8 em 8 no driver da Arm | Tabela de cor quase vazia: mundo escuro |
| Regras de float do Switch nos shaders: `Q_FLOAT_CONTROLS`, `Q_NAN_MINMAX`, `Q_EXACT_MATH`, registradores zerados | Infinito, NaN e min/max como no console |
| Formatos que mantêm a compressão AFBC da Mali (`Q_ARM_FORMATS`) | Banda de memória |
| Texturas "leves" do perfil não usadas antes do r49 (`Q_TEX_HALF_UNSAFE`) | Texturas erradas |
| Tempo de GPU por fences quando não há timestamps (`Q_GPU_TIME_OFF`) | Medição |
| Resolução automática com piso de 70 % na Mali | Imagem borrada demais |

### Sword / Shield (Galar X6 Native)

**CPU**
- Threads do quadro fora dos núcleos A510 (piso de 60 % da `cpu_capacity`).
- Núcleo forte com clock ilegível (0) conta como ligado. Era o bug do HyperOS no cpu4-6.
- Modo eco desligado (`DM_CPU_ECO=0`).
- Comandos Vulkan gravados em 2 threads (`DM_NR_MT=2`).

**Tempo de GPU**
- Barreiras estreitas entre passes de desenho (`DM_NR_NARROW_BARRIER=1`).
- Cubos de reflexo em passes com camadas (`DM_GR_LAYERED=1`; a G615 tem `shaderOutputLayer`).
- Cópias de constantes dentro do passe (`DM_GR_CBFWD=1`), também nas listas de comandos gravadas (`GRC_COPY_BUFFER`). Isso tirou ~540 barreiras completas por quadro na Wild Area.
- Tier mid com sombras lowest e spawn 70 %.
- Testado e desligado: rodízio dos cubos (`DM_GR_PROBE_EVERY`).

**Pipelines (cena congelada)**
- 3 threads montando pipelines (`DM_NR_ASYNC_THREADS=3`).
- Limite de 1600 pipelines guardados (`DM_VK_PIPE_KEEP=1600`).

**Gráficos corrigidos no app**
- Chamas e brilhos brancos: 16 bits (`DM_NR_FS_RELAXED`) desligado quando vem do perfil, no driver da Arm. Os shaders calculam em 32 bits.
- Piscadas e pontos: Steady picture (`DM_STEADY`) ligado por padrão no driver da Arm.
- Bug na estação de trem: um shader que faltava no pacote (`c6fd9bbfd9794392`) foi salvo e convertido.
- Suspeita de bug: a suavização de bordas saiu do padrão.

**Ritmo:** frame rate Auto = 30 na Mali (`x6_mali_phone()`).

### Scarlet / Violet (Scarlet Native X6 Pro)

- **CPU, tempo de GPU e pipelines:** as mesmas do Sword, vindas do patch do X6 Native no build-1. São threads nos núcleos fortes, sem eco, barreiras estreitas, 3 threads de pipeline, limite de 1600, camadas e CBFWD.
- **Envio do quadro em partes** de 150 desenhos (`DM_GR_SPLIT=150`): a GPU começa enquanto o resto do quadro ainda é traduzido. Quadro de 46–50 para 33–38 ms.
- **Resolução:** sem resolução automática abaixo da do jogo (720p continua 720p, depois upscale SGSR para 1080p).
- **Profundidade:** passes só de profundidade com o vértice reduzido à posição (`DM_NR_VDROP_NOFS`).
- **Testado sem ganho:** texturas comprimidas, precisão mista e de 16 bits, render passes, LOD 75 % e 50 %, escala 3D 75 %. O `SYNC_LAG` foi reprovado: quebra a imagem.

**Gráficos corrigidos no app**
- Imagem quadriculada: o Steady picture forçava o upscaler sharp. Foi trocado por SGSR.
- Roupa pontilhada e pontos pretos no sol e nas ondas: correção de NaN e infinito nos shaders (`DM_NR_PROBE=nanfix,nantex`, limite ±65000, que é finito no formato B10G11R11). Fica ligada por padrão no MT6897.
- App fechando ao abrir o menu: o driver GL da Mali caía ao criar um contexto OpenGL com o Vulkan rodando. Uma janela de 1 pixel mantém o contexto do Android vivo (`GameMenu.keepAlive`).

### Let's Go, Eevee! (Let's Go X6 Native)

- **CPU, tempo de GPU e pipelines:** herdados do motor do Sword na versão df9f748 (build-11 do Sword). São núcleos fortes, sem eco, barreiras estreitas, 3 threads de pipeline, limite de 1600, camadas e CBFWD **só nas ops diretas**. O CBFWD nas listas gravadas veio depois, no build-21 do Sword, e ainda não está no Let's Go.
- **CPU (o gargalo deste jogo; a GPU fica em 5–11 ms):**
  - todas as threads do jogo nos núcleos A715, não só as "Job*". Fora de casa, de 4 para ~21 fps;
  - acordar as threads depois de soltar a trava global (`DM_SVC_WAKE=after`);
  - threads do jogo na sessão de desempenho do Android (ADPF);
  - espera ativa curta de 40 µs antes de dormir nas travas (`DM_SVC_SPIN_US=40`). Resultado: 27–28 fps;
  - preempção no mesmo núcleo (`core_preempt on`) contra o crash da escada.
- **Testado e revertido:** prioridade -10 na thread principal (inversão de prioridade) e envio em partes de 150.

**Gráficos corrigidos no app**
- Quarto preto, professor como bola azul e menu preto: o quirk `mali_lit_standin`, herdado do perfil do Shield, desenhava o alvo de iluminação R11G11B10F como RGBA16F no driver da Arm. Foi tirado (`engine_quirks none`).
- 23 shaders criados pelo jogo em memória, que não estavam no pacote: capturados e traduzidos. Desenham a partir da abertura seguinte.

### Legends: Arceus (Arceus X6 Native)

- **CPU:** threads fora dos A510 (o relatório mostrava núcleos 0-3 + 7 a 1,3–1,9 GHz), núcleo com clock ilegível conta como ligado, sem eco.
- **Tempo de GPU:**
  - barreiras estreitas;
  - CBFWD, inclusive nas listas gravadas. Em Jubilife, só ~14 ms dos 30–40 de GPU eram dentro dos passes;
  - envio do quadro em partes de 150 desenhos (`DM_GR_SPLIT=150`, vindo do Scarlet).
- **Imagem:** resolução 3D travada em 100 %. O controle automático do jogo borrava a imagem para ganhar 1–2 fps, e o usuário preferiu nitidez (`DM_ARC_HOLD_SCALE=0` volta).
- **Menu:** Avançado → "Ajustes do Mali" (Envio à GPU, Medir GPU por etapa).
- **Lição anterior do Arceus que vale para os outros:** cubo de reflexo atrasado deixa riscos ciano nas bordas das rochas. É por isso que o rodízio de cubos não é padrão.

### Ainda não aplicado em todos
| Correção | Sword | Scarlet | Let's Go | Arceus |
|---|---|---|---|---|
| Núcleos fortes, sem eco, barreiras estreitas | ✅ | ✅ | ✅ | ✅ |
| 3 threads de pipeline e limite de 1600 | ✅ | ✅ | ✅ | não registrado nos commits |
| Cubos em camadas (`DM_GR_LAYERED`) | ✅ | ✅ | ✅ | não registrado nos commits |
| CBFWD nas listas gravadas | ✅ | não registrado nos commits | ❌ (motor anterior ao build-21) | ✅ |
| Envio em partes (`DM_GR_SPLIT`) | não testado | ✅ | testado e revertido | ✅ |
| Correção de NaN (`nanfix,nantex`) | não precisou | ✅ | não testado | não testado |
| 32 bits no driver da Arm e Steady picture | ✅ | ✅ (Steady trocado por SGSR) | herdado | herdado do upstream |

---

## 1. Galar X6 Native (Sword / Shield): `x6-native`

### Antes do fork
- Engenharia reversa do APK do Galar Native para entender a lentidão na Mali.
- Testes do usuário com o driver nativo (~23 fps, chamas brancas e piscadas) e com o PanVK (mais lento).

### Linha do tempo

| Data | Commit | Ação |
|---|---|---|
| 12-18 | e065bf2 | **Criação do fork "X6 Native"**: Galar Native 1.1.16 ajustado para o POCO X6 Pro. Pacote e pasta próprios. Chamas brancas corrigidas (16 bits desligado no driver da Arm), Steady picture contra a piscada, 30 fps em Auto na Mali |
| 12-19 | 866ddc8 | Workflow publica cada build como release "latest" (achar o APK no celular) |
| 12-19 | 55e8ba9, 25c028d | Menu "Testes X6 Native (Mali)", com medição de GPU por passe e modo de render pass |
| 12-19 | cc03666 | Skills oficiais de Android do Google (android/skills) salvas em `.claude/skills` |
| 12-19 | 8a3e7cd, 660e880 | **CPU:** threads do quadro fora dos núcleos fracos e sem modo eco; núcleo forte com clock ilegível (0) conta como ligado. O `gr` caiu de ~34 para ~6–9 ms |
| 12-19 | 6eb49c1 | **Barreiras estreitas** entre passes de desenho (`DM_NR_NARROW_BARRIER`). GPU de ~42 para ~35 ms, 27–29 fps |
| 12-19 | bca5dbb | **Cena congelada resolvida:** 3 threads de pipeline e limite de 1600 pipelines |
| 12-19 | fe7ed45 | `docs/LICOES_MALI_RECOMPS.md`: as lições do Mali, para outras recomps |
| 12-19 | 7dd2e4b, dae86c2, 94ee522 | **Cubos de reflexo em passes com camadas** (`DM_GR_LAYERED` + `DM_GR_CBFWD`). build-10: 30 fps fora de casa |
| 12-19 | 548c891 | **build-11:** nome "Galar X6 Native", menu redesenhado (Início com presets, testes em Avançado), sem aviso de build não oficial, updater entende `build-N` |
| 12-19 | df9f748 | Notas de passagem (`CLAUDE.md`, `docs/ESTADO_ATUAL.md`). É esta a versão do motor que o Let's Go importou |
| 12-19 | f7d401f | **build-12:** desfazer calibração (o tier low gravado sem querer deixava a imagem serrilhada); "Calibrar" pede confirmação |
| 12-19 | 13c7afb | **build-13:** tier mid com as economias da low (sombras lowest, spawn 70 %) e suavização de bordas leve |
| 12-19 | 6b6ca12 | **build-14:** suavização de bordas sai do padrão (bugs na estação; a causa real era um shader que faltava, já convertido) |
| 12-19 | a68bc47, 3486b84 | **build-15/16:** medição de GPU por passe consertada (lê par a par) e ampliada (512 passes, grupos por tipo, tempo entre passes) |
| 12-19 | dbfa4db | **build-17:** cubos redesenhados em rodízio (`DM_GR_PROBE_EVERY=4`) |
| 12-19 | 2e9c6ed | **build-18:** rodízio desligado: os passes caíram de 265 para 103, mas a GPU subiu de 46 para 55 ms |
| 12-19 | 9050444, 37d7f24 | **build-19/20:** medição de dispatches, barreiras completas e cópias. Wild Area: ~540 barreiras e ~220 cópias por quadro |
| 12-19 | 549a01b, 1540ee2, 9a23efb | **build-21:** CBFWD também nas cópias das listas de comandos gravadas (`GRC_COPY_BUFFER`). **30 fps na Wild Area** |
| 12-20 | 0996fe7 | **build-22:** interface nova com identidade própria (grafite e ciano, marca X6, capa e Jogar primeiro, presets na tela inicial, 7 abas). Marca do upstream (SimipoB, "Buy me a coffee", repositórios padrão) fora do app |
| 12-20 | 4925d5a | Android Squad: skill, 10 skills de papel e o agente android-auditor |
| 12-23 | 12335d9 | `docs/GALAR_X6_NATIVE_SISTEMA_COMPLETO.md`: o sistema inteiro numa página, para importar em outra conversa |

**Pendências:**
- Play Protect: tirar `REQUEST_INSTALL_PACKAGES` e `MANAGE_EXTERNAL_STORAGE`, targetSdk 36, chave fixa.
- Relatório do build-21/22 com os números da Wild Area.
- 60 fps com geração de quadros, adiado pelo usuário.

---

## 2. Scarlet Native X6 Pro (Scarlet / Violet): `scarlet-native-x6-pro`

Neste repositório o push não dispara o build: ele é disparado à mão.

### Linha do tempo

| Data | Commit | Ação |
|---|---|---|
| 12-19 | 33d2d66 | **Criação:** Paldea Native 1.1.13 com as mudanças de Mali do X6 Native. Pacote `com.scarletx6.pokemonviolet`, pasta "Scarlet Native X6 Pro". build-1: imagem quadriculada, ~20 fps |
| 12-19 | 1c5ab57 | **build-2:** sem resolução automática abaixo da do jogo (720p continua 720p) |
| 12-19 | 3b05a58 | **build-4:** Steady picture desligado por padrão (SGSR no upscale de 720p para 1080p); medição por passe ligada nos testes |
| 12-19 | 57ac4d1 | **build-4:** menu redesenhado (Início com status do X6 e presets Desempenho / Equilibrado / Qualidade, testes em Avançado), sem aviso não oficial, updater `build-N` |
| 12-19 | 73d1256, d902e68 | **build-6:** tempo entre passes no relatório; escolha de texturas Comprimidas / Descomprimidas; presets devolvem o modo para Auto |
| 12-19 | c613959 | Notas de passagem para a conversa própria do Scarlet |
| 12-19 | 19d97b9, e809482 | **build-7:** linha de autodiagnóstico `[x6] diagnostico` no log, mais precisão e texturas reais |
| 12-19 | 6be7945 … 143ecac | Testes medidos sem ganho: texturas comprimidas, precisão mista, precisão 16 bits e render passes |
| 12-19 | 31decf4, 96f4967 | Clock da GPU (GED / devfreq) e vértices por passe no relatório |
| 12-19 | 02b06c6, 1553b20 | Passes só de profundidade com o vértice reduzido (`DM_NR_VDROP_NOFS`); crash do RenderThread do Android no GL da Mali registrado |
| 12-19 | d23d0a9 … 7a373c8 | **Engenharia reversa do LOD:** busca no main do jogo, exportação opcional do código, distâncias de LOD lidas e escaláveis (`DM_PAL_LOD`) |
| 12-20 | 7e0c015 … 6f4ada5 | LOD medido em 75 % e 50 %: não resolve (o custo é do terreno) |
| 12-20 | 26c9fab, 8058c2d | Vértices do passe mais pesado por shader; teste de grama mais fina |
| 12-20 | 78c6e36, b9e392f, c4f5eb7 | "Jogo adiantado à GPU" (`DM_NVN_SYNC_LAG`): testado, quebrou a imagem, removido e voltou com aviso para poder ser desligado |
| 12-20 | a583dd1 | Trabalho entre passes (compute, cópias, clears) medido como entradas próprias |
| 12-20 | 59cf5c5, 22def6f | **Quadro enviado à GPU em partes** (`DM_GR_SPLIT`, 150 draws): ~26–30 fps |
| 12-20 | abfc218, 9ee0d77, 8eff0fb, b0b1a05 | Medição por passe desligada por padrão; bisect dos defeitos de imagem com builds antigos |
| 12-20 | fea8e51, c81cefc | Menu fechando o app: janelas desenhadas por software, depois como PopupWindow (não resolveu) |
| 12-20 | ae09e74 | **Interface nova do Galar X6 Native** no Scarlet (grafite e ciano, marca X6, 7 abas, Jogar e presets na tela inicial) |
| 12-20 | d651161, 4ca71d2 | Correções de NaN no menu (`DM_NR_PROBE` nanfix / nantex / nanmark), com limite em ±65000. Pontos pretos no sol, nas ondas e na roupa |
| 12-20 | 1061520 | **Crash do menu resolvido:** janela de 1 pixel que mantém vivo o contexto GL do HWUI (`GameMenu.keepAlive`) |
| 12-20 | 2203f62 | **build-28:** correção de NaN ligada por padrão no MT6897 (roupa corrigida) |
| 12-20 | 89a7b59 … 3193cf0 | Medições do build-28: a área do inicial é pesada por si (GPU 35–46 ms); a escala 75 % tira ~7 ms dentro dos passes, mas não muda o quadro; `SYNC_LAG` reprovado de vez |
| 12-20 | 343ebe0 | Android Squad: skill, 10 skills de papel e o agente android-auditor |

**Pendências:**
- Ainda falta chegar a 30 fps estáveis na área do inicial. Seriam necessárias as duas coisas: menos GPU **e** sobreposição segura entre o jogo e a GPU.
- O sol ainda tem um ponto preto no centro.
- A capa não aparece na tela inicial: o Scarlet não tem `icon.jpg`.

---

## 3. Let's Go X6 Native (Let's Go, Eevee!): `letsgo-native-x6-pro`

Title ID `0100187003A36000`. O port anterior, da CowKillers, ficou no branch `cowkillers`. Os commits de outubro são desse port e não são nossos.

### Linha do tempo

| Data | Commit | Ação |
|---|---|---|
| 12-19 | b314fba, 45c3639, 01baffb | Importação do motor `dm` do x6-native (df9f748) e documentação do projeto |
| 12-19 | c037716, b8e7e72, eb7efac | **build-2:** build de medição; o setup extrai o dump e mede o jogo (build IDs, SDK 5.4, 1.335 shaders) |
| 12-19 | 5aa7bf9 | **build-3:** perfil do Let's Go 1.0.0 com os build IDs medidos. O jogo abriu e parou na tela do controle |
| 12-19 | b23dc67, 7f7aed5 | **build-4/5:** modo portátil e controle portátil conectado. Passou da tela do controle |
| 12-19 | c41d52d, 96800d2, 7409e71, a384b41 | **build-6 a 8:** crash no vídeo de abertura, resolvido encerrando os vídeos no primeiro pacote. **build-8 jogável** (12+ min sem crash) |
| 12-19 | 8d0d8b4 | **build-9:** sem o `mali_lit_standin` herdado do Shield: quarto, menu e professor com **gráficos certos** |
| 12-19 | d751cae | **build-10:** todas as threads do jogo nos núcleos fortes. Fora de casa, **de 4 para ~21 fps** |
| 12-19 | f6ba39a | **build-11:** perfil de espera da thread do jogo (medição) |
| 12-19 | ce05007 | **build-12:** acordar as threads depois de soltar a trava global das SVCs (`DM_SVC_WAKE=after`) |
| 12-19 | 6e1566c, 496850e | **build-13/14:** prioridade -10 na thread principal piorou para 2–4 fps (inversão de prioridade) e foi revertida |
| 12-19 | a5859c5 | **build-15:** threads do jogo na sessão de desempenho do Android (ADPF): ~24 fps |
| 12-19 | ddaa8be | **build-16:** espera ativa curta antes de dormir nas travas (`DM_SVC_SPIN_US=40`): **27–28 fps** |
| 12-19 | 9a419d7 | **build-17:** medição das esperas de GPU por tipo e chamador |
| 12-19 | 3bf79f0, dbc599f | **build-18/19:** envio em partes de 150 draws sem ganho e com crashes; voltou ao padrão do Shield |
| 12-19 | 63e6d1b | **build-20:** preempção no mesmo núcleo (`core_preempt on`) contra o crash ao descer a escada de casa |

**Pendências:**
- Confirmar se o build-20 acabou com o crash da escada.
- O próximo alvo de fps é o custo do replay (envio e apresentação, 15–19 ms por quadro).
- **Squad:** a conversa do Let's Go relatou que recebeu o Android Squad. Na `main` do GitHub, porém, ainda não existe `.claude/skills/android-squad`. Provavelmente ficou sem push; vale pedir à conversa do Let's Go para enviar.

---

## 4. Arceus X6 Native (Legends: Arceus): `arceus-x6-native`

Base na tag `v1.1.16` do upstream (cfaccea). O upstream foi descontinuado em 18/12/2026. O histórico do GitHub inclui todos os commits do upstream; os nossos são os 8 abaixo.

| Data | Commit | Ação |
|---|---|---|
| 12-20 | f1901db | **Criação:** base v1.1.16, Android Squad, `CLAUDE.md` e as lições do Mali |
| 12-20 | 9bade3d | CI no GitHub Actions (releases `build-<n>`, GAME=01001F5010DFA000) |
| 12-20 | 419e769 | **Mali:** threads do jogo fora dos núcleos fracos, sem eco, barreiras estreitas |
| 12-20 | 602db6c | Diagnóstico: GPU por passe ligada temporariamente (`DM_NR_PASSGPU=1`) |
| 12-20 | 64f0d02 | Resolução 3D travada em 100 % (sem os níveis automáticos do jogo) |
| 12-20 | c624608 | Cópias de buffer dentro do passe (`DM_GR_CBFWD`), inclusive nas listas gravadas: a correção do build-21 do Sword |
| 12-20 | 3faeae7 | Interface nova do X6 / Scarlet no Arceus |
| 12-21 | 721f7f1 | Quadro enviado à GPU em partes de 150 desenhos (`DM_GR_SPLIT`, vindo do Scarlet) |

Releases: tags `build-2` a `build-8`. O repositório não tem um `docs/ESTADO_ATUAL.md`; o estado fica na conversa do Arceus.

---

## 5. O que foi feito em todos

- **Mesma receita de Mali,** vinda das lições do Sword:
  - threads nos núcleos fortes, sem modo eco;
  - barreiras estreitas;
  - mais threads de pipeline;
  - passes em camadas e CBFWD;
  - 32 bits no driver da Arm;
  - medição por passe para diagnosticar.
- **Mesma interface:** identidade Galar X6 grafite e ciano (#0B0D11 / #4FD1FF, marca X6), 7 abas e presets. Sem aviso de build não oficial, e com o updater entendendo `build-N`. Está aplicada no Sword, no Scarlet e no Arceus.
- **Mesmo processo:**
  - `CLAUDE.md` e `docs/ESTADO_ATUAL.md` como passagem entre conversas;
  - uma mudança por build, sempre reversível pelo menu;
  - medição pelo relatório de depuração.
- **Android Squad** (skill, 10 papéis e o agente android-auditor): no Sword, no Scarlet e no Arceus. No Let's Go a conversa diz que recebeu, mas ainda não está no GitHub.
- **Uma conversa separada para cada jogo:** Galar, Scarlet, Let's Go e Arceus.
- **Regras comuns:**
  - nunca enviar arquivos do jogo, keys ou keystore;
  - o e-mail e os dados pessoais do usuário nunca vão para serviços externos;
  - pacote e pasta de cada app nunca mudam (o usuário perderia o setup e os saves).

## 6. Lições que valeram para mais de um jogo

| Lição | Onde apareceu |
|---|---|
| Clock ilegível no HyperOS fazia a engine tratar núcleo forte como desligado | Sword, Arceus |
| Tempo **entre** passes (barreiras completas) pesa mais que os passes | Sword, Scarlet |
| Uma otimização pode valer só num dos caminhos do mesmo comando (CBFWD nas listas gravadas) | Sword, Arceus |
| Baixar resolução, sombras ou LOD raramente muda o fps quando o gargalo é outro | Sword, Scarlet |
| Em jogo cheio de travas, o gargalo é a latência entre threads, não a CPU total | Let's Go |
| Subir a prioridade só da thread principal causa inversão de prioridade | Let's Go |
| Contexto GL do Android + Vulkan do jogo no driver r44p1: crash ao abrir o menu | Scarlet |
| NaN/infinito no HDR deixa pontos pretos; limitar em ±65000, não ±65504 | Scarlet |
| Quirk herdado de outro jogo pode quebrar a imagem (`mali_lit_standin`) | Let's Go |
