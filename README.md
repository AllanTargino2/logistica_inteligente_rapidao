# Logística Inteligente: Otimização de Rotas para a "Rápidão Entregas"

## 1. Descrição do Problema, Desafio Proposto e Objetivos

### Descrição do Problema
A "Rápidão Entregas", uma empresa de delivery de documentos e pequenos pacotes em uma área metropolitana, enfrenta desafios crescentes devido à expansão e ao tráfego urbano intenso. O planejamento manual das rotas, baseado apenas na experiência dos entregadores, resulta em atrasos significativos, rotas ineficientes, aumento dos custos operacionais e insatisfação dos clientes corporativos, impactando negativamente a competitividade da empresa.

### Desafio Proposto
Desenvolver uma solução inteligente, empregando algoritmos de Inteligência Artificial, para otimizar as rotas de entrega da "Rápidão Entregas". A área de operação será modelada como um grafo, onde os nós representam pontos de coleta/entrega e as arestas representam as vias, com pesos baseados no tempo de percurso. A meta é encontrar os caminhos mais curtos entre múltiplos destinos e, em cenários de alta demanda, agrupar entregas próximas utilizando clustering.

### Objetivos
*   Reduzir o tempo de trânsito e os custos operacionais (combustível, manutenção).
*   Melhorar a pontualidade e a satisfação dos clientes corporativos.
*   Automatizar e aprimorar o planejamento logístico das rotas.
*   Aplicar e demonstrar o funcionamento de algoritmos de busca em grafos (Dijkstra) e aprendizado não supervisionado (K-Means).

## 2. Explicação Detalhada da Abordagem Adotada

A solução proposta estrutura-se em duas fases principais para abordar a complexidade do roteamento urbano:

1.  **Modelagem da Área Metropolitana como um Grafo e Determinação do Menor Caminho:**
    *   **Representação:** A infraestrutura de transporte da cidade é mapeada como um **grafo** utilizando a biblioteca `networkx` em Python. Cada ponto de interesse (escritório, agência, centro de distribuição) constitui um **nó** no grafo, e as vias que os conectam são as **arestas**. Cada aresta recebe um **peso**, que pode representar a distância ou, mais realisticamente, o tempo estimado de viagem. Os dados do grafo são carregados de um arquivo `grafo_cidade.csv`.
    *   **Algoritmo de Busca:** Para identificar a rota mais eficiente entre quaisquer dois pontos, empregamos o algoritmo de **Dijkstra** (disponível via `networkx.dijkstra_path`). Este algoritmo é fundamental para garantir que o trajeto selecionado possua o menor peso acumulado, resultando na rota mais rápida ou mais curta.

2.  **Agrupamento Inteligente de Entregas com K-Means (Clustering):**
    *   **Contexto:** Em momentos de grande volume de pedidos, a atribuição de uma única entrega por entregador torna-se ineficiente.
    *   **Algoritmo:** Para otimizar a distribuição de carga de trabalho, aplicamos o algoritmo de **K-Means** (da biblioteca `scikit-learn`). O K-Means categoriza automaticamente os pontos de entrega (representados por suas coordenadas geográficas, carregadas de `pontos_entrega.csv`) em `K` clusters (grupos). O valor de `K` pode ser ajustado para corresponder ao número de entregadores ou ao número ideal de "zonas" de entrega.
    *   **Vantagem:** Cada cluster delimita uma "zona" de entregas geograficamente próximas. Um entregador pode então ser alocado a um cluster específico, planejando sua rota para atender todos os pontos dentro desse grupo de maneira coesa e minimizando o deslocamento total.

## 3. Algoritmos Utilizados

*   **Dijkstra:** Essencial para encontrar o menor caminho em grafos ponderados, este algoritmo garante a identificação da rota mais eficiente (seja em tempo ou distância) entre um ponto de partida e um ponto de destino. É a espinha dorsal de muitas aplicações de navegação.
*   **K-Means:** Um algoritmo de clustering (aprendizado não supervisionado) que organiza `N` observações em `K` grupos. Cada observação é atribuída ao cluster cujo centroide é o mais próximo. É ideal para agrupar pontos de entrega com base na sua proximidade geográfica, facilitando a criação de rotas otimizadas para conjuntos de pedidos.

## 4. Diagrama do Grafo/Modelo Usado na Solução

As visualizações abaixo ilustram a representação do grafo da área metropolitana e o agrupamento dos pontos de entrega.

### Grafo da Área Metropolitana
![Grafo da Área Metropolitana](outputs/grafo_rapidao.png)
*Diagrama representando as principais áreas/nós da cidade e as vias (arestas) que as conectam, com pesos indicando o tempo de percurso. Uma rota de exemplo (vermelha) é destacada, ilustrando um menor caminho encontrado por Dijkstra.*

### Agrupamento de Entregas (K-Means)
![Agrupamento K-Means](outputs/agrupamento_kmeans_rapidao.png)
*Gráfico exibindo os pontos de entrega agrupados em clusters distintos pelo algoritmo K-Means. Os "X" pretos marcam os centroides de cada cluster, e as cores diferentes indicam as "zonas de entrega" agrupadas.*

## 5. Análise dos Resultados, Eficiência da Solução, Limitações Encontradas e Sugestões de Melhoria

### Análise dos Resultados
*   A implementação de Dijkstra demonstrou a capacidade de identificar consistentemente o caminho mais curto/rápido no grafo modelado, um requisito fundamental para otimização de viagens individuais.
*   O algoritmo K-Means provou ser eficaz no agrupamento de pontos de entrega geograficamente próximos, o que é crucial para a formação de rotas lógicas para múltiplos entregadores, reduzindo a distância total percorrida e o tempo de entrega geral.

### Eficiência da Solução
A integração de grafos, Dijkstra e K-Means oferece uma estrutura robusta para a otimização de rotas na "Rápidão Entregas".
*   **Dijkstra:** Proporciona uma solução ótima para o problema de menor caminho ponto a ponto em grafos, com complexidade razoável.
*   **K-Means:** É um algoritmo rápido e escalável para clustering, adequado para lidar com um volume elevado de pedidos e formar grupos de entregas eficientes.
Em conjunto, essas técnicas oferecem melhorias significativas em comparação ao planejamento manual:
    *   Redução nos custos operacionais (combustível, manutenção de frota).
    *   Aumento da agilidade e pontualidade das entregas.
    *   Melhora tangível na satisfação do cliente e na reputação da empresa.

### Limitações Encontradas
1.  **Dados Estáticos:** A solução atual opera com um grafo e coordenadas de entrega fixas. Em um cenário real, as condições de tráfego (pesos das arestas) são dinâmicas e exigem atualizações constantes.
2.  **Problema de Roteamento dentro dos Clusters (TSP):** Após o agrupamento pelo K-Means, a otimização da *sequência* de paradas dentro de cada cluster para um único entregador é um problema do Caixeiro Viajante (Traveling Salesperson Problem - TSP). O TSP é NP-Hard, o que significa que encontrar a solução ótima é computacionalmente caro para um grande número de pontos. Nossa implementação atual não inclui uma heurística TSP avançada para esta fase.
3.  **Restrições Operacionais:** Não foram incorporadas restrições práticas como a capacidade de carga dos veículos, janelas de tempo de entrega preferenciais ou prioridades de pedidos urgentes.
4.  **Modelo Simplificado:** O grafo utilizado é uma representação simplificada. Uma cidade real possui uma rede viária muito mais densa e complexa, com ruas de mão única, restrições de virada, etc.

### Sugestões de Melhoria
1.  **Dados Dinâmicos em Tempo Real:** Integrar a solução com APIs de serviços de mapas (ex: Google Maps Directions API, OpenStreetMap Nominatim) para obter dados de tráfego, eventos e condições de vias em tempo real, atualizando dinamicamente os pesos das arestas do grafo.
2.  **Heurísticas para TSP:** Implementar algoritmos heurísticos ou meta-heurísticos (como Algoritmos Genéticos, Simulated Annealing ou busca tabu) para resolver o problema do Caixeiro Viajante de forma aproximada dentro de cada cluster, otimizando a sequência de visitas.
3.  **Algoritmo A\* com Heurística Adequada:** Para grafos de cidades muito grandes, considerar a substituição de Dijkstra por A\* para maior eficiência na busca do menor caminho, utilizando uma função heurística (ex: distância euclidiana ou de Manhattan até o destino).
4.  **Inclusão de Restrições de Negócio:** Adicionar funcionalidades para considerar fatores como capacidade dos veículos, janelas de tempo de entrega, tipos de carga e prioridades dos clientes.
5.  **Interface de Usuário Gráfica (GUI):** Desenvolver uma aplicação com interface gráfica intuitiva que permita aos gerentes e entregadores visualizarem as rotas otimizadas em um mapa interativo, facilitando a tomada de decisão.
6.  **Exploração de Outros Algoritmos de Clustering:** Testar e comparar a eficácia de outros algoritmos de clustering, como DBSCAN ou Hierarchical Clustering, para verificar qual se adapta melhor aos padrões de entrega da empresa.
