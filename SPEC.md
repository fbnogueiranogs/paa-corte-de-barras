# Spec — Experimento 7.1: Corte de Barras

Análise de Algoritmos · Programação Dinâmica · Tema 7.1 · Trabalho individual

## 1. Objetivo

Comparar experimentalmente três algoritmos para o problema do corte de barras, medindo
como o tempo de execução cresce com o tamanho da barra `n` e verificando a qualidade das
respostas:

| Id | Algoritmo | Garante ótimo? | Complexidade esperada |
|----|-----------|----------------|------------------------|
| `guloso` | Guloso ingênuo: sempre corta o pedaço de maior razão preço/tamanho que ainda cabe | Não | O(n log n) |
| `forca_bruta` | Recursão ingênua que testa todas as formas de cortar | Sim | O(2ⁿ) |
| `pd_memo` | Programação dinâmica recursiva com memoização | Sim | O(n²) |

**Problema.** Dada uma barra de tamanho `n` e uma tabela de preços `p[1..n]`, encontrar o
maior valor obtido cortando a barra em pedaços inteiros (inclusive não cortar) e **quais
cortes** produzem esse valor.

## 2. Entregável

- Um notebook Jupyter: `experimento_7_1_corte_de_barras.ipynb`, nesta pasta.
- Salvo **já executado**, com todas as saídas, tabelas e gráficos visíveis (a especificação
  exige que os resultados possam ser lidos sem rodar o código).
- Compatível com Google Colab: só bibliotecas que já vêm no Colab
  (`numpy`, `pandas`, `matplotlib`) + biblioteca padrão.
- Texto do notebook em português, tom de relatório de aluno (direto, sem floreio).
- Link do vídeo no YouTube fica num campo reservado no topo, preenchido depois.

## 3. Padrões de código

| Item | Padrão |
|------|--------|
| Linguagem | Python 3.10+ |
| Nomes | `snake_case` em português (`gerar_precos`, `corte_guloso`) |
| Tipagem | type hints nas assinaturas públicas |
| Docstrings | uma linha dizendo o que faz + complexidade |
| Aleatoriedade | sempre via `random.Random(seed)` local; nunca o `random` global |
| Semente global | `SEED = 2026`, declarada na célula de configuração |
| Cronômetro | `time.perf_counter()` |
| Recursão | `sys.setrecursionlimit(20_000)` na configuração |
| Constantes | em MAIÚSCULAS numa única célula de parâmetros |

### 3.1 Representação da entrada

- Tabela de preços: `list[int]` com `p[0] = 0` e `p[i]` = preço do pedaço de tamanho `i`.
  O tamanho da barra é `n = len(p) - 1`.
- Preços inteiros positivos (evita comparações com ponto flutuante na verificação).

### 3.2 Contrato único dos algoritmos

Todos os algoritmos têm a mesma assinatura e o mesmo tipo de retorno:

```python
def algoritmo(p: list[int], n: int) -> tuple[int, list[int]]:
    """Retorna (valor_total, cortes), onde cortes é a lista de tamanhos dos pedaços."""
```

Invariantes que **toda** resposta deve respeitar (checados por `solucao_valida`):

1. `sum(cortes) == n`
2. `all(1 <= c <= n for c in cortes)`
3. `sum(p[c] for c in cortes) == valor_total`

Desempate: quando dois cortes empatam no valor, fica o primeiro encontrado (menor tamanho
de primeiro pedaço). Os cortes de `forca_bruta` e `pd_memo` podem diferir entre si; só o
valor precisa ser igual.

### 3.3 Detalhes de cada algoritmo

- **`corte_guloso`**: ordena os tamanhos por `(p[i]/i, i)` decrescente uma única vez e
  percorre a lista pegando `resto // i` cópias de cada tamanho que ainda cabe. É equivalente
  a "escolher repetidamente o melhor custo-benefício que cabe", porque o conjunto de
  tamanhos que cabem só diminui. Sempre termina, pois o tamanho 1 existe.
- **`corte_forca_bruta`**: `r(n) = max_{1≤i≤n} p[i] + r(n-i)`, sem cache, devolvendo
  também a lista de cortes.
- **`corte_pd_memo`**: mesma recorrência, com vetor `memo[0..n]` e vetor `escolha[0..n]`
  (primeiro corte ótimo). Os cortes são reconstruídos seguindo `escolha` a partir de `n`.

## 4. Geração das entradas

```python
def gerar_precos(n: int, rng: random.Random) -> list[int]:
    # p[i] = max(1, round(i * U(1, 3)))
```

- Modelo de preços definido (decisão do autor): `p[i] = i × U(1, 3)`, arredondado.
- O preço é proporcional ao tamanho com um fator aleatório por pedaço. Assim nenhum tamanho
  domina de forma trivial e o guloso erra em parte dos casos, o que torna a comparação
  interessante.
- Cada instância vem de uma semente derivada: `rng = random.Random(SEED * 1_000_003 + n * 100 + k)`,
  com `k = 0..9`. Isso garante que **todos os algoritmos recebem exatamente as mesmas
  entradas** e que o experimento é reproduzível.
- Caso de controle fixo: a tabela clássica do CLRS
  `p = [0, 1, 5, 8, 9, 10, 17, 17, 20, 24, 30]`, com ótimos conhecidos
  (`r(4) = 10`, `r(10) = 30`). Serve de teste unitário e mostra o guloso falhando em `n = 4`
  (guloso dá 9, ótimo é 10).

## 5. Desenho experimental

O força-bruta é exponencial, então o experimento tem duas faixas:

| Experimento | Algoritmos | Tamanhos `n` | Instâncias por `n` | Total de entradas |
|-------------|------------|--------------|--------------------|-------------------|
| **A — faixa pequena** | os três | 1, 2, …, 20 | 10 | 200 |
| **B — faixa grande** | `guloso`, `pd_memo` | 15, 30, …, 1500 (100 tamanhos) | 10 | 1000 |

- Limite de 20 no A: com ~2²⁰ chamadas por instância o força-bruta ainda roda em segundos.
- Limite de 1500 no B (decisão do autor): a PD recursiva em Python puro faz ~n²/2 chamadas,
  ~1,1 milhão por instância em n = 1500. Passo de 15 para manter 100 tamanhos igualmente
  espaçados. Se o tempo total passar de ~15 min no Colab, manter o teto de 1500 e
  aumentar o passo para 30 (50 tamanhos).
- Parâmetros (`N_PEQUENO_MAX`, `N_GRANDE`, `INSTANCIAS = 10`) ficam na célula de parâmetros.

### 5.1 Medição de tempo

- Função `cronometrar(f, p, n)` com repetição adaptativa: roda `f` 1, 2, 4, … vezes até o
  bloco somar ≥ 2 ms e devolve tempo total / repetições. Isso evita que algoritmos rápidos
  (guloso, `n` pequeno) fiquem só com ruído do relógio.
- O tempo de cada `n` é a **média das 10 instâncias**; guardar também o desvio padrão.
- Geração de entrada e verificação ficam **fora** do trecho cronometrado.
- Coleta de lixo desligada durante a medição (`gc.disable()` / `gc.enable()`).
- Cada bloco é medido `REPETICOES = 3` vezes e fica o **menor** tempo (prática do `timeit`).
- Os tamanhos de cada experimento são executados em **ordem embaralhada** (semente `SEED`).
  Motivo: na primeira execução, em ordem crescente, a máquina desacelerou perto de
  n ≈ 1290 e criou um degrau artificial nas duas curvas, inflando as inclinações do
  log-log (PD 2,37, guloso 1,47). Embaralhar transforma esse tipo de oscilação em ruído
  espalhado.

### 5.2 Estrutura dos resultados

Um `DataFrame` longo por experimento, uma linha por (algoritmo, n, instância):

| coluna | tipo | descrição |
|--------|------|-----------|
| `experimento` | str | `"A"` ou `"B"` |
| `algoritmo` | str | `guloso`, `forca_bruta`, `pd_memo` |
| `n` | int | tamanho da barra |
| `instancia` | int | 0..9 |
| `valor` | int | valor retornado |
| `cortes` | str | cortes, ex. `"2+2+3"` |
| `tempo_s` | float | tempo médio por execução |
| `valida` | bool | resultado de `solucao_valida` |

Os DataFrames também são salvos em `resultados_A.csv` e `resultados_B.csv` nesta pasta.

## 6. Verificação de corretude

Obrigatória, com `assert` (o notebook para se algo falhar) e um resumo impresso:

1. **Testes unitários** com a tabela do CLRS para `n = 1..10`, nos três algoritmos.
2. **Validade**: toda resposta de todo algoritmo passa em `solucao_valida`.
3. **Concordância dos ótimos (A)**: `valor(forca_bruta) == valor(pd_memo)` em todas as 200
   entradas.
4. **Dominância**: `valor(pd_memo) >= valor(guloso)` em todas as entradas de A e B.

## 7. Qualidade do guloso

Para cada entrada de A e B:

- `diferenca_abs = valor_otimo − valor_guloso`
- `gap_pct = 100 × (valor_otimo − valor_guloso) / valor_otimo`

Reportar:

- média e desvio padrão de `gap_pct` e de `diferenca_abs` (geral e por `n`);
- percentual de instâncias em que o guloso acertou o ótimo;
- maior gap observado, com a instância e os dois conjuntos de cortes lado a lado.

## 8. Gráficos

Padrão visual: `matplotlib`, figura 9×5, eixo x = tamanho `n`, eixo y = tempo médio (s),
legenda com nome do algoritmo, grade leve, título descritivo, mesma cor por algoritmo em
todos os gráficos (`guloso` verde, `forca_bruta` vermelho, `pd_memo` azul). Faixa sombreada
= ± 1 desvio padrão quando fizer sentido.

| # | Gráfico | Por quê |
|---|---------|---------|
| G1 | Exp. A: tempo × n, três algoritmos, eixo y em log | mostra a explosão do força-bruta |
| G2 | Exp. A: `T(n+1)/T(n)` do força-bruta | deve ficar perto de 2 (crescimento 2ⁿ) |
| G3 | Exp. B: tempo × n, guloso e PD, eixos lineares | gráfico principal pedido na especificação |
| G4 | Exp. B: log-log com reta ajustada e inclinação na legenda | PD ≈ 2, guloso ≈ 1 |
| G5 | Gap do guloso (%) × n, média ± desvio | quão longe o guloso fica do ótimo |
| G6 | Histograma do gap (%) | distribuição dos erros do guloso |

## 9. Estrutura do notebook

1. **Título e identificação** — tema 7.1, autor (trabalho individual; nome preenchido
   pelo aluno), link do vídeo (campo reservado).
2. **O problema** — contexto, definição formal, recorrência.
3. **Configuração** — imports, semente, parâmetros.
4. **Implementações** — os três algoritmos + `solucao_valida`, cada um com explicação curta.
5. **Testes com a tabela do CLRS** — incluindo o contraexemplo do guloso.
6. **Geração de entradas** — `gerar_precos` e exemplo impresso.
7. **Medição** — `cronometrar` e laços dos experimentos A e B.
8. **Verificação** — checks da seção 6 e resumo.
9. **Resultados de tempo** — G1 a G4 + tabela resumo.
10. **Qualidade do guloso** — estatísticas da seção 7, G5, G6, pior caso.
11. **Discussão** — leitura dos resultados com os números obtidos.
12. **Conclusão.**

## 10. Critérios de aceite

- [ ] Notebook roda do início ao fim sem erro (`Kernel → Restart & Run All`).
- [ ] Todos os `assert` da seção 6 passam.
- [ ] Os três algoritmos retornam valor **e** cortes.
- [ ] Mesmas entradas para todos os algoritmos (sementes da seção 4).
- [ ] ≥ 10 instâncias por tamanho; ~100 tamanhos no experimento B.
- [ ] Média e desvio padrão do ganho da PD sobre o guloso apresentados.
- [ ] Gráficos G1–G6 visíveis no arquivo salvo.
- [ ] Discussão cita os números reais do experimento, não valores genéricos.
- [ ] Tempo total de execução ≤ ~15 min no Colab.

## 11. Fora do escopo

- PD iterativa (bottom-up): é do tema 7.2.
- Otimizações de baixo nível (Numba, Cython, vetorização), para que a comparação reflita
  os algoritmos e não truques de implementação.
- Vídeo do YouTube: o notebook só reserva o campo para o link.
