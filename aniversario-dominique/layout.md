# Especificação de Layout: Aniversário Dominique

## Diretrizes Globais
- **Paleta de Cores:**
  - Ocean (Azul Escuro Profundo): `#0F2537`
  - Teal (Verde Água Escuro): `#2D656D`
  - Coral (Rosa Acetinado): `#EAAEA3`
  - Pearl (Branco Pérola / Fundo): `#F8F9F9`
  - Sand (Dourado Suave / Detalhes): `#DBC2AB`
  - Texto Principal: `#2A363B`
  - Texto Secundário: `#6B7B83`
- **Tipografia:** 
  - Headings: Playfair Display, serif (Clássico, elegante)
  - Body: Montserrat, sans-serif (Clean, moderno)
- **Tom Visual:** "Playful Premium", estética refinada, minimalista com magias lúdicas para evocar a infância sem perder o aspecto de luxo fotográfico. Imagens sem crop forte para manter arte original intacta.
- **Configurações Gerais:** Scrollbar customizada premium (`8px` de thumb em Teal e track Pearl).

---

## Seção 1: Hero Lúdico

### Arquétipo e Constraints
- **Arquétipo:** Split Assimétrico (50/50 visual na grid, porém a forma orgânica joga balanço assimétrico)
- **Constraints:** Imagem Recortada (Shape de gota reversível) + Ambient Motion (Sistema de bolhas CSS) + Hover Morph Shape (Transformação da moldura no hover).
- **Justificativa:** Cria uma introdução deslumbrante que remete a uma capa de livro infantil de luxo. A imagem fica contida no shape mantendo proporção original da foto (sem `object-fit: cover` cortador de cabeças), e as bolhas criam o contexto de "sereia" sem usar ícones literais ou clipart.

### Conteúdo
- Kicker: "Celebração Mágica"
- Headline: "O dia em que a Dominique virou princesa sereia…"
- Subheadline: "Uma celebração encantadora, cheia de magia, detalhes e memórias inesquecíveis."
- CTA: "Mergulhar nas fotos"

### Layout
- Grid com 2 colunas: `grid-template-columns: 1fr 1fr;` e Gap dinâmico `gap: 4rem`.
- Seção como `min-height: 100vh;` centralizada via flexbox com o conteúdo verticalizado ao meio.
- Bloco esquerdo para Textos verticais, bloco direito para a Imagem num contêiner criativo envolto num shape lúdico.

### Tipografia
- Kicker: `font-size: 0.9rem`, uppercase, `letter-spacing: 3px`, peso `600`.
- Headline: `clamp(2.5rem, 4vw, 4.5rem)`, line-height `1.15`, texto base normal com a palavra "Dominique" em itálico com `font-size: 1.05em`.
- Subheadline: `clamp(1.1rem, 1.5vw, 1.25rem)`, peso `400`, line-height `1.6`, container máximo de `450px`.

### Cores
- Fundo: `#FFFFFF`.
- Kicker: `#EAAEA3` (Coral).
- Headline: Texto `#0F2537` com destaque (Dominique) em `#2D656D`.
- Subheadline: `#6B7B83`.
- Botão: Background `#EAAEA3`, Hover: `#2D656D`. Fonte Branca (`#FFFFFF`). Sombra do botão base na sua cor base transparente: `0 15px 30px rgba(234, 174, 163, 0.4)`.

### Elementos Visuais
- Três bolhas orbitais por traz do conteúdo (`z-index: 1`), produzindo efeito oceânico, geradas por gradient radial fraco: `radial-gradient(circle at 30% 30%, rgba(45, 101, 109, 0.04), transparent 70%)` com sombra linear interna.
- Container da imagem: `border-radius: 140px 30px 140px 30px`, sombreada `0 30px 60px rgba(45, 101, 109, 0.1)` contornado por uma stroke gorda `8px solid #F8F9F9`.
- Imagem: sem crops, exibida como `loading="eager"` pois está no Hero.

### Animações
- Kicker e Textos: data-aos `fade-right`, duração `1200ms`, curva `ease-out-cubic`.
- Imagem: `fade-left`, duração `1500ms`, delay `200ms`.
- Bolhas: Float infinito (`transform: translateY(-20px) scale(1.05)`) no mix de tempos (entre 6s a 8s).

### Interatividade
- Hover no container da imagem: `border-radius` flutua de modo suave em Morph transition trocando a angulação inversa em CSS: `border-radius: 30px 140px 30px 140px;`, num tempo de 0.5s fluidamente.

### Responsividade
- `< 900px`: O layout se quebra para `grid-template-columns: 1fr`. Padding superior de `6rem` e texto centralizado. O morph do hover no celular se adapta a medidas redondas curtas `80px 20px 80px 20px`.

---

## Seção 2: Experiência

### Arquétipo e Constraints
- **Arquétipo:** Contained Center (Mensagem intimista no centro, grande espaço negativo ao redor).
- **Constraints:** Ambient Motion (Radial light de topo no "before") + Fade Up Progressivo com Delay Escalonado.
- **Justificativa:** Após a grandeza visual e interativa do Hero, esta seção reduz os ruídos visuais focando puramente no significado do evento em uma frase profunda, garantindo elegância de alto ticket.

### Conteúdo
- Título: "Mais do que uma festa…"
- Texto: "foi um dia cuidadosamente preparado para celebrar a infância, os sonhos e a alegria. Cada detalhe contou uma história. E cada registro guarda um pedacinho desse momento."

### Layout
- Centralização completa texto/bloco dentro do container principal de max width (1200px), mas mantido visualmente em torno de ~700px.
- Padding extra generoso para respiro visual: `var(--spacing-xl) 0` vertical que resulta em `6rem`.

### Tipografia
- Título: `clamp(2rem, 4vw, 3rem)`.
- Elemento de Decoração: Underline falso no titulo `bottom: -15px` usando `width: 60px` em `height: 2px` de cor Sand.
- Texto: `clamp(1rem, 2vw, 1.125rem)`, fonte leve (300 weight) e cinza para máxima sofisticação.

### Cores
- Fundo: `#FFFFFF`.
- Titulo: `#0F2537`. Tracejado inferior: `#DBC2AB`.
- Texto: `#6B7B83`.

### Elementos Visuais
- Um gradiente radial alongado sutil em pseudo-elemento (`::before`), top `0`, altura `100px`, evocando uma pequena onda cintilante invisível no limite superior: `radial-gradient(ellipse at bottom, rgba(45, 101, 109, 0.03) 0%, transparent 70%)`.

### Animações
- Título aparece em fade-up; texto via fade-up em `delay=100ms`, assegurando fluidez à leitura linear.

### Responsividade
- Tipografia governada por clamp reage orgânica do mobile ao desktop. Fica perfeito sem quebra manual de breakpoints.

---

## Seção 3: Galeria (Prévia)

### Arquétipo e Constraints
- **Arquétipo:** Masonry Grid Boxed (As fotos preenchem as colunas naturalmente nas suas respectivas razões de aspecto).
- **Constraints:** Hover Lift + Imagem Sem Corte + Hover Scale da Imagem de Fundo (Scale in-picture).
- **Justificativa:** Fotografias de evento profissional precisam brilhar por inteiro. Cortá-las em um quadrado engessado fere a direção de arte. O Masonry column-based resolve as proporções mista suavemente. O uso ostensivo de sombra suave indica clicabilidade mesmo quando passiva.

### Conteúdo
- Título Principal: "Alguns momentos desse dia especial…"
- Tip/Ação de Encerramento: "Exibindo uma pequena prévia. Role para continuar."
- Cinco fotos reais.

### Layout
- Container max width 1200px de fundo `#F8F9F9`.
- O bloco de fotos usa CSS Layout `column-count: 3` e `column-gap: 2rem` gerando um grid similar ao Pinterest sem JS custoso.
- As imagens bloqueiam "break inside" para não cortarem os cards. Cada div usa `margin-bottom: 2rem`.

### Tipografia
- Título principal idêntico ao heading central de seções anteriores.
- Rodapé da Galeria usa estilo Soft: `font-size: 0.9rem`, `font-style: italic`, `#6B7B83`.

### Cores
- Fundo total: Pearl `#F8F9F9` (para contraste térmico suave com seções vizinhas brancas).
- Título: Ocean `#0F2537`.

### Elementos Visuais
- Cada div contendo a foto possuirá `border-radius: 12px` escondendo o overlow para a foto não quebrar limites arredondados, trazendo uma leveza premiada e sombra difusa `0 10px 30px rgba(15, 37, 55, 0.08)`.

### Animações
- As imagens chegam sem efeito agressivo ou então fade-up stagger (sugerido via AOS normal unificado do scroll para fotos longas não cortarem repouso ocular).

### Interatividade
- Hover no container (`.gallery-item`): levanta sutilmente 5px negativo vertical, engrossa a sombra fluída de `rgba(45, 101, 109, 0.15)`.
- A tag `img` interna ganha `transform: scale(1.05)` ao londo prolongado de `0.8s ease` - sensação luxuosa.

### Responsividade
- `< 900px`: Container `column-count: 2`.
- `< 768px`: Container `column-count: 1` e tira o espaçamento em colunas, garantido visibilidade enorme linear em celular de luxo iOS.

---

## Seção 4: Posicionamento

### Arquétipo e Constraints
- **Arquétipo:** Spotlight Escuro (Centralização rígida com fundo denso para quebra dramática de ritmo de leitura).
- **Constraints:** Fundo Dark + Elemento Translucido Decorativo de Água + Texto Gigante Itálico de Citação.
- **Justificativa:** É a "ponte" emotiva antes da conversão final. Usar o Deep Ocean fullbleed invoca atenção total e reforça o valor fotográfico de que são memórias que eles estão consumindo. 

### Conteúdo
- Citação: "Fotografar é eternizar o que o tempo não repete."
- Reafirmação: "Porque festas passam… mas as memórias permanecem."

### Layout
- Uma seção full-width, base restrita container de 800px no centro (Spotlight).
- Padding maciço, `var(--spacing-xl) 0` para isolamento de citação.

### Tipografia
- Título aspas: `clamp(2rem, 5vw, 3.5rem)`, em `Playfair` apenas itálico, line-height compacta de 1.3, peso 400.
- Subtítulo: `1.1rem`, full uppercase, muito tracking espaçado (`letter-spacing: 2px`), em peso 300.

### Cores
- Fundo: Ocean (`#0F2537`).
- Texto em Quote: `#FFFFFF`. Subtítulo e o "sand" simulado das aspas textuais em color `#DBC2AB`.

### Elementos Visuais
- Um mega radial no pseudo `::before` do fundo `#0F2537`: uma luz de profundidade gerada em `radial-gradient(circle at center, rgba(45, 101, 109, 0.4) 0%, transparent 60%)` que se expande para as beiradas, `opacity: 0.5`.

### Animações
- Usado AOS de aproximação (`zoom-in` no content) por um timing denso de `1000ms`, garantindo surpresa de imersividade ao bater 50px de offset da viewport.

### Responsividade
- O uso de clamp fará as aspas caírem para "2rem" num celular sem quebras estúpidas ou estouros na largura de string.

---

## Seção 5: CTA Final

### Arquétipo e Constraints
- **Arquétipo:** O "Gran Finale" / Contained Focus (A ação limpa, clara, rodeada de espaço vazio).
- **Constraints:** Single Action (O foco é um único Link final de acesso central em um palco claro) + Custom Premium Button (Botão desenhado em CSS puro).
- **Justificativa:** Sem distrações, com a ponte emocional já feita pela seção escura, a volta ao branco representa "acordar do transe" já com o link dourado na tela.

### Conteúdo
- Headline: "O álbum completo já está disponível."
- Texto: "Reviva toda a magia e cada sorriso deste fundo do mar inesquecível."
- CTA text: "Ver álbum completo" apontando para o Drive.

### Layout
- Padding simétrico `6rem`. Centralizado horizontal e flex-column vertical com margem botom padronizado para os textos em `2rem`.

### Tipografia
- Headline: `clamp(2rem, 4vw, 3rem)`.
- Texto da chamada: `1.05rem` para visibilidade, com weight fino.
- Componente de Botão (Large sizing): `1.05rem` capitalizado full, padding farto de `1.25rem` por `3.5rem`.

### Cores
- Fundo Full: Manta Branca `#FFFFFF`.
- Titulação Primária em `#0F2537` com corpo de `#6B7B83`.
- O Botão será Primary (`#2D656D` verde mar), mas ao Hover ativará seu "ScaleX" background de `:before` de origem pela Esquerda, substituindo por `#0F2537`.

### Animações
- Elemento de section final atriubído a `fade-up` padrão. O botão tem transição de background e elevação Y de repouso suave (`0.4s cubic-bezier(0.165, 0.84, 0.44, 1)`).

### Responsividade
- Container lida naturalmente com auto flex nas bordas de limite (320px screen de um SE original até resoluções Retina). Tudo central e acessível à thumb.
