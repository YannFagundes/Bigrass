Game Design Document (GDD) — Grama Gigante

1. Visão Geral do Projeto

Título: Grama Gigante (Bigrass)

Gênero: Simulador de Jardinagem / Trabalho Casual em Primeira Pessoa (3D)

Plataforma: Navegador Web (Desktop e Mobile/Touch)

Tecnologia Base: HTML5, CSS3 e JavaScript (Three.js em arquitetura de arquivo único)

Público-Alvo: Jogadores casuais e fãs de jogos de simulação satisfatória (satisfying games / incremental simulators).

2. Conceito Central (High Concept)

Grama Gigante é um simulador em primeira pessoa onde o jogador assume o papel de um jardineiro encarregado de limpar um terreno tomado por vegetação alta. Utilizando ferramentas manuais, o jogador deve cortar, juntar, ensacar e processar a grama para ganhar dinheiro, investir em melhorias e atingir 100% de limpeza do terreno, desbloqueando ciclos avançados de desafio.

3. Core Gameplay Loop (Ciclo Principal)

O fluxo de jogo baseia-se em quatro etapas contínuas de trabalho e recompensa:

Cortar: Utilizar a ferramenta de corte para derrubar a grama alta espalhada pelo terreno.

Juntar: Usar o rastelo para agrupar a grama cortada espalhada em montes concentrados.

Ensacar: Coletar os montes de grama para dentro do saco de transporte (respeitando o limite de capacidade).

Processar e Vender: Levar o saco cheio até a Ensacadeira para transformar a grama coletada em moedas.

Evoluir: Gastar as moedas na Loja para aprimorar ferramentas, velocidade e capacidade, acelerando a limpeza até atingir 100% do campo.

4. Mecânicas e Sistemas

4.1. Ferramentas do Jogador

O jogador alterna entre três ferramentas principais através da hotbar na parte inferior da tela:

[1] Cortar (Roçadeira/Foice): Derruba a grama alta no raio de alcance do jogador.

[2] Rastelo: Puxa e agrupa os resíduos de grama cortada no chão para facilitar a coleta.

[3] Saco: Recolhe os montes de grama do chão até atingir o limite máximo de carga atual.

4.2. Progressão, Economia e Prestígio

Moedas: Obtidas ao depositar grama na Ensacadeira.

Loja de Melhorias (L): Permite comprar upgrades para aumentar a eficiência do corte, alcance do rastelo, capacidade do saco e velocidade de movimentação.

Meta de Limpeza & Ciclo 2: Uma barra de progresso superior exibe a porcentagem total de grama limpa (0% a 100%). Ao concluir o terreno, o jogador pode avançar para o Ciclo 2 (sistema de prestígio/recomeço com maior escala ou desafio).

4.3. Ambiente, Tempo e Clima

Ciclo de Horário: Relógio funcional exibido no HUD indicando a hora do dia no ambiente.

Clima Dinâmico (C): Sistema de variação climática (ex.: Ensolarado, Nublado, Chuva) que altera a atmosfera visual do jogo, podendo ser alternado manualmente para testes ou imersão.

4.4. Navegação

Minimapa e Bússola: Localizados no canto superior direito, exibem a posição do jogador, áreas ainda com grama alta e a direção da Ensacadeira/Loja.

5. Controles e Interface (UI/UX)

5.1. Controles (Desktop)

Movimentação: W, A, S, D

Correr: Shift (mantido pressionado)

Câmera: Movimento do Mouse (Pointer Lock)

Usar Ferramenta: Clique Esquerdo do Mouse

Trocar Ferramenta: Teclas 1, 2, 3 ou clique direto na hotbar

Abrir/Fechar Loja: Tecla L

Alternar Clima: Tecla C

5.2. Controles (Mobile / Touch)

Detecção automática ou adaptação de tela com botão dedicado de ação (USAR) no canto inferior direito e zonas de toque para movimentação e câmera.

5.3. Elementos de HUD

Superior Esquerdo: Dicas rápidas de controle e indicador de Ciclo atual.

Superior Central: Barra de progresso de limpeza total (%).

Superior Direito: Minimapa circular com bússola, contador de moedas, relógio e indicador de clima.

Inferior Central: Barra de ferramentas (Hotbar 1-3) e indicador de capacidade do saco.

Central: Mira (Crosshair) dinâmica para interação precisa com o terreno e equipamentos.

6. Direção de Arte e Áudio

Visual: Estilo 3D leve e estilizado (Low-Poly), com paleta de cores vibrantes para diferenciar facilmente a grama alta, a grama cortada, o solo limpo e os pontos de interesse (Ensacadeira).

Feedback Visual: Partículas de corte, variação de iluminação conforme o clima e indicadores visuais na mira ao interagir com objetos.
