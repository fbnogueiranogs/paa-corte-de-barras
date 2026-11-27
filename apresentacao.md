# Roteiro da apresentação: Experimento 7.1, Corte de Barras

Material de apoio para montar os slides e gravar o vídeo do YouTube (e para uma eventual
apresentação em sala). Cada slide tem: **o que colocar**, **figura** (quando houver) e
**fala**, um texto de apoio para falar com suas palavras, não para ler.

- Duração alvo: **10 a 12 minutos**, 14 slides.
- Figuras prontas em [figuras/](figuras/), exportadas do notebook.
- Os números são da execução salva no notebook. Se rodar de novo, confira os tempos absolutos.
  As razões e inclinações quase não mudam.

---

## Slide 1: Título  *(~20 s)*

**Conteúdo**
- Experimento 7.1: Corte de Barras
- Guloso × Força bruta × Programação dinâmica com memoização
- Análise de Algoritmos · seu nome · link do notebook (Colab/GitHub)

**Fala**
> Neste vídeo eu apresento o experimento 7.1, o problema do corte de barras. Comparei três
> algoritmos: um guloso, uma força bruta e uma programação dinâmica com memoização. Medi
> quanto tempo cada um leva conforme a barra cresce e se as respostas estão certas.

---

## Slide 2: O problema  *(~45 s)*

**Conteúdo**
- Uma empresa vende barras metálicas; cada tamanho de pedaço tem um preço.
- **Entrada:** tamanho `n` e tabela de preços `p[1..n]`.
- **Saída:** o maior valor possível **e os cortes** que levam a ele.
- Pequeno exemplo visual: uma barra de 4 cortada de formas diferentes (4 | 3+1 | 2+2 | 1+1+2 …).

**Fala**
> A pergunta é simples: como cortar a barra para faturar o máximo? O preço não é
> exatamente proporcional ao tamanho, então às vezes dois pedaços pequenos valem mais que um grande.
> A especificação pede o valor máximo e também os cortes, então todos os meus algoritmos
> devolvem as duas coisas.

---

## Slide 3: Recorrência e por que PD funciona  *(~1 min)*

**Conteúdo**
- $r_0 = 0,\quad r_n = \max_{1 \le i \le n}\,(p_i + r_{n-i})$
- **Subestrutura ótima:** o resto de uma solução ótima também é ótimo.
- **Subproblemas sobrepostos:** só existem `n+1` subproblemas, mas a recursão ingênua os
  resolve muitas vezes.
- Espaço de busca: **2ⁿ⁻¹** formas de cortar (n = 20 → mais de 500 mil).

**Fala**
> A ideia é escolher o primeiro pedaço, de tamanho i, e resolver o resto da melhor forma.
> Testo todos os i e fico com o maior. Isso funciona porque o resto de uma solução ótima
> também tem que ser ótimo. E o problema tem muita repetição: são só n+1 subproblemas
> diferentes, mas a recursão direta resolve cada um várias vezes. É aí que entra a PD.

---

## Slide 4: Os três algoritmos  *(~1 min)*

**Conteúdo** (tabela)

| Algoritmo | Ideia | Ótimo? | Complexidade |
|---|---|---|---|
| Guloso | corta sempre o pedaço de maior preço/tamanho que cabe | não | O(n log n) |
| Força bruta | aplica a recorrência sem guardar nada | sim | O(2ⁿ) |
| Programação Dinâmica (PD) com memoização | mesma recorrência, guarda cada rₖ em `memo[]` | sim | O(n²) |

- A PD guarda também `escolha[k]` (primeiro corte ótimo) para reconstruir os cortes.

**Fala**
> O guloso olha a razão preço por tamanho e sempre pega o pedaço mais rentável que cabe.
> É rápido, mas não garante o ótimo. A força bruta testa tudo: sempre acerta, mas o tempo
> dobra a cada unidade a mais de barra. A programação dinâmica, que vou chamar de PD daqui
> em diante, usa a mesma recorrência, só que guarda cada
> resultado na primeira vez que calcula. Cada subproblema é resolvido uma vez só, e isso
> derruba o tempo para n ao quadrado. Para devolver os cortes, guardo também qual foi o
> primeiro pedaço ótimo de cada tamanho e depois sigo essa trilha.

---

## Slide 5: O guloso falha, exemplo do livro  *(~45 s)*

**Conteúdo**
- Tabela do CLRS: `p = 1, 5, 8, 9, 10, 17, 17, 20, 24, 30`
- n = 4: melhor razão é o tamanho 3 (8/3 ≈ 2,67)
  - **Guloso:** 3 + 1 → 8 + 1 = **9**
  - **Ótimo:** 2 + 2 → 5 + 5 = **10**
- Força bruta e PD acertam os 10 ótimos conhecidos da tabela.

**Fala**
> Antes do experimento, testei tudo na tabela clássica do livro do Cormen. A força bruta e
> a PD acertaram os dez valores conhecidos. Já o guloso erra logo em n igual a 4: pega o
> pedaço de 3 porque ele tem a melhor razão, sobra 1, e fecha com 9. O ótimo é cortar em
> 2 mais 2 e ganhar 10. A escolha que parece melhor no momento deixa uma sobra que vale pouco.

---

## Slide 6: Metodologia  *(~1 min)*

**Conteúdo**
- Preços: $p_i = \text{round}(i \cdot U(1,3))$, proporcional ao tamanho com ruído.
- Semente por instância (`n`, `k`) → **todos os algoritmos recebem as mesmas entradas**, reproduzível.
- **Experimento A:** n = 1…20, os 3 algoritmos, 10 instâncias por n (200 entradas).
- **Experimento B:** n = 15, 30, …, 1500 (100 tamanhos), guloso e PD, 10 instâncias (1000 entradas).
- Medição: repetição adaptativa (bloco ≥ 2 ms), menor de 3 blocos, coletor de lixo
  desligado, tamanhos em ordem embaralhada.

**Fala**
> Os preços crescem com o tamanho, mas com ruído, para que o guloso às vezes acerte e às
> vezes erre. Cada entrada vem de uma semente fixa, então os três algoritmos rodam nas
> mesmas tabelas e qualquer um pode reproduzir. Dividi em dois experimentos porque a força
> bruta é exponencial: no A ela participa até n igual a 20; no B, só guloso e PD, até
> 1500. Cada tamanho tem dez instâncias, e o tempo que vou mostrar nos resultados para
> cada n é a média dessas dez execuções.

---

## Slide 7: Força bruta explode  *(~45 s)*

**Figura:** [figuras/g1_expA_tempo_log.png](figuras/g1_expA_tempo_log.png)

**Conteúdo**
- Eixo y em log: 2ⁿ vira uma reta.
- n = 20: força bruta ≈ **0,56 s** contra **0,07 ms** da PD.

**Fala**
> Aqui o eixo vertical está em escala log. Nessa escala uma exponencial vira reta, e é
> exatamente o que a força bruta faz. Até n igual a 3 os três ficam na casa de poucos
> microssegundos; a partir de 4 ela se descola. Em n igual a 20 ela leva meio segundo, e a PD menos de um décimo de milissegundo.

---

## Slide 8: A assinatura do 2ⁿ  *(~30 s)*

**Figura:** [figuras/g2_razao_forca_bruta.png](figuras/g2_razao_forca_bruta.png)

**Conteúdo**
- Razão $T(n+1)/T(n)$ ≈ **2,0** (média para n ≥ 10).
- Extrapolação: n = 30 ≈ 10 min; n = 50 ≈ 19 anos.

**Fala**
> Se o tempo é 2 elevado a n, cada unidade a mais dobra o tempo. A razão medida ficou em
> 2,0. Extrapolando, uma barra de 30 já levaria uns dez minutos, e uma de 50, cerca de
> 19 anos. Por isso ela fica fora do experimento grande.

---

## Slide 9: Gráfico principal, guloso × PD  *(~1 min)*

**Figura:** [figuras/g3_expB_tempo_linear.png](figuras/g3_expB_tempo_linear.png)

**Conteúdo**
- PD: parábola, ≈ **0,44 s** em n = 1500.
- Guloso: ≈ **2 ms** em n = 1500, mais de **200× mais rápido**.
- Painel de baixo: guloso na escala dele (ms).

**Fala**
> Este é o gráfico que a especificação pede: tamanho no eixo horizontal, tempo médio no
> vertical. A PD desenha uma parábola, como esperado de n ao quadrado. O guloso fica
> colado no zero nessa escala, por isso coloquei um segundo painel só com ele, em
> milissegundos. Em 1500, a PD leva quase meio segundo e o guloso uns 2 milissegundos.

---

## Slide 10: Confirmando os expoentes  *(~45 s)*

**Figura:** [figuras/g4_expB_loglog.png](figuras/g4_expB_loglog.png)

**Conteúdo**
- Log-log: inclinação = expoente.
- PD: **2,12** (teoria: 2) · Guloso: **1,12** (teoria: n log n, um pouco acima de 1).

**Fala**
> Em escala log-log, uma função n elevado a k vira uma reta de inclinação k. Ajustei uma
> reta para cada algoritmo: a PD deu 2,1 e o guloso 1,1. Os dois batem com a teoria. O
> pequeno excesso da PD é comum em Python: com n grande, os vetores e a pilha de recursão
> provavelmente deixam de caber tão bem na cache do processador.

---

## Slide 11: Quanto o guloso perde  *(~1 min)*

**Figura:** [figuras/g5_gap_por_n.png](figuras/g5_gap_por_n.png)

**Conteúdo**
- gap% = 100 · (ótimo − guloso) / ótimo

| | Acertou o ótimo | Gap médio ± desvio |
|---|---|---|
| A (n ≤ 20) | 93% | 0,33% ± 1,36% |
| B (n até 1500) | 62% | 0,080% ± 0,26% |
| Geral | **67,2%** | **0,12% ± 0,61%** |

- Com n maior: **acerta menos**, mas o **erro relativo encolhe**.
- Perda absoluta média ≈ 1 unidade de preço em toda a faixa; valor ótimo ≈ 470 → 4070.

**Fala**
> A especificação pede média e desvio de quanto a PD é melhor. No geral, o guloso acertou
> o ótimo em dois terços das entradas e ficou em média 0,12% abaixo. O interessante é a
> tendência: com barras maiores ele acerta menos vezes, mas erra por menos. Medi isso: em
> média o guloso perde só cerca de 1 unidade de preço por barra, e isso quase não muda de
> n igual a 15 até 1500. Já o valor ótimo cresce junto com n, de uns 470 para uns 4070.
> Uma perda fixa sobre um total cada vez maior vira um erro relativo cada vez menor. E com
> mais tamanhos disponíveis, quase sempre existe algum pedaço com razão perto da máxima
> para completar a sobra, então a perda continua pequena.

---

## Slide 12: Distribuição e pior caso  *(~45 s)*

**Figura:** [figuras/g6_histograma_gap.png](figuras/g6_histograma_gap.png)

**Conteúdo**
- A maioria das entradas tem gap zero ou quase zero.
- Pior caso: **n = 8**, gap de **9,52%**
  - PD: 3 + 5 = **21**
  - Guloso: 3 + 3 + 2 = **19**

**Fala**
> O histograma mostra que a maior parte dos casos fica em zero ou muito perto. Mas o pior
> caso chegou a quase 10%: numa barra de 8, o guloso pegou duas vezes o pedaço de 3 e
> fechou com um de 2, somando 19. A PD achou 3 mais 5, que dá 21. É o mesmo padrão do
> exemplo do livro.

---

## Slide 13: Uma lição sobre medir tempo  *(~40 s)*

**Conteúdo**
- 1ª execução (ordem crescente de n): degrau nas duas curvas perto de n ≈ 1290.
- Causa: a máquina desacelerou, não o algoritmo. Inclinações infladas: PD 2,37 / guloso 1,47.
- Correção: **ordem embaralhada** + **menor de 3 blocos** → PD 2,12 / guloso 1,12.
- *(opcional: mostrar o gráfico antigo com o degrau, se quiser guardar uma captura)*

**Fala**
> Uma coisa que aprendi: na primeira execução, os dois algoritmos deram um salto juntos
> perto de n igual a 1290. Não tem explicação algorítmica para isso; foi o computador
> ficando mais lento. Isso distorceu os expoentes. Embaralhei a ordem dos tamanhos e passei
> a usar o menor de três medições. A curva ficou limpa. Gráfico de tempo também mede o
> computador, não só o algoritmo.

---

## Slide 14: Conclusão  *(~45 s)*

**Conteúdo**
- **Força bruta:** exponencial; só serve para n pequeno, mas foi o gabarito da PD.
- **PD com memoização:** sempre ótima, com os cortes, em O(n²); viável para milhares.
- **Guloso:** quase instantâneo e perto do ótimo neste modelo de preços, mas **sem garantia**
  (errou em 1/3 dos casos, até 9,5%).
- Na prática: se o valor importa, PD. Guloso só se o tempo de resposta for crítico.

**Fala**
> Resumindo: os três se comportaram como a teoria prevê. A força bruta é inviável além de
> barras pequenas, mas serviu para validar a PD. A PD sempre acha o ótimo e os cortes, e
> continua rápida para milhares de unidades. O guloso é muito rápido e, com esses preços,
> fica perto do ótimo, mas não garante nada. Numa empresa que corta milhares de barras,
> essa diferença vira dinheiro, então eu ficaria com a PD. Obrigado.

---

## Perguntas prováveis (preparo para apresentação em sala)

**Por que a PD é O(n²) e não O(n)?**
São n+1 subproblemas, mas resolver rₖ exige testar k cortes. Somando: 1 + 2 + … + n = n(n+1)/2.

**Qual a diferença entre memoização e PD iterativa?**
Mesma recorrência e mesma complexidade. A memoizada é top-down (recursiva, resolve só o
que precisa); a iterativa é bottom-up (preenche a tabela de 0 a n, sem recursão). A
recursiva chega a profundidade n na pilha; por isso aumentei o limite de recursão do Python.

**Por que a força bruta é 2ⁿ?**
O número de chamadas segue T(n) = 1 + T(0) + T(1) + … + T(n−1), que resolve para 2ⁿ. Isso
corresponde às 2ⁿ⁻¹ formas de cortar: decidir "corta ou não" em cada uma das n−1 posições.

**O guloso sempre erra pouco?**
Não, depende dos preços. Aqui o preço é proporcional ao tamanho com ruído, então trocar um
pedaço por outro custa pouco. Com outra tabela o erro relativo pode ser maior: na do livro
ele já perde 10% em n = 4. E em nenhum caso há garantia.

**Como você garante que a comparação foi justa?**
Mesmas entradas para todos (semente por instância), 10 instâncias por tamanho, geração e
verificação fora do cronômetro, coletor de lixo desligado, menor de 3 medições e ordem
embaralhada dos tamanhos.

**Por que o gap percentual diminui com n?**
A perda absoluta do guloso fica em torno de 1 unidade de preço em toda a faixa (0,7 a 1,3
em média), enquanto o valor ótimo cresce linearmente (≈ 470 a 4070). Atenção: a sobra em si
cresce com n (média de 20 para 143 unidades); o que não cresce é quanto se perde nela,
porque com muitos tamanhos sempre há pedaços de razão perto da máxima para completá-la.

**Como os cortes são reconstruídos?**
`escolha[k]` guarda o primeiro pedaço ótimo da barra de tamanho k. Partindo de n: anoto
escolha[n], passo para n − escolha[n] e repito até zero. Custa O(n).

---

## Dicas para o vídeo

- Mostre o notebook rodando ou rolando por 20 a 30 s (células de verificação com "OK"),
  porque comprova que é código seu e funcionando.
- No slide 9, aponte com o cursor a parábola e o painel do guloso.
- Suba no **YouTube** (não Google Drive, que tem penalidade de −3 pontos) e cole o link no
  cabeçalho do notebook.
