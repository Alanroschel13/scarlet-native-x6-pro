# Estado atual (2026-12-19)

## Linha do tempo
- **build-1:** o patch do X6 Native aplicado ao Paldea 1.1.13, com nome e pacote próprios (`com.scarletx6.pokemonviolet`, pasta "Scarlet Native X6 Pro").
  Resultado: imagem quadriculada, ~20 fps. O jogo ficava em 720p no modo portátil, com a resolução automática ainda reduzindo para 70 %.
- **build-2:** resolução automática desligada no Dimensity 8300 / 8350 (`android_main.c` quality_tier, `x6_nores`).
  Resultado: o usuário ainda achou a imagem ruim, a ~20–22 fps.
- **build-4:** o build-3 foi cancelado e entrou no 4.
  - "Steady picture" desligado por padrão (`nr_scale.c` / `nvn_vk.c` `steady_on`). Ele forçava o upscaler sharp; agora é SGSR no upscale de 720p para 1080p.
  - DM_NR_PASSGPU=1 por padrão no MT6897 (medição de GPU por passe).
  - Menu redesenhado:
    - Abas novas: Início / Imagem / Desempenho / … / Avançado / Sobre.
    - O Início tem o cartão "Otimizado para o POCO X6 Pro" e os presets Desempenho / Equilibrado / Qualidade (`GameMenu.java` PRESETS).
    - Testes, relatórios e Steady picture foram para Avançado.
  - Sem aviso de "build não oficial" (`BuildSigner.FORK`).
  - O updater entende `build-N` / `scarlet-x6-N` (`AppUpdater.FORK_VER`).
- **build-6:** o build-5 foi cancelado e entrou no 6.
  - O relatório de passes mostra o tempo **entre** os passes (`nr_core.c` pass_time, `gap`).
  - Avançado → Texturas ganhou Comprimidas / Descomprimidas.
  - Os presets devolvem DM_DISPLAY_MODE para Auto.

- **build-7:** diagnóstico automático no log, pelo checklist das lições do Sword (`nr_core.c` x6_diag, depois de cada relatório de passes com DM_NR_PASSGPU=1).
  A linha `[x6] diagnostico:` traz o veredito (CPU em núcleo fraco / CPU / folga / GPU entre passes / GPU dentro dos passes), os núcleos, o gr, a GPU dentro e entre os passes, e as opções em uso (texturas, precisão, barreiras, camadas).
  Os dados vêm de `android_main.c` (`g_x6_little`, `g_x6_cores`, em pin_update) e de `gr_exec.c` (`g_x6_gr_ms`).

## Medições (relatórios do usuário, fora de casa)
- **Qualidade (modo TV, 1080p):** GPU ~53 ms, 13–15 fps. Imagem boa segundo o usuário.
- **Equilibrado / Desempenho (portátil, 720p + SGSR):** GPU ~38–45 ms, ~20–23 fps.
- **CPU:** jogo ~12 ms, gr ~8–10 ms. A CPU não é o gargalo; a GPU é.
- **Onde vai o tempo da GPU (build-6, Equilibrado):** ~30 ms nos passes + 6–9 ms entre eles.
  - O mais caro são passes de tela cheia de 1 desenho em meia resolução: 960x540 RGBA16F (formato 97), 960x540 B10G11R11 (122) e 480x270 R8 (9), de 2 a 7 ms cada.
  - Hipótese: esses shaders rodam em 32 bits no driver da Arm (DM_NR_FS_RELAXED=0 em Auto, por causa das chamas brancas no Galar).
- **Já existe e está ligado:** render area pelo que se desenha (DM_GR_AREA), store NONE e hoist de dispatches. Reduzir resolução quase não ajuda no Mali.
- **Texturas:** no G615 com driver antes de r49, o BC é descomprimido para RGBA (Q_G615_SAFE, `nr_quirk.c` nr_quirk_g615), ~1 GB de imagens. O app usou até ~1 GB de swap.
  Essa regra veio do G615 **MC2** (#110). No MC6 o transcode para ETC2 / ASTC nunca foi testado.
- **Cuidado:** a numeração dos passes no modo por posição (DM_NR_PASSGPU=1) muda entre submissões, então a atribuição a um passe específico é aproximada.
  O modo por tipo (DM_NR_PASSGPU=2) agrupa por tamanho e formato e conta o tempo entre passes; o menu ainda não oferece "2".

- **Relatório base do build-7 (Auto, sem os testes A e B):**
  - Diagnóstico: CPU nos núcleos 4–7 e gr de 7–10 ms. A GPU fica DENTRO dos passes: 27–30 ms neles e 7–9 ms entre eles (~22 %).
  - Começou em 1080p (Auto = TV): quadro de 48–53 ms, ~19–20 fps. O "fps guard" passou para o portátil 720p: quadro de ~38 ms, ~26 fps.
  - Os mais caros em 1080p: passes só de profundidade em 1920x1080 (colour 0, depth 129), de 1–5 ms cada. Antes do passe 64x64 (formato 76) há 3,5–5,5 ms de trabalho entre passes (compute ou cópia): é o maior "entre" isolado.
  - Memória: ~2,7 GB residentes e ~700 MB em swap (texturas descomprimidas).
  - O build-7 mostrava "precisao 2", mas no driver da Arm é 32 bits. Já corrigido no código, para o próximo build.

- **Teste A no build-7 (texturas Comprimidas, DM_VK_BC_TRANSCODE=on, Equilibrado):**
  - Iniciou sem fechar ("BC transcoded to ETC2 / ASTC on upload"). Falta o usuário dizer se viu alguma textura errada.
  - Memória: 1,5–1,7 GB residentes, contra 2,6–2,7 GB na base. Mas o swap subiu para ~1,2 GB (na base, ~0,7 GB). Somando os dois, ~0,6 GB a menos.
  - GPU igual à base: ~29 ms nos passes, 8–9 ms entre eles, quadro de 46–48 ms (~21 fps). A banda de textura não é o gargalo.
  - Os passes aparecem como 1920x1080 com saída em 1280x720 (WindowCrop + SGSR): o jogo desenha numa área menor de alvos de 1080p, então o tamanho no relatório não é a área pintada.

- **Teste B no build-7 (precisão Misto, DM_NR_FS_RELAXED=1, texturas Auto, Equilibrado):**
  - "RelaxedPrecision level 1" confirmado no log. GPU igual à base: ~29 ms nos passes, ~8 entre eles, quadro de 46–47 ms. Execução curta: só 2 relatórios em jogo.
  - **Conclusão dos testes A e B:** nem a banda de textura nem a precisão em nível 1 mexem nos ~29 ms. Os próximos candidatos (já existem no menu, sem build novo):
    - precisão **16 bits** (nível 2), só para medir: risco de chamas brancas;
    - Modo de passes → **Render passes** (DM_NR_RENDERPASS=1).
  - Os passes só de profundidade (colour 0, depth 129, até ~430 draws, 1–5,7 ms) parecem limitados pelos vértices/tiler, não pelos pixels.

- **Precisão 16 bits no build-7 (DM_NR_FS_RELAXED=2, só para medir):** GPU igual, 28–31 ms nos passes e quadro de 48–50 ms.
  - **O cálculo dos fragment shaders não é o gargalo.** Precisão fica em Auto (32 bits).
  - Nos passes só de profundidade, o tempo acompanha o número de draws (429 draws: 5,7 ms; 222 draws: 1,0 ms). Aponta para vértices/tiler, ou para a área desenhada.
  - Próximos testes, pelo menu: Modo de passes → Render passes; preset Desempenho (uma cascata de sombra a menos).

- **Render passes no build-7 (DM_NR_RENDERPASS=1):** GPU igual, 24–31 ms nos passes e quadro de 42–49 ms (no fim, 26 ms e 42–45 ms, provavelmente por outro ponto da câmera). Sem ganho: o modo de passes volta para Auto.
  - Já foram descartados: texturas (A), precisão Misto (B), 16 bits e render passes. Falta testar o corte de geometria (preset Desempenho).

- **Preset Desempenho no build-7 (gráficos low, 1 cascata de sombra):** sem ganho, 25–33 ms nos passes e quadro de 45–54 ms (o fim, mais pesado, parece outro ponto).
  - Em **todos** os relatórios, fora de casa, a resolução dinâmica do próprio jogo (`hle_resscale.c`, "paldea dynres") fica no degrau 4 de 4, o mais baixo. A resolução já está no mínimo do jogo. A "GPU ratio" que o jogo lê é sempre 0.000.
  - Nenhum corte mexe nos ~29 ms (texturas, precisão, 16 bits, render passes, sombras, gráficos low). **Suspeita nova: a GPU presa num clock baixo** (HyperOS / GED). O próximo build registra o clock.
- **build-8:** a linha `[x6] clock da GPU:` sai junto com o diagnóstico, com os arquivos de clock e uso da GPU da MediaTek que o app consiga ler (GED, devfreq, gpufreqv2). Mostra "?" se nenhum for legível.

- **Relatório do build-8 (Equilibrado):** o clock da GPU não pode ser lido (nenhum arquivo legível pelo app: "?").
  - **Observação do usuário:** de frente para a praia dá 30 fps; virado para o penhasco/montanha cai para 20 fps.
  - O log confirma. Praia: 22 ms nos passes. Penhasco: 34 ms. A diferença (~12 ms) está quase toda nos passes de 1920x1080 só de profundidade (colour 0, depth 129), os 13/14/15: 3,8 ms na praia e 12,5 ms no penhasco.
  - O passe 14 tem 488 draws na praia (1,1 ms) e 443 no penhasco (7,3 ms). **O custo não segue o número de draws**: segue o que está perto da câmera (triângulos do LOD alto, ou fragmentos com discard ou escrita de profundidade).
- **build-9:** o relatório de passes mostra os vértices de cada passe (milhares, média por submissão; desenhos indiretos marcados à parte). Serve para separar geometria de pixels nos passes de profundidade.

- **Relatório do build-9 (praia contra penhasco), resultado claro: é GEOMETRIA.**
  - Praia: 22,8 ms nos passes. Penhasco: 37,7 ms.
  - Passe 14 (1920x1080 só profundidade): na praia 187 mil vértices e 1,26 ms; no penhasco **962 mil vértices e 7,21 ms**.
  - Passes 13+14+15: 426 mil contra 1,8 milhão de vértices, 3,1 contra 13 ms (~7 ms por milhão de vértices, sem contar os desenhos indiretos).
  - De perto, o jogo usa o LOD alto do penhasco. O Mali paga pelos vértices e pelo tiler, não pelos pixels: por isso precisão, texturas e sombras não mudaram nada.
- **build-10:** pipelines sem fragment shader (passes só de profundidade) usam uma variante do shader de vértice que calcula só a posição (`nr_shader.c`, DM_NR_VDROP_NOFS, ligado por padrão; o menu Avançado → "Passes de profundidade" volta para "Como antes").
  - A imagem não pode mudar: nada lê essas saídas. O log mostra quantos pipelines foram feitos assim.
  - Se os passes de profundidade não tiverem fragment shader, o ganho aparece no passe 14 do penhasco. Se tiverem (alpha test), a contagem fica em 0 e é preciso outro caminho.
  - Não há opção de LOD do Paldea no motor (só DM_PAL_CASCADES e DM_PAL_DYNRES_*). Cortar LOD exigiria engenharia reversa do jogo.

- **Fechamento no build-10 (20:05, debug report do usuário):** SIGSEGV em `libGLES_mali.so+0xa177bc`, na thread **"RenderThread"** do Android: o desenho em OpenGL da interface (o menu), logo depois de "menu: opened (settings)", aos 401 s.
  - Não foi no Vulkan do jogo nem na mudança do build-10. Foi a primeira falha desse tipo nos relatórios; memória normal (2,1 GB residentes, 1,1 GB em swap, 2,3 GB livres no celular).
  - Se repetir ao abrir o menu, uma ideia é pausar as submissões do jogo enquanto o menu abre.
- **A otimização do build-10 não pegou:** a linha "pipelines with no fragment stage" não apareceu. Os passes de profundidade do Scarlet têm fragment shader (provavelmente alpha test), e o vdrop normal já corta as saídas que esse shader não lê. Não há outro corte barato no motor: o custo é a posição de ~1,8 milhão de vértices do LOD alto.
  - Caminho que sobra: achar no jogo a distância / viés de LOD (engenharia reversa do main do Scarlet 4.0.0, como foi feito para "paldea dynres" em `hle_resscale.c`).

- **build-11: engenharia reversa do LOD a partir do log** (`loader.c` pal_lodscan, DM_PAL_LODSCAN=0 desliga; não altera nada no jogo).
  - O container não tem o executável do Scarlet. Ao carregar o main 4.0.0, o app procura nos dados somente leitura as strings que nomeiam um LOD ("LOD", "Lod", "lod" fora de palavras) e o código que pega o endereço de cada uma (ADRP + ADD).
  - Para a primeira referência de cada string, registra também 32 palavras de instrução em hex, para desmontar aqui com `llvm-objdump` (aarch64).
  - Linhas `[lodscan]` no log.txt. Próximo passo: escolher o candidato (viés / distância / escala de LOD) e testar um patch com verificação das palavras originais, como em pal_quality.

- **Resultado do lodscan (build-11, main 421c5411):** 20 strings, 8 com referência no código. Nenhuma é um ajuste numérico de LOD de malha:
  - "LodQuery", "LodTarget", "LodQueryAndTarget" (+2d9b9xx..2d9bbxx): nomes de bits (17, 18, 21) registrados num laço de 31 flags. Parecem categorias de consulta (física / IA), não o render.
  - "LOD" (+262d598), "CLODEntity" (+1164138), "CLOD Child" (+20c0914): estruturas de reflexão (hash de 64 bits + ponteiro do nome + tamanho), registro de tipos/propriedades.
  - "lodTypeToVariant" (+31abab8), "lodComp" (+110f634): busca por nome e registro de componente.
  - Os nomes de malha do Trinity (trmdl "lods") ficam nos arquivos do jogo, não no código. Janelas de 32 instruções não bastam: o próximo passo útil é ter o main inteiro para análise (exportado pelo app do próprio aparelho do usuário, sem ir para o repositório).

- **build-12: exportação do código do jogo** (`loader.c` pal_dumpmain, DM_PAL_DUMPMAIN=1; menu Avançado → "Exportar código do jogo", desligado por padrão).
  - Na abertura do jogo, antes de qualquer patch, grava main+0 até data_off (código e dados somente leitura) em gzip em `Download/ScarletNativeX6Pro-main-421c5411.bin.gz`. Só grava se o arquivo ainda não existir.
  - É a cópia do jogo do próprio usuário, só para a análise do LOD: **nunca entra no repositório**. Na análise, ficar no scratchpad da sessão.

- **LOD achado no main 421c5411 (análise do código exportado, que ficou só no scratchpad da sessão):**
  - Função em main+0xb87474 (perto da string `model_lod_descriptor_factory.cpp`). Pega a distância da câmera até o modelo, menos o raio, e compara com três distâncias: LOD0/1/2, senão LOD3.
  - Cada distância é uma linha de 3 floats em `[settings+0x90 + 12*idx]`, multiplicada pela escala do próprio modelo. O índice da linha é um int em `[settings+0xc0]` (linhas 0–3).
  - `settings = [[[[main+0x46d4e00]] + 0x38] + 0x50]`. Os modos do descritor (<2, ==3) usam todos essa mesma tabela.
  - Outras pistas: "Model/ForceLod" (comando de depuração registrado em +0x11b8fd8), "trinity_ModelLodSetting", "DistanceCulling".
- **build-13:** `hle_resscale.c` pal_lod_tick lê a linha ativa a cada 30 apresentações e registra "paldea LOD: ..." no log. Com DM_PAL_LOD=0.3–1 (menu Avançado → "Distância de detalhe (LOD)": Jogo / 75% / 50%), escala a linha ativa.
  - A escala é refeita quando o jogo grava os próprios valores de volta, e a mesma linha nunca é escalada duas vezes.

- **build-13, relatório com LOD em Jogo:** a leitura funciona. A tabela em settings+0x90 tem **1.0 em todas as linhas**, então são **multiplicadores** por linha (o índice muda durante o jogo: 0 → 1 → 3), não as distâncias.
  - A distância-limite é multiplicador × distância do modelo (x23: a do próprio modelo ou a padrão em [main+0x46dd570]).
  - Escalar a linha ativa (DM_PAL_LOD) continua reduzindo todos os limites na mesma proporção. Penhasco com Jogo: 32,4 ms nos passes.

- **build-13, LOD em 75% (penhasco):** aplicado ("x 0.75" nas linhas 0 e 3). Passes de profundidade 13+14+15: 1,99 → 1,75 milhão de vértices e 11,8 → 10,6 ms. Total nos passes: 32,4 → 30,8 ms. O quadro continua em ~49 ms.
  - Ganho real, mas pequeno: o penhasco está tão perto que segue em LOD0. Falta testar 50%.

- **build-13, LOD em 50% (penhasco):** aplicado nas linhas 0 e 3 ("x 0.50"), mas no penhasco os passes de profundidade continuam com ~1,87 milhão de vértices (passe 14: 1,03 milhão, 6,2 ms) e 30,1 ms nos passes. **Igual a 100% e 75%.**
  - O penhasco não passa por esse LOD de modelos: é provável que seja **terreno** (sistema próprio: strings "TerrainDetail*") ou um modelo sem níveis. A diferença vista em 75% estava dentro da variação.
  - Recomendação: deixar a Distância de detalhe em "Jogo". Próximo alvo possível: o LOD do terreno, analisando de novo o main exportado (ainda no scratchpad desta sessão; numa sessão nova, seria preciso exportar outra vez).

- **build-14 (investigação do terreno):** com DM_NR_PASSGPU ligado, a cada ~10 s o log mostra o passe com mais vértices e os 8 vertex shaders que mais desenham nele (`[x6] heaviest pass`, `gr_vk.c` pk_pass_end).
  - Para cada um: draws, vértices, máximo de instâncias, primitiva, e se tem tesselação ou geometry shader. Serve para separar terreno (patches instanciados ou tesselados), rochas e grama.
  - Strings de terreno no main: "terrainGridSize" e "terrainMaxUpdateCount" (lidos de flatbuffer em +0x151007c / +0x15103b4), "tesselationFactor", "desiredTrisPerChunk", "terrain_depth.trsha", "SetupTerrain", "trinity_TerrainStreamingSetting".

- **Relatório do build-14 (penhasco, LOD em Jogo):** passe mais pesado 1920x1080 só profundidade, 1179 mil vértices. Por vertex shader:
  - `42ddb4d48a0bff6b`: **551 mil em 101 draws sem instâncias** (malhas grandes: terreno em pedaços ou rochas).
  - `ee1719e0a5e3842e`: **326 mil em 15 draws com até 1287 instâncias** (grama / "detail instances").
  - `3ddeb0a2` 64 mil (até 34 instâncias); os demais, 23–57 mil cada. Nenhum com tesselação.
  - No main, as distâncias de grama e árvores são parâmetros de ambiente: GrassNearBegin/End, TreeNear/Far ↔ DetailInstanceFade* / WorldInstanceFade* (+0x162a18c..; +0x202b1xx).
- **build-15:**
  - Opção Avançado → "Grama e folhagem" (DM_X6_INST_THIN 0.75 / 0.5): draws com 256 instâncias ou mais desenham só essa fração delas, em todos os passes (`gr_vk.c`).
  - O relatório agora diz quantas texturas o vertex shader lê (terreno por heightmap lê textura no vértice).

- **build-15, grama em 50% (penhasco):** vértices da grama 326 → 158 mil, mas passes 31,4 → 30,2 ms. A grama custa pouco; o vertex shader principal (`42ddb4d4`, 569 mil vértices) **não lê textura**, então são malhas (rochas/penhasco) sem LOD, não terreno por heightmap. Grama volta para "Jogo".
  - O quadro (~49–53 ms) é maior que a GPU nos passes + entre eles (~39 ms). Os longframes mostram "image acquire" de ~35 ms ou "GPU sync" de ~37 ms: o jogo, o replay e a GPU se revezam, e a GPU fica ociosa entre os quadros.
- **build-16:** menu Avançado → "Jogo adiantado à GPU" (DM_NVN_SYNC_LAG=1, `nvn_frame.c`): a espera do jogo pela fence termina 1 submissão antes, para ele montar o próximo quadro enquanto a GPU desenha.
  - Já era padrão no S25+ (Paldea, top), com a nota "batalhas não conferidas". No X6 (mid) estava desligado. É experimento: pode dar defeito se o jogo reescrever memória que a GPU ainda lê.

- **build-16, "Jogo adiantado à GPU" (DM_NVN_SYNC_LAG=1) no X6 Pro: REPROVADO.** Muitos defeitos gráficos (relato do usuário) e quadro **pior**: p50 de 43 → 94 ms, com "NVN submit+present" de 21–44 ms.
  - A opção saiu do menu (fica para o próximo build). Não ligar no MT6897.

- **Mudança de foco (pergunta do usuário): por que quase tudo fica em 21–23 fps.** O jogo apresenta com intervalo 2 numa base de 60 Hz, então cada quadro sai em 33,3 ms ou 50 ms, sem meio-termo.
  - De frente para o mar a GPU cabe (~32 ms) e dá 30 fps. Na maioria das cenas ela passa **3 a 7 ms** do limite (~36–40 ms), e o quadro cai para 50 ms.
  - **Alvo: tirar ~5 ms do trabalho comum a todas as cenas.** Candidato nº 1: o bloco fixo de 3,5–5,7 ms entre passes, sempre antes do passe 64x64 formato 76, presente em todos os relatórios.
  - Alternativa estudada para depois: apresentar em 120 Hz (38 ms → 41,7 ms em vez de 50).
- **build-17:** o relatório de passes também mede o trabalho entre passes, como entradas `op` (`gr_vk.c` x6_op_begin, `nr_core.c` nr_op_ts_begin): dispatch de compute (8 dígitos do shader e grupos), cópia de buffer, buffer↔textura, cópia de textura, limpeza de textura.
  - Até 512 entradas por submissão (eram 256); a lista do relatório mostra os 20 mais caros.

- **Erro meu no build-17:** tirei "Jogo adiantado à GPU" do menu, mas o DM_NVN_SYNC_LAG=1 ficou gravado no env.txt do usuário, sem como desligar. O relatório do build-17 rodou com ele ligado.
  - Resultado nesse lugar comum: quadro p50 **35,4–35,6 ms (~28 fps)**, contra 46–50 ms sem ele, com defeitos piscando e pele/roupa do personagem erradas. No primeiro teste (build-16, penhasco, grama em 50%) tinha dado 94 ms.
  - Conclusão: a sobreposição jogo/GPU vale ~10 ms por quadro. Os defeitos devem vir de memória que o jogo reescreve enquanto a GPU ainda lê. Hipótese: dados uniformes (matrizes de skinning). A cópia de uniformes no momento da gravação (DM_VK_UBO_SNAPSHOT=1, já no menu: "Copy the game's uniform data" → On) deve proteger isso.
  - Os ~4,3 ms antes do passe 4 **não** são compute, cópia nem limpeza: nenhuma entrada `op` entre o passe 3 e o 4. Hipótese: GPU ociosa esperando a próxima parte da submissão, o mesmo revezamento que o SYNC_LAG corta.
- **build-18:** "Jogo adiantado à GPU" de volta ao menu, com aviso, para dar para desligar.

- **Relatório seguinte (prints com o sol preto e a camisa com ruído colorido):** o log.txt é **o mesmo** do relatório anterior: o jogo não rodou de novo depois da troca. O settings.txt não tem DM_VK_UBO_SNAPSHOT, então a cópia de uniformes não chegou a ser ligada.
  - O sol preto e a textura da roupa com ruído parecem leitura de resultado da GPU antes da hora (exposição / visibilidade do sol, textura gerada na GPU). A cópia de uniformes pode não resolver isso. Se não resolver, o SYNC_LAG só serve com uma espera seletiva (adiantar só as esperas que não são leitura de volta), o que exige mais investigação.

- **build-18, SYNC_LAG=1 + cópia de uniformes (DM_VK_UBO_SNAPSHOT=1):** a cópia ficou ativa ("uniform buffers: copied when their draw is recorded"), mas o gr subiu para **~31–33 ms por submissão** (era ~6). Quadro p50 36–42 ms, p95 68–77 ms. A CPU virou o gargalo: a combinação não serve.
  - De novo um SIGSEGV na **RenderThread** (`libGLES_mali.so+0xa177bc`, via `egl_color_buffer_wrap_external_planar`): segunda vez, ao abrir o menu durante o jogo. É o OpenGL da interface do Android importando um buffer de imagem, não o Vulkan do jogo. Investigar à parte (o menu pode estar usando uma imagem do jogo de fundo).
  - Situação do SYNC_LAG: ~10 ms de ganho real, mas sozinho deixa defeitos (roupa com ruído, sol preto). Com cópia de uniformes, fica lento demais. Caminho restante: espera seletiva.

- **Defeitos continuam só com SYNC_LAG=1** (relato do usuário; cópia de uniformes desligada). Não são uniformes: provavelmente buffers e texturas que o jogo reescreve nos pools mapeados enquanto a GPU ainda lê, ou leitura de volta. **SYNC_LAG fica em Auto.**
- **build-19: envio do quadro em partes no caminho gr** (`gr_vk.c`, DM_GR_SPLIT=<draws>; padrão 150 no MT6897 em `android_main.c`; menu Avançado → "Envio à GPU": Auto / Inteiro / Partes menores = 60).
  - No fim de um passe, a cada N draws, chama `nr_sub_split()`: mesma submissão e mesma ordem, só enviado antes. Assim a GPU começa enquanto o gr traduz o resto.
  - O caminho nativo já fazia isso (DM_NR_SPLIT=100), o gr não. É seguro, ao contrário do SYNC_LAG. O ganho esperado vai até o tempo de tradução do gr (~5–6 ms por quadro).

- **build-19, relatório com tudo em Auto (DM_GR_SPLIT=150 pelo perfil, sem SYNC_LAG):** quadro p50 **33–38 ms (~26–30 fps)**, contra 46–50 ms antes. Mas **os defeitos continuam**: roupa com ruído colorido e sol preto (print do usuário).
  - Sem SYNC_LAG no settings, o envio em partes é o suspeito. O cache de texturas em disco foi descartado (0 acertos).
  - Hipótese: o jogo grava dados do quadro (paleta de ossos, textura da roupa, visibilidade do sol) depois de enviar e antes do fence. Adiantar o início da GPU, por SYNC_LAG ou por partes, faz ela ler antes da escrita.
  - Próximo passo: confirmar com Envio à GPU → Inteiro (os defeitos devem sumir e o fps voltar).

- **build-19 com Envio à GPU → Inteiro (DM_GR_SPLIT=0):** quadro p50 41–44 ms (o fps voltou ao de antes). O usuário não disse se os defeitos sumiram.
  - **Terceiro fechamento ao abrir o menu** (builds 10, 18 e 19): SIGSEGV na RenderThread em `libGLES_mali.so+0xa177bc`, logo depois de "menu: opened".
  - O endereço lido fica sempre em `[anon:scudo:primary_reserve]` (0x74f78xxxxx), um ponteiro inválido dentro do driver OpenGL da Arm, ao desenhar o Dialog do menu (HWUI).
  - Não é o Vulkan do jogo. Ideias: pausar as submissões do jogo enquanto o menu abre; abrir o menu sem animação/dim; ver se acontece sem o overlay de desempenho.

- **Defeitos continuam com Envio Inteiro e sem SYNC_LAG** (relato do usuário). O usuário achava a medição desligada, mas "Auto" ligava DM_NR_PASSGPU=1 no MT6897: os relatórios de passes estavam no log.
  - Principal suspeito agora: a instrumentação dos builds 9/14/17, sobretudo os timestamps em volta de cópias, limpezas e dispatches (build-17). A roupa estava normal nos prints do build-8 e errada a partir do build-17.
- **build-20:** DM_NR_PASSGPU sai do perfil do MT6897 (Auto = desligado; menu "Medir GPU por etapa" → On para medir).
  - Teste: tudo em Auto, com envio em partes de 150. Se a roupa e o sol ficarem normais, a culpa era da medição e o envio em partes fica. Se não, testar Envio → Inteiro e depois comparar builds antigos.

- **build-20 com tudo em Auto (medição desligada, envio em partes 150):** ~29 fps, mas a **roupa e o sol continuam errados**. A medição não era a causa.
  - Comparando o início do log do build-8 com o do build-20: mesmas opções de perfil, a não ser DM_GR_SPLIT e o lodscan (só leitura). O build-8 rodou com a economia de bateria do sistema ligada.
  - Próximo passo: **bisseção instalando builds antigos por cima** (build-8, depois 12 e 16). Se o build-8 também mostrar a roupa errada agora, a causa está em estado salvo (caches, save, configurações), não no código.

- O Android recusa instalar o build-8 por cima do 20 (versionCode menor). Para a bisseção, o código de um build antigo é recompilado de um branch: **build-21 = código do build-8** (branch `bisect-build8`, commit 31decf4). O versionCode é o número do run, então sempre sobe.

- **build-21 (código do build-8): o defeito aparece também.** Nos prints do usuário, o mesmo build mostra a roupa normal num momento e com ruído em outro (quando a luz vem de trás / perto do sol), e o sol preto nos dois.
  - **Os defeitos não vêm das mudanças de desempenho** (SYNC_LAG, envio em partes, medição). São defeitos de renderização que já existiam e dependem da luz e do ângulo. Prints antigos só não pegavam o sol nem esse ângulo.
  - Hipótese: NaN / infinito / precisão no driver da Arm (brilho especular na roupa, centro do sol). Quirks a investigar: Q_NAN_MINMAX, Q_EXACT_MATH, Q_FLOAT_CONTROLS, `nr_shader.c`.
  - Consequência: o envio em partes (DM_GR_SPLIT=150, ~26–30 fps) **pode ficar ligado**.
- **Menu fechando o app (4 vezes, também no build-21):** o Dialog do menu era desenhado pelo OpenGL do Android (HWUI), e o driver GL da Arm caía em `libGLES_mali.so+0xa177bc`.
  - **build-22:** as janelas do menu (o Dialog principal e o teste de toque) são desenhadas por software (`GameMenu.java` softWindow: tira FLAG_HARDWARE_ACCELERATED antes do show(), views em LAYER_TYPE_SOFTWARE). A GameActivity já era hardwareAccelerated=false, e os PopupWindow (overlay de fps) herdam isso dela.

- **build-22 não resolveu o menu** (relato: fecha sempre que abre com o jogo rodando; na tela inicial funciona). Tirar FLAG_HARDWARE_ACCELERATED do Dialog não bastou.
- **build-23:** o menu e o teste de toque viram **PopupWindow, janela filha da janela do jogo** (como a linha de fps, que nunca fechou o app), no lugar de Dialog.
  - A GameActivity é hardwareAccelerated="false" e as janelas filhas herdam isso: o menu é desenhado pela CPU e não toca o driver GL.
  - Mantidos o escurecimento (fundo 0x73000000, toque fora fecha), o deslize e as teclas (remapKey no OnKeyListener da raiz).

- **build-24: interface nova do Galar X6 Native** (pedido do usuário; o projeto visual é o canvas "Galar X6 Native — nova interface", e o código veio do x6-native, commit 0996fe7 "the new interface"):
  - Visual grafite com um ciano só (BRAND/ON_BRAND) e a marca "X6". Menu com cabeçalho "Scarlet Native X6 Pro" + nome do jogo.
  - **Sete abas** (Início, Imagem, Desempenho, Controles, Saves, Extras, Sistema): Mods e Cheats dentro de Extras; Online, Avançado e Sobre dentro de Sistema.
  - Calibração pede confirmação e pode ser desfeita (cartão "Calibração ativa"). Botão de doação do autor original removido (créditos e licença ficam).
  - Tela inicial: barra com a marca e o build, capa do jogo larga, **Jogar logo abaixo**, predefinições de imagem e o cartão "Otimizado para POCO X6 Pro". Os 3 passos de instalação ficam recolhidos depois de instalado.
  - Mantidos do Scarlet: o menu como PopupWindow (correção do fechamento), as predefinições e opções do Scarlet, a cadeia de shaders e os plugins de mods.

- **build-24 no aparelho:** o menu **abriu com o jogo rodando e não fechou** (log: "menu: opened" aos 479 s e o jogo seguiu). O fechamento do log anterior era do build-22. A capa do jogo na tela inicial não aparece: o `icon.jpg` não existe no Scarlet (logcat: ENOENT), e fica só o fundo.
- **Pontos pretos:** além do centro do sol, também o brilho das ondas fica preto (print do usuário). São os pixels mais brilhantes, então é NaN/infinito no HDR. As regras de float do Switch já estão todas ligadas (mask 0xff, float controls 1).
  - O motor tem correção pronta só como teste: `DM_NR_PROBE` = nanfix (NaN escrito → 0, inf → ±65504), nantex (o mesmo em cada leitura de textura) e nanmark (marca em rosa). O comentário do motor cita "Scarlet's black grass blades by rocks".
- **build-25:** menu Avançado → "Pontos pretos (sol, ondas, roupa)": Off / Corrigir saídas / Corrigir saídas e texturas / Marcar (teste).

- **build-25, "Corrigir saídas e texturas" (DM_NR_PROBE=nanfix,nantex, mask 0x180):** aplicado (log), mas **não corrigiu** o sol nem a roupa, e a tela ficou muito bugada antes de a imagem do jogo entrar.
  - Já descartado: a decodificação de BC na GPU. O log diz "BC layer: off on Arm's own Mali driver: BC textures converted on the CPU".
  - Hipótese 1 (sol/ondas): valores acima de 65024 gravados num alvo B10G11R11 (formato 122) viram infinito no Mali, e o tonemap faz inf/inf = NaN → preto. A correção limitava a ±65504, que nesse formato ainda vira infinito.
  - Hipótese 2 (roupa com pontilhado que muda com o ângulo): pontilhado temporal ("pontos que piscam"). No Galar X6 Native isso foi corrigido com o **Steady picture**, que o Scarlet desligou no build-4.
- **build-26:** a correção de NaN limita a ±65000 (finito em todo formato float). Teste sugerido: "Pontos pretos" → Corrigir saídas e texturas, e Avançado → Steady picture → On.

- **build-26, relatório (Pontos pretos = saídas e texturas, Imagem estável = On):** **roupa corrigida** (print do usuário). O sol continua com um ponto preto, só menor. O Imagem estável segurou só ~0,15% da tela, então falta saber qual dos dois corrigiu a roupa.
  - Teste de isolamento pedido: Pontos pretos Off, Imagem estável Off, Upscaling = Sharp. Se a roupa continuar boa, a causa era o SGSR e o sharp vira padrão; se voltar a bugar, a causa era o NaN (limite 65000) e o nanfix vira padrão.
- **Menu fechando o jogo, causa encontrada (rep27):** a pilha do fechamento termina em `eglCreateContext` (libGLES_mali.so+0x9b30f0, chamado do libEGL na RenderThread).
  - O HWUI (o renderizador de janelas do Android) mantém um único contexto OpenGL para o app. Depois que a tela inicial some, ele o descarta; ao abrir o menu com o jogo rodando, precisa criar outro, e o driver r44p1 cai criando um contexto GL enquanto o Vulkan do jogo trabalha.
  - Por isso nem Dialog sem aceleração (build-22) nem PopupWindow (build-23 a 26) resolveram, e por isso o menu abria na tela inicial (o contexto ainda existia).
- **build-27:** `GameMenu.keepAlive()`: uma janela de 1 pixel, desenhada por hardware (FLAG_HARDWARE_ACCELERATED, não tocável e não focável), adicionada logo no começo do jogo e de novo em cada onResume. Ela segura o contexto do HWUI vivo, e o menu só desenha, sem criar contexto. O logcat mostra `[x6] janela viva`.
- **Teste de isolamento (relatório ainda do build-26: Escalonamento Nítido, Imagem estável Off, Pontos pretos Off):** a roupa voltou a bugar (print). Então quem corrigia era o nanfix/nantex com limite 65000, não a troca do SGSR. O sol continua com o centro preto. O menu abriu com o jogo rodando nessa sessão sem fechar (o crash-summary do relatório é o antigo, das 10:09).
- **build-28:** `DM_NR_PROBE=nanfix,nantex` padrão no MT6897/MT6896 (quality_tier). No menu, Pontos pretos passa a ter Auto (ligado) e Off (`off`).
- **build-28, relatório:** **menu corrigido**. A janela `x6-keep` foi criada e o menu abriu várias vezes com o jogo rodando, sem fechar. O padrão foi aplicado (`DM_NR_PROBE=nanfix,nantex`, mask 0x180).
  - Sessão longa (~10 min). O quadro começa em 33 ms (igual ao build-26) e piora sozinho: p50 33 → 43 → 51 → 63 ms. A GPU vai de 33 a 52 ms, com a mesma resolução (dynres travado no passo 4 de 4).
  - O headroom térmico fica entre 1,05 e 1,15 a sessão toda, igual às sessões curtas anteriores. Suspeitas: a GPU perdendo clock com o calor (o clock não é legível no aparelho) ou o lugar do mapa. Perguntei ao usuário.
- **build-28, teste com o celular frio, perto da cena do inicial:** headroom 0,85 a 0,95 (frio). O quadro sai ~33 ms só nos primeiros ~600 quadros (carregamento); depois fica em 44 ms com a GPU em 35–37 ms, e sobe devagar até 50 ms (GPU 41). Desenhos: ~1400 por quadro em 105 passes; o gr leva ~10 ms.
  - Conclusão: **é o lugar que é pesado, não o calor**. O calor soma alguns ms com o tempo, mas a cena já começa acima de 33 ms.
  - Próximo: relatório nessa cena com "Medir GPU por etapa" ligado, para ver quais passes custam mais.
- **build-28, medição por etapa na área do inicial (rep31):** GPU 46 ms medidos = 33,4 ms dentro de 153 passes + 12,8 ms entre eles; ~1300 draws; o gr leva 17 ms por envio.
  - Nenhum passe domina. Os maiores: 18 (profundidade 1080, 407 draws, 423k vértices) 2,85 ms; 15 (256x256) 2,2; 30 (tela cheia) 1,8; 17 1,6; 27 (960x540) 1,6; 20 1,1.
  - ~10 ms das pausas "antes" ficam nos passes 5, 6, 8 e 9 (1 draw cada). Nos relatórios sem envio em partes (rep10/15/19) essas pausas eram ~0, então é a GPU esperando a próxima parte do quadro, não trabalho real. Trabalho real da GPU: ~36 ms.
  - O diagnóstico aponta custo por pixel. Teste pedido: Desempenho → Escala de renderização 3D em 75 %, no mesmo lugar.
- **build-28, escala 3D 75 % (rep32, mesmo lugar):** os alvos de 1920x1080 viraram 1440x810. O tempo dentro dos passes caiu de 33,4 para 26,2 ms (−22 %), mas as pausas entre passes ficaram iguais (12,7 ms) e o quadro também (p50 44 ms, GPU 34).
  - Os quadros longos mostram "GPU sync" de 47–70 ms: o jogo espera a GPU terminar antes de montar o próximo quadro. Esse revezamento é o limite, e não os pixels. Resolução reprovada como solução (igual ao Sword).
  - Os defeitos atribuídos ao SYNC_LAG no build-16 eram os mesmos que depois apareceram no código do build-8 (o NaN, hoje corrigido por padrão). Reteste pedido: Jogo adiantado à GPU = 1, com o resto em Auto. Atenção: no build-16 o quadro piorou para 94 ms com "submit+present" de 21–44 ms, o que não tem a ver com NaN.
- **build-28, reteste do SYNC_LAG=1 (rep33), com o NaN corrigido: REPROVADO de vez.** Gráficos piscando e personagem incompleto (relato do usuário): defeitos reais do adiantamento, não o NaN. O jogo reescreve buffers que a GPU ainda está lendo.
  - Desempenho: o quadro fica praticamente igual à GPU (p50 34–45 ms, com a GPU em 34–46), sem fila no submit. Mesmo com jogo e GPU sobrepostos, a GPU sozinha leva 35–45 ms nessa área.
  - Conclusão para a área do inicial: chegar a 30 fps estáveis exige as duas coisas, menos trabalho de GPU (a escala 75 % tira ~7 ms) **e** sobreposição segura (espera seletiva, que precisaria saber quais buffers o jogo reescreve). É trabalho grande, sem garantia.
- **Reimportar o jogo:** o seletor de arquivos do HyperOS mostra a atualização (.nsp), mas não o .nup do usuário. O código que reconhece .nup (gameFileProblem, isNup, nup_read.py) e o seletor (`*/*`) estão iguais ao original.
  - O "Configurar de novo" só lembra arquivos lidos no lugar; o .nup tinha sido copiado para o app e apagado depois do setup.
  - **build-30:** botão "Procurar no celular (.nup, .nsp, .xci)" na tela inicial. O app varre o armazenamento compartilhado e os cartões (sem Android/ nem pastas ocultas, até 8 níveis) e lista os arquivos para marcar, sem passar pelo seletor.
  - **build-31:** o botão fechava o app (rep34: BadTokenException em showFound). A busca terminava depois que o Android tinha trocado a tela, e a lista era aberta na tela antiga.
  - **build-32:** a lista abre na tela que está na frente; sem tela na frente, fica guardada e abre no próximo onResume.

## Pendente (o usuário vai mandar)
Dois testes (no build-6 ou no build-7, que já escreve o diagnóstico), um de cada vez, em Equilibrado, no mesmo lugar fora de casa:
- **A:** Avançado → Texturas → **Comprimidas** (DM_VK_BC_TRANSCODE=on). Ver se fecha ao iniciar ou tem textura errada.
- **B:** Texturas em Auto e Avançado → Precisão dos shaders → **Misto** (DM_NR_FS_RELAXED=1). Ver se aparecem chamas ou brilhos brancos.

O que ajudar vira padrão no quality_tier do MT6897 (`android_main.c`, bloco do mt6897 / mt6896, sempre com `n < 24`).

## Adiado
60 fps / frame generation: o usuário pediu para focar nos testes primeiro.
