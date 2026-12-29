# Jogo do Rato — Base do projeto

**Versão 0.1 · 28 de dezembro de 2026 · Vinicius Oliveira**

“Jogo do Rato” é o nome de trabalho. Este documento reúne as decisões de criação e desenvolvimento para dar continuidade ao projeto em outros chats. Contém revelações da história.

## Como usar este arquivo em uma nova conversa

- Dê prioridade às decisões mais recentes de Vinicius. Em seguida, considere as ideias originais dele e as sugestões que ele aprovou explicitamente.
- Trate as seções 1 a 8 como base confirmada, respeitando as ressalvas indicadas. As caixas vazias da seção 9 representam questões em aberto.
- Apresente ideias novas como sugestões. Silêncio, exemplos de código e detalhes de artes conceituais não significam aprovação.
- Ao aprofundar um tema, preserve as demais decisões. Se uma proposta entrar em conflito com a base, indique qual decisão seria afetada.
- Quando Vinicius pedir uma atualização, registre a versão, a data e as mudanças aprovadas. Mantenha o que ainda estiver em aberto.

## 1. Visão do jogo

Um rato defende a fazenda da família durante um confisco militar. Depois de uma fuga frustrada, ele é separado dos familiares e coagido a trabalhar para uma força-tarefa. Quer libertá-los e acabar com a guerra. O jogador poderá cumprir a campanha inteira sem matar ninguém.

O jogo combina ação e aventura em pixel art 2D, câmera top-down tradicional, combate frequente e exploração de regiões revisitáveis. A vida cotidiana continua em meio à guerra. Há feiras, comerciantes, minijogos, moradores que precisam de ajuda e soldados por toda a cidade.

| Referência | O que interessa ao projeto |
|---|---|
| Dishonored | Missões com liberdade de abordagem, consequências das ações, caos e atmosfera sombria. A furtividade tem papel secundário no projeto. |
| Mina the Hollower | Ritmo e estilo do combate, proporções visuais e linguagem da pixel art. |
| Zootopia | Convivência de diferentes espécies de animais inteligentes em sociedade. |
| Brasil | Identidade cultural, arquitetura colonial e composição das cidades, sem compromisso com uma época histórica real. |

## 2. História e personagens

### O que realmente provocou a guerra

O único irmão do rei gato rouba o leite do rei, faz um queijo com ele e o entrega de presente ao governante dos ratos. Depois, come o próprio presente às escondidas. O governante rato acusa os gatos de roubarem seu queijo. O rei gato acredita que o governante rato roubou seu leite para produzir o queijo. As acusações levam os dois povos à guerra.

O irmão do rei gato espera ganhar poder com qualquer resultado. Se os ratos vencerem, ele pretende substituir o irmão derrotado no trono dos gatos, contando com o fato de ter presenteado o governante rato. Se os gatos vencerem, espera que o rei lhe entregue o território conquistado por ser seu único irmão. Esses são os cálculos do conspirador. O desfecho permanece aberto.

**A guerra tem motivação política.** O conspirador conhece o sobrenatural, mas o sobrenatural não causou o conflito. Também não está decidido quando o jogador descobrirá a verdade.

### O que o protagonista vive

1. **Fazenda.** Durante a guerra, o governo confisca propriedades rurais e esconde crimes da imprensa. Soldados chegam à propriedade da família. O protagonista pode matá-los ou incapacitá-los ao defender a casa.
2. **Fuga.** A família atravessa a zona rural em direção à ferrovia. Carisma e reputação podem ajudar o jogador a conseguir apoio dos moradores.
3. **Captura.** A tentativa de fuga fracassa. A família é capturada e o protagonista perde contato com os parentes.
4. **Recrutamento.** A habilidade demonstrada nos confrontos desperta interesse. A sobrevivência da família é usada para coagir o protagonista a servir em uma força-tarefa.
5. **Campanha.** Ele realiza missões em diferentes regiões, descobre o sobrenatural e busca libertar a família e encerrar a guerra. Os acontecimentos intermediários e o final ainda serão escritos.

### Núcleo familiar

O protagonista vive com a mãe, o pai doente, três irmãos trigêmeos e a avó materna, muito carismática. São sete integrantes contando o protagonista. Nomes, idades, origem do treinamento do protagonista e destino dos familiares continuam em aberto.

## 3. Sociedade, política e sobrenatural

- **Governo.** O território inicial é uma república industrial com governo unificado. Há soldados por toda a cidade. O título do governante rato aparece como rei ou general e ainda precisa ser conciliado com a república.
- **Tecnologia.** Na maior parte dos lugares, a infraestrutura chega a postes e esgoto. Nas regiões industriais, a tecnologia é muito mais avançada. Há ferrovias.
- **Comunicação.** Jornais e corvos-correio permitem que informações circulem.
- **Habitantes.** Várias espécies inteligentes convivem em condições gerais semelhantes.
- **Facções.** Haverá pelo menos quatro. Os ratos rebeldes querem derrubar o governante por preferirem queijo de ovelha ao queijo de vaca que ele aprecia. Morcegos vendem drogas pelas cidades. Os outros dois grupos ainda não foram criados.
- **Sobrenatural.** Sempre existiu. Para a maioria, aparece apenas em rumores e lendas. Entre os envolvidos na guerra, inicialmente só o irmão do rei gato conhece sua existência. O protagonista descobrirá esse universo depois.

## 4. Exploração e estrutura das missões

Cada missão acontece em um pequeno mundo aberto. O jogador pode voltar livremente depois de concluir o objetivo. Algumas áreas exigem habilidades ou equipamentos obtidos mais tarde, de modo que uma primeira visita não revela todo o conteúdo.

- O jogador viaja de barco, de trem e por portais escondidos.
- Há uma base central, uma toca e bases regionais. A relação entre a toca e a base central permanece aberta.
- O salvamento só ocorre na base central ou nas bases dos pequenos mundos.
- O personagem se move em oito direções, pula livremente e pode entrar em certas construções.
- Há ciclo de dia e noite, feiras, vários minijogos, NPCs com diálogos e missões secundárias para ajudar moradores.
- Mapa e minimapa são revelados pela exploração ou pela obtenção de um mapa da região. Há um registro de missões.

## 5. Combate, progressão e consequências

O combate em tempo real privilegia o corpo a corpo. Há armas a distância, furtividade, armas de neutralização não letal, esquiva rápida (dash), bloqueio e defesa no momento certo (parry). Os chefes terão formas e tamanhos variados, incluindo gigantes.

**Regra de uso de itens.** Somente um item é usado por vez. Habilidades sobrenaturais funcionam como armas equipáveis. O jogador pode alternar entre arma e magia, sem executar as duas simultaneamente. A magia terá participação menor no combate.

**Campanha sem mortes.** Deve ser possível terminar o jogo sem matar. Essa condição também precisa ser respeitada no confronto da fazenda e no desenho dos encontros obrigatórios com chefes. A solução de cada encontro está em aberto.

**Progressão.** Novas habilidades e equipamentos abrem caminhos. Aprimoramentos permitem diferentes combinações de equipamentos e estilos de jogo (builds).

**Consequências.** O sistema de caos será combinado com carma. As ações influenciarão as atitudes do protagonista e as reações do mundo. Carisma e reputação afetam interações, como os pedidos de ajuda durante a fuga. Ainda não há fórmula ou decisão de manter quatro atributos independentes.

## 6. Inventário, economia e interface

- A mochila tem capacidade limitada por espaços. Todos os itens ocupam o mesmo tamanho. Há consumíveis.
- O conceito visual do inventário inclui o protagonista em animação de repouso, grade de itens, ícones, mochila e espaços para as duas mãos. A disposição final deve respeitar o uso de um item por vez.
- Inimigos podem deixar dinheiro. Comerciantes praticam preços que variam conforme a região e as relações econômicas.
- O jogador pode escolher respostas. A caixa de diálogo terá retrato do interlocutor e sons peculiares representando as falas.

## 7. Direção artística

A aparência desejada é a de um Brasil fantástico, lúdico e levemente sombrio. Usar cenários detalhados e estilizados, arquitetura colonial brasileira, elementos góticos concentrados em pontos específicos e regiões industriais visualmente distintas. Evitar realismo excessivo, cores muito vibrantes e perspectivas que se afastem do top-down tradicional.

**Unidade gráfica de 8 × 8 pixels.** Um sprite de 2 × 2 unidades mede 16 × 16 px. Um de 3 × 2 mede 24 × 16 px. A unidade serve de referência para as proporções. O tamanho do protagonista, o tamanho dos tiles e a resolução interna ainda não foram escolhidos.

A iluminação será predominantemente fixa. Alguns chefes poderão receber iluminação dinâmica. A sombra do personagem poderá reagir à altura do pulo. A paleta definitiva permanece em estudo.

## 8. Desenvolvimento e primeiro protótipo

| Área | Decisão |
|---|---|
| Engine e linguagem | Godot e GDScript |
| Criação de sprites | Aseprite |
| Movimento | Oito direções e pulo livre |
| Suporte a controle | Planejado para uma etapa posterior |
| Arquitetura de software | A comparar e decidir posteriormente |

**Escopo definido para o primeiro protótipo.** Uma pequena cidade explorável, um comerciante e algumas casas nas quais o jogador possa entrar. A movimentação segue as oito direções do jogo.

O checklist técnico sugerido anteriormente, incluindo comércio completo, inventário, dash e demais sistemas, ainda não foi aprovado como requisito dessa primeira entrega.

## 9. Decisões em aberto

As caixas abaixo servem para acompanhar decisões de design. Não representam funcionalidades obrigatórias.

- [ ] **Identidade** — Escolher título, duração e plataformas.
- [ ] **Política** — Conciliar república industrial e título do governante rato. Explicar a sucessão imaginada pelo conspirador e o motivo dos confiscos.
- [ ] **História** — Detalhar captura, recrutamento, paradeiro da família, revelação da conspiração e desfecho.
- [ ] **Personagens** — Definir nomes, aparências, personalidades, doença do pai e origem das habilidades do protagonista.
- [ ] **Facções** — Criar pelo menos mais duas e aprofundar as existentes.
- [ ] **Sobrenatural** — Definir acesso aos poderes, limitações, recursos e funcionamento dos portais.
- [ ] **Combate** — Projetar vida, recursos, comportamento dos inimigos e alternativas não letais nos chefes.
- [ ] **Consequências** — Detalhar carma, caos, reputação e carisma. Decidir se haverá finais diferentes.
- [ ] **Exploração** — Definir regiões, função da toca, bases e mudanças após as missões.
- [ ] **Economia e inventário** — Definir moeda, preços, capacidade da mochila e disposição dos equipamentos.
- [ ] **Arte** — Escolher paleta, resolução interna, dimensões do protagonista e dos tiles.
- [ ] **Programação** — Comparar arquiteturas de projeto para Godot e definir os critérios de conclusão do protótipo.

## 10. Registro de versões

**0.1 · 28/12/2026** — Consolidação das respostas de Vinicius aos 18 grupos de revisão. As decisões dele têm prioridade sobre interpretações anteriores do assistente.
