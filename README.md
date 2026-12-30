# Jogo do Nim

Conjunto de aplicações educacionais interativas em **Python/Streamlit** e **HTML** para o estudo do **Jogo do Nim**, **Teoria dos Jogos Combinatórios**, **Aritmética Modular** e **Operações Binárias (XOR / Nim-sum)**.

O projeto reúne duas variantes complementares do jogo — uma versão introdutória com **apenas uma pilha** e uma versão clássica mais complexa com **três pilhas** — permitindo investigar na prática estratégias vencedoras, posições seguras (perdedoras para o oponente) e a tomada de decisão ótima em jogos de informação perfeita.

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/Nim/
  - **Fundamentos Matemáticos:** https://alexjordane.github.io/Nim/fundamentos.html
- **Aplicações Online (Streamlit):**
  - **Jogo do Nim Simples — Uma Pilha (O Último Perde):** https://jogosonline-nim.streamlit.app/
  - **Jogo do Nim Clássico — Três Pilhas (O Último Ganha):** https://jogodonim.streamlit.app/
- **Repositório no GitHub:** https://github.com/AlexJordane/Nim/

---

## Fundamento Matemático

O Jogo do Nim é um jogo combinatório imparcial de informação perfeita, no qual não existe fator sorte durante as jogadas: para qualquer configuração inicial, um dos participantes possui uma estratégia vencedora garantida.

### 1. Nim com Uma Pilha — Versão *Misère* (O Último Perde)

Dada uma pilha com $N$ bolinhas e um limite máximo de $M$ bolinhas retiradas por turno ($1 \le r \le M$), perde quem for forçado a retirar a última bolinha.

- **Posições perdedoras (para quem está na vez):** são aquelas em que o total restante $n$ satisfaz:
  $$n \equiv 1 \pmod{M + 1}$$
  ou seja, $n = k(M + 1) + 1$ para algum inteiro $k \ge 0$ (por exemplo, $1, M+2, 2M+3, \dots$).

- **Estratégia vencedora:** sempre que $n \not\equiv 1 \pmod{M + 1}$, existe uma retirada $r \in \{1, \dots, M\}$ que deixa o oponente com $n - r \equiv 1 \pmod{M + 1}$. A partir daí, a cada jogada $j$ do adversário, basta retirar $(M + 1) - j$ bolinhas, mantendo o oponente preso na sequência de posições perdedoras até restar apenas $1$ bolinha.

### 2. Nim Clássico com Três Pilhas — Versão Normal (O Último Ganha)

Dadas três pilhas com quantidades $(p_1, p_2, p_3)$, cada participante escolhe **uma única pilha** por turno e retira quantas bolinhas desejar dela (no mínimo $1$), vencendo quem retirar a última bolinha do tabuleiro.

A estratégia ótima é descrita pelo **Teorema de Bouton** por meio da **Soma de Nim (*Nim-sum*)**, calculada pela operação binária **OU exclusivo (XOR, $\oplus$)**:

$$S = p_1 \oplus p_2 \oplus p_3$$

- **Posição perdedora ($S = 0$):** qualquer movimento válido a partir de uma configuração com $S = 0$ resulta necessariamente em uma nova configuração com $S' \neq 0$.
- **Posição vencedora ($S \neq 0$):** existe sempre ao menos uma pilha $p_i$ tal que $p_i \oplus S < p_i$. Retirando exatamente $p_i - (p_i \oplus S)$ bolinhas dessa pilha, o jogador devolve o tabuleiro ao oponente com soma de Nim igual a zero, garantindo a vitória sob jogo ótimo.

---

## Arquivos e Ferramentas do Repositório

### 1. Página Inicial (`index.html`)
Portal de entrada publicado no GitHub Pages que apresenta as regras das duas variantes do Jogo do Nim e direciona para as aplicações online no Streamlit, sem antecipar as estratégias vencedoras (incluindo um aviso prévio antes do link para a página de fundamentos matemáticos).

### 2. Fundamentos Matemáticos (`fundamentos.html`)
Página didática complementar com renderização LaTeX (KaTeX) contendo a análise matemática completa de ambas as variantes: posições-$\mathcal{P}$ e posições-$\mathcal{N}$, aritmética modular e invariante de soma, representação binária, Teorema de Bouton, exemplos resolvidos e quadro comparativo.

### 3. Jogo do Nim Simples — Uma Pilha (`streamlit_app.py`)
Aplicação web interativa em Streamlit voltada para a introdução à estratégia vencedora via aritmética modular (**O Último Perde**):
- Permite configurar o número inicial de bolinhas da pilha (de $2$ a $100$, padrão $27$) e o limite máximo de retirada por jogada (de $1$ a $10$, padrão $4$).
- Oferece os modos **Um Jogador vs Bot** e **Dois Jogadores**.
- No modo contra o Bot, dispõe de três níveis de dificuldade — **Fácil** (30% de jogadas ótimas), **Médio** (60%) e **Difícil** (100%) — e sorteio inicial de cara ou coroa para definir quem escolhe o jogador inicial (quando o Bot vence o sorteio, utiliza o critério $(N - 1) \equiv 0 \pmod{M + 1}$ para decidir se começa ou cede a vez).

**Como executar:**
```bash
streamlit run streamlit_app.py
```

### 4. Jogo do Nim Clássico — Três Pilhas (`nim3.py`)
Aplicação web interativa em Streamlit que implementa a versão tradicional com múltiplas pilhas (**O Último Ganha**), explorando a soma binária (*Nim-sum*):
- Permite configurar individualmente a quantidade inicial de bolinhas em cada uma das **3 pilhas** (de $0$ a $20$ por pilha, padrão `5`, `3` e `1`).
- Em cada turno, o jogador escolhe uma pilha disponível e retira quantas bolinhas quiser dela, com visualização gráfica das três pilhas em colunas.
- Oferece os modos **Contra o Bot** e **Dois Jogadores**, com barra lateral contendo as regras e botão de reinício.
- No modo contra o Bot, conta com três níveis de dificuldade — **Fácil** (20% de precisão na jogada ótima), **Médio** (60%) e **Difícil** (100%) — além de sorteio de moeda em que o Bot analisa $p_1 \oplus p_2 \oplus p_3$ para decidir estrategicamente se começa a partida ou convida o adversário a começar.

**Como executar:**
```bash
streamlit run nim3.py
```

### Pré-requisito para execução local
Para rodar qualquer uma das aplicações Streamlit localmente, é necessário ter Python e Streamlit instalados:
```bash
pip install streamlit
```

---

## Autoria

Elaborado por **Alex Jordane**, em colaboração com Inteligência Artificial (Gemini).
