# SOBREVIVA À PRAIA! — jogo Roblox (MVP em 1 hora)

## Conceito
Rodadas de 90 s. Os jogadores saem de um barco de desembarque e correm até o bunker
desviando de bombardeios. Sem armas, sem inimigos, sem sangue: é "batatinha frita 1,2,3"
misturado com obby, num cenário de soldadinhos de brinquedo. Ficção: nenhum país, data,
símbolo real ou cruz vermelha.

## Regras de trabalho
- Use o MCP do Roblox Studio. Alterações permanentes: datamodel Edit.
- Prazo curto: faça o simples que funciona. Não adicione nada fora deste documento.
- Ao fim de cada etapa: playtest, ler o console, corrigir erros, screen_capture,
  save_place, responder em no máximo 5 linhas e PARAR.
- Scripts idempotentes: rodar de novo não pode duplicar objetos (apague a pasta antes de recriar).
- Todas as peças do cenário com Anchored = true. Meta: menos de 3000 parts.

## Organização
- Workspace/Map: Sea, Beach, Obstacles, Bunker, Lobby
- ReplicatedStorage: Assets (modelos originais), Remotes, Config (ModuleScript)
- ServerScriptService: RoundManager, Artillery, Data
- StarterGui: HUD, Results
- Valores ajustáveis (tempos, raio, dano, textos) ficam só em Config.

## Mapa (studs; eixo Z = avanço, largura X de -100 a 100)
- Z < 0: mar (Terrain Water)
- Z = -40: barco de desembarque = lobby/spawn, rampa fechada entre rodadas
- Z 0–100: zona 1, ouriços antitanque e estacas, espaçados
- Z 100–220: zona 2, arame farpado, crateras, caixas, barris
- Z 220–340: zona 3, trincheiras, sacos de areia, ruínas, torres com holofote
- Z 340–420: bunker principal, portão e zona de chegada (FinishZone invisível)
- Paredes invisíveis nas laterais. Sempre deve haver ao menos 3 caminhos até o fim.
- Iluminação: fim de tarde, Atmosphere leve, ColorCorrection quente.

## Assets
As imagens em ./referencias são REFERÊNCIAS 2D, não modelos 3D.
1. Peças simples (caixas, estacas, sacos, cercas, passarela, placa, barris, ouriço,
   trincheira): construir com Parts via execute_luau, imitando cor e forma da imagem.
2. Peças de destaque (barco, bunker principal, torre, holofote): store_image +
   generate_procedural_model. O barco precisa ter rampa separada e animável.
3. Se uma geração falhar ou passar de 3 minutos, faça com Parts e siga em frente.
4. Cada asset é criado UMA vez em ReplicatedStorage/Assets e depois clonado.

## Gameplay
- Ciclo: Intermissão 15 s → rampa abre → Corrida 90 s → Resultado 8 s → repete.
- Artillery (no servidor): círculo vermelho no chão por 1,5 s, depois explosão.
  Quem está no raio (8 studs) morre e é lançado. Explosion só visual
  (BlastPressure = 0, DestroyJointRadiusPercent = 0); a morte é calculada pelo servidor.
  Frequência cresce ao longo da rodada. Metade mira perto de jogadores, metade é aleatória.
- Arame farpado reduz a velocidade.
- Quem morre volta ao barco e espera a próxima rodada.
- Chegou na FinishZone: +1 Vitória, medalhas (1º = 30, demais = 15).
- leaderstats: Vitórias e Medalhas. DataStore com pcall.
- Todo valor que dá recompensa é decidido no servidor.

## Interface (mobile primeiro; usar Scale, UIAspectRatioConstraint, safe area)
- Topo: status ("Desembarque em 12", "CORRA!") e cronômetro
- Lateral: barra vertical de progresso até o bunker, com marcador de cada jogador
- Canto: contador de Medalhas e Vitórias
- Aviso "CUIDADO!" quando houver círculo perto
- Tela de resultado: "VOCÊ SOBREVIVEU!" ou "VOCÊ CHEGOU A 67%", ranking top 3
- Estilo: verde oliva #4B5332, areia #D8B98A, branco, alerta #E5483B; fonte GothamBlack;
  cantos arredondados e contorno escuro.
