## Bat, o abacate

# Game Design Document (GDD) - "Bat, o destemido abacate"

## 1. Visão Geral
### Descrição do Jogo
"Bat, o destemido abacate" é um jogo de plataforma educativo onde o jogador controla Bat, um abacate aventureiro, em sua missão de promover hábitos alimentares saudáveis. O jogo se passa em um mundo vibrante onde alimentos saudáveis e não saudáveis ganham vida. O objetivo é coletar alimentos benéficos enquanto se esquiva dos prejudiciais, ensinando aos jogadores sobre nutrição de forma divertida.

## 2. Mecânicas de Jogo
### Mecânica de Movimento
- Plataforma: Bat pode pular, correr e desviar de obstáculos. O controle será intuitivo, com resposta rápida aos comandos do jogador.
- Transições de Nível: Quando Bat alcança o objetivo, uma animação de vitória é exibida e o jogador avança para o próximo nível.
- Game Over: Se Bat perder todas as vidas, uma tela de Game Over é mostrada, e o jogo termina após um breve período.

### Mecânica de Quebra-Cabeça
- Labirinto: Bat deve encontrar o caminho certo em labirintos que se tornam mais complexos a cada nível. Resolver os labirintos requer lógica e estratégia.

### Mecânica de Coleta e Progressão
- Pontuação: Bat ganha 1 ponto por cada fruta e legume coletado. As frutas e legumes estarão espalhados pelo cenário e alguns estarão em locais desafiadores.
- Vidas: A cada 5 pontos, Bat ganha 1 vida extra. Isso incentiva o jogador a coletar o máximo possível de itens saudáveis.
- Atualização de Elementos: A função `atualizar_elementos` garantirá que o jogo continue desafiador, ajustando a velocidade de queda dos elementos e a frequência com que aparecem.
- Antagonista Burgo: A presença do antagonista Burgo adiciona uma camada extra de desafio, pois ele se move pelo nível tentando capturar Bat.

### Mecânica de Exploração
- Objetivo: O jogador deve guiar Bat até o final do labirinto, explorando diferentes caminhos e descobrindo segredos escondidos.

### Mecânica de Progressão
- Dificuldade: A velocidade de Burgo, o hambúrguer, aumenta a cada nível, assim como a complexidade dos labirintos e a quantidade de obstáculos.

## 3. Personagens
### Bat, o abacate
- Protagonista que ensina sobre a importância de uma alimentação saudável. Bat é carismático e tem habilidades especiais para superar obstáculos.

### Burgo, o Hambúrguer
- Antagonista que tenta impedir Bat de alcançar seu objetivo. Burgo é astuto e usa várias táticas para atrapalhar Bat.

### Comidas Boas e Ruins
- Boas: Frutas, verduras e legumes que atuam como moedas. Cada um terá um design único e expressões faciais amigáveis.
- Ruins: Alimentos não saudáveis que servem como obstáculos. Eles terão uma aparência menos atraente e expressões maliciosas.

## 4. Arte e Áudio
### Estilo Visual
- Colorido e alegre, com personagens e cenários lúdicos. O design será inspirado em desenhos animados, com cores vibrantes e formas arredondadas.
- Animações: Animações específicas para vitória e derrota serão criadas para melhorar a experiência do jogador.
- Interface do Usuário: Botões interativos e contadores de pontos e vidas serão desenhados na tela para fornecer feedback visual constante ao jogador.
- Músicas e efeitos sonoros que criam uma atmosfera imersiva. A trilha sonora será alegre e cativante, com efeitos sonoros que indicam a coleta de itens e a interação com obstáculos.

## 5. Avaliação de Aprendizado
- O progresso do jogador reflete o aprendizado sobre alimentação saudável. O jogo incluirá dicas e fatos sobre nutrição que serão desbloqueados conforme o jogador avança.

## 6. Outros Aspectos Relevantes
- Desenvolvimento: O jogo será criado usando Pygame, uma biblioteca de jogos em Python, ideal para prototipagem rápida e educação.
- Foco: Educação sobre alimentação saudável de forma divertida e envolvente. O jogo será acessível para todas as idades e projetado para ser jogado em sessões curtas ou longas.
- Estrutura do Código: O jogo será estruturado em um loop principal que gerencia o estado do jogo, entrada do usuário, e transições de nível.
- Bibliotecas e Ferramentas: Pygame será usado para a criação de elementos interativos, tratamento de eventos, e renderização gráfica.

## 10. Interface do Usuário (UI)
- **Contadores de Pontos e Vidas**: A UI exibirá contadores para pontos e vidas no canto superior da tela, permitindo que os jogadores acompanhem facilmente seu progresso e status.
- Animações de Vitória e Derrota: Animações específicas serão exibidas quando o jogador avançar de nível ou perder o jogo, proporcionando um feedback claro sobre o sucesso ou falha.
- Efeitos Sonoros: Efeitos sonoros serão reproduzidos para indicar a coleta de elementos benéficos e a perda de vidas, aumentando a imersão do jogador.

## 11. Lógica de Níveis
- **Início de Nível**: Cada novo nível começará com a função `iniciar_nivel`, que configurará os elementos do labirinto e outros desafios.
- **Criação de Elementos**: Elementos benéficos e prejudiciais serão gerados aleatoriamente e cairão do topo da tela, desafiando o jogador a coletar ou evitar esses itens.

## Imagem inicial


![fundo](https://github.com/akemitti/Bat/assets/141103573/cbede11c-0ae2-4796-b13a-ed8b9d527364)

## Imagens Game Winner e Game Over

![gamewin](https://github.com/akemitti/Bat/assets/141103573/8ee03141-cc41-4ebd-9705-2899f7e6b8c8)
![gameover](https://github.com/akemitti/Bat/assets/141103573/6ff1cd77-66e1-4204-ad14-3cfa91d55bf6)



![bat_direita](https://github.com/akemitti/Bat/assets/141103573/5db683ca-3f70-4108-a501-0c56b034ff39)
![bat_esquerda](https://github.com/akemitti/Bat/assets/141103573/41a2fd33-3227-4f75-80a6-6e13296436ff)
![bat_pulo](https://github.com/akemitti/Bat/assets/141103573/680af2c5-38ab-468c-83b5-721ea4680121)
![bat](https://github.com/akemitti/Bat/assets/141103573/ccf48070-9056-4aeb-b544-ddd8a813ba47)


## Burgo, o hamburgo
![burgo](https://github.com/akemitti/Bat/assets/141103573/2874ef84-2139-4d98-8673-264dcd373fb1)
![burgo_caido](https://github.com/akemitti/Bat/assets/141103573/6c8f9b0e-19af-4427-9d07-60aa4a87bc28)


## Leandro, o morango
![morango](https://github.com/akemitti/Bat/assets/141103573/6248e0b2-eccf-47aa-8118-70af9b65587b)

### Frutas e legumes (elementos de ponto)
![brocolis](https://github.com/akemitti/Bat/assets/141103573/0fc955f7-d089-45b0-ba88-fe7bb80974ca)
![cenoura](https://github.com/akemitti/Bat/assets/141103573/3a1675a7-6a33-4eb2-bcca-9310e32834f7)
![batata](https://github.com/akemitti/Bat/assets/141103573/d90a6a9d-5aed-433f-b06d-ddd05f25bceb)
![laranja](https://github.com/akemitti/Bat/assets/141103573/21a79492-8fb2-4539-a389-5da5e17b9f8d)
![morango](https://github.com/akemitti/Bat/assets/141103573/e945ec30-c5da-452e-a69c-cb5d4ee22a54)
![pera](https://github.com/akemitti/Bat/assets/141103573/c6e6cd0d-6cf2-4a7c-b34a-d59afac2b382)


### Fast Foods (elementos que fazem mal pro bat)
![batata-frita](https://github.com/akemitti/Bat/assets/141103573/96a741a4-ae58-4abf-9ebf-e5264e37af2b)
![chocolate](https://github.com/akemitti/Bat/assets/141103573/c98b3927-dfa0-4ed4-b79f-d95a4f88e94d)
![donut](https://github.com/akemitti/Bat/assets/141103573/f5ded654-dcd6-437c-b78e-faa476ffae4e)
![pizza](https://github.com/akemitti/Bat/assets/141103573/0adaba0f-e230-4c6e-be8d-d15ed18e78c4)

