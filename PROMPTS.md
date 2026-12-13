# Prompts para o OpenCode (cole um por vez)

## 0 — Checagem (min 0–5)
Leia o AGENTS.md e olhe as imagens em ./referencias. Liste os Studios conectados pelo MCP,
confirme que consegue executar Luau e ler o console. Diga se você consegue VER as imagens.
Não construa nada ainda. Responda em até 5 linhas.

## 1 — Mapa base (min 5–15)
Etapa 1: crie o mapa em blocagem seguindo a seção "Mapa" do AGENTS.md: Terrain de areia e água,
limites, zonas, barco provisório em Parts, bunker provisório, SpawnLocation, FinishZone e iluminação.
Um único script de construção, sem detalhes ainda. Teste andar do barco ao bunker,
tire um screen_capture de cima, salve e pare.

## 2 — Assets (min 15–28)
Etapa 2: crie os assets conforme a seção "Assets" do AGENTS.md. Primeiro os de Parts,
depois os 4 de destaque (inicie as gerações e siga trabalhando enquanto esperam).
Substitua a blocagem e distribua clones nas 3 zonas com rotação variada, mantendo 3 caminhos.
Capture uma imagem por zona, corrija peças flutuando ou enterradas, salve e pare.

## 3 — Interface (min 28–36)
Etapa 3: crie a interface da seção "Interface" do AGENTS.md, ligada a atributos em
ReplicatedStorage (estado, tempo) que o servidor atualizará depois. Use valores de exemplo.
Teste em resolução de celular e de computador, corrija sobreposições, salve e pare.

## 4 — Jogo funcionando (min 36–48)
Etapa 4: implemente a seção "Gameplay": Config, RoundManager, Artillery, Data e a ligação
com a interface. No playtest use tempos curtos, verifique uma vitória e uma morte e
a reinicialização da rodada. Depois restaure os tempos, salve e pare.

## 5 — Deixar viciante (min 48–55)
Etapa 5: somente polimento: tremor de câmera e som de explosão (sons do Creator Store),
assobio antes da queda, ragdoll/lançamento engraçado ao morrer, confete ao vencer,
botão "Convidar amigos" (SocialService) e +50% de medalhas jogando com amigo.
Se algo travar por mais de 2 minutos, corte. Teste, salve e pare.

## 6 — Revisão final (min 55–60)
Faça um playtest completo. Corrija apenas erros do console e bugs que impedem jogar.
Não adicione nada. Salve e liste o que falta eu fazer manualmente para publicar.

## SE SOBRAR TEMPO — Holofote
Adicione holofotes nas torres varrendo a zona 3. Se o jogador for iluminado sem cobertura
entre ele e a torre (raycast), um bombardeio mira nele. Sacos de areia e ruínas protegem.

## SOCORRO — quando algo quebrar
Pare de adicionar coisas. Leia o console, diga a causa em 1 frase, corrija só isso e teste.
