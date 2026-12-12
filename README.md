# ROTEIRO DE AULA ASSÍNCRONA 12/12/2026: ESTRUTURAS DE DADOS (DO BÁSICO AO AVANÇADO)

**INSTITUIÇÃO:** Escola do Futuro de Goiás (EFG) José Luiz Bittencourt / UFG  
**CURSO:** Técnico em Desenvolvimento Web e Mobile  
**COMPONENTE:** Fundamentos Matemáticos da Computação / Algoritmos  
**PROFESSORA:** Stela  
**TEMPO SUGERIDO:** Até 2 horas e 30 minutos (faça no seu ritmo)  
**ENVIO DA ATIVIDADE:** Por e-mail para **stela.edu@outlook.com**  

---
Vimos a **indução matemática** e como ela ajuda a provar que uma regra funciona para vários casos. A **indução matemática** dá o raciocínio de "caso inicial + avanço seguro" que sustenta a **recursão**, a **organização recursiva de estruturas** e a **garantia de que algoritmos funcionam**. Agora, vamos dar o próximo passo e entender **algoritmos e estruturas de dados**, começando por formas simples de organizar informações e chegando a árvores e grafos.
## O QUE VOCÊ VAI APRENDER NESTA AULA

* **1 (BÁSICO):** Guardar e organizar dados usando **Pilha**, **Fila** e **Recursão**.
* **2 (INTERMEDIÁRIO):** Entender **Árvores Binárias** e como buscar dados com **Árvore Binária de Busca (BST)**.
* **3 (AVANÇADO):** Conhecer **Grafos** e percorrer caminhos com **BFS** e **DFS**.

---

## COMO FAZER ESTA AULA (4 PASSOS)

| PASSO       | O QUE FAZER                                        | TEMPO ESTIMADO |
| :---------- | :------------------------------------------------- | :------------- |
| **PASSO 1** | Assistir aos vídeos curtos e testar nas animações  | ~40 minutos    |
| **PASSO 2** | Responder às 6 perguntas                           | ~45 minutos    |
| **PASSO 3** | Completar o código em Python e rodar no computador | ~45 minutos    |
| **PASSO 4** | Enviar tudo por e-mail para a professora           | ~15 minutos    |

---

## PASSO 1: ASSISTIR AOS VÍDEOS E TESTAR NAS ANIMAÇÕES (~40 MINUTOS)

Faça um bloco de cada vez. Não precisa ter pressa.

### BLOCO 1: BÁSICO — PILHA, FILA E RECURSÃO (~13 MINUTOS)

* **VÍDEO 1 — PILHA X FILA:** Assista aos primeiros 5 minutos para ver a diferença entre pilha e fila.  
  * **Link:** http://www.youtube.com/watch?v=BAHdhifZLws
* **VÍDEO 2 — RECURSIVIDADE:** Assista aos primeiros 5 minutos para entender como uma função chama a si mesma.  
  * **Link:** http://www.youtube.com/watch?v=qUe36p4P2CI
    
**VEJA TAMBÉM:**
* **ANIMAÇÕES INTERATIVAS (CLIQUE E VEJA FUNCIONAR NA TELA):**
  * **Recursão:** https://coddy.tech/visualize/pt/core-concepts/recursion
  * **Pilha (Stack):** https://coddy.tech/visualize/pt/data-structures/stack
  * **Fila (Queue):** https://coddy.tech/visualize/pt/data-structures/queue

---

### BLOCO 2: INTERMEDIÁRIO — ÁRVORES BINÁRIAS E BST (~13 MINUTOS)

* **VÍDEO 3 — ÁRVORES BINÁRIAS:** Assista completo (10 min). É visual e fácil de acompanhar.  
  * **Link:** http://www.youtube.com/watch?v=D48V-yGNrN0
* **VÍDEOS EXTRAS (USE APENAS SE FICAR COM DÚVIDA):**
  * **Percursos na Árvore:** http://www.youtube.com/watch?v=T4okc8dDlek
  * **Árvore de Busca (BST):** http://www.youtube.com/watch?v=XZ0MEDhb4oE
* **ANIMAÇÕES INTERATIVAS:**
  * **Árvore Binária:** https://coddy.tech/visualize/pt/data-structures/binary-tree
  * **Árvore de Busca (BST):** https://coddy.tech/visualize/pt/data-structures/binary-search-tree

---

### BLOCO 3: AVANÇADO — GRAFOS, BFS E DFS (~14 MINUTOS)

* **VÍDEO 4 — GRAFOS EM 12 MINUTOS:** Assista aos primeiros 7 minutos para ver o que são pontos (vértices) e ligações (arestas).  
  * **Link:** http://www.youtube.com/watch?v=4W8bTrDmpck
* **VÍDEO 5 — DFS E BFS:** Assista aos primeiros 4 minutos para ver a diferença entre os dois tipos de busca.  
  * **Link:** http://www.youtube.com/watch?v=MtIKYXC-sn8
* **ANIMAÇÕES INTERATIVAS:**
  * **Busca em Profundidade (DFS):** https://coddy.tech/visualize/pt/graph-algorithms/depth-first-search
  * **Busca em Largura (BFS):** https://coddy.tech/visualize/pt/graph-algorithms/breadth-first-search

---

## PASSO 2: RESPONDER ÀS 6 PERGUNTAS (~45 MINUTOS)

Você pode escrever as respostas no **caderno** (e tirar uma foto legível) ou digitar direto no **corpo do e-mail**. Responda com frases simples e claras.

### NÍVEL BÁSICO

**1. PILHA OU FILA?**  
Veja estas duas situações no celular:
* **Situação A:** Você aperta o botão **Voltar** para ir para a última tela que abriu.
* **Situação B:** Você recebe várias **mensagens** e o sistema atende primeiro a que chegou antes.

Qual situação usa **Pilha** e qual usa **Fila**? Explique em 1 frase curta.

---

**2. REGRA DE PARADA NA RECURSÃO**  
Na recursão, uma função chama a si mesma várias vezes.  
O que acontece se esquecermos de colocar uma **regra de parada** (o "caso base")?

---

### NÍVEL INTERMEDIÁRIO

**3. PARTES DE UMA ÁRVORE**  
Observe uma árvore binária na animação.  
Explique com palavras simples o que é a **Raiz** e o que é uma **Folha**.

---

**4. ORGANIZAÇÃO NA ÁRVORE DE BUSCA (BST)**  
Na Árvore Binária de Busca (BST), os números seguem uma regra:  
Os números **menores** ficam de qual lado (esquerda ou direita)? E os números **maiores**?

---

### NÍVEL AVANÇADO

**5. GRAFO EM PYTHON**  
Considere 3 pontos: **A**, **B** e **C**.
* De **A** saem ligações para **B** e **C**.
* De **B** sai ligação para **C**.
* De **C** não sai ligação para nenhum ponto.

Complete o dicionário abaixo com os vizinhos de cada ponto:
```python
grafo = {
    "A": [ ... ],
    "B": [ ... ],
    "C": [ ... ]
}
```

---

**6. ESTRUTURA AUXILIAR DE DFS E BFS**  
Para percorrer um grafo, temos **DFS** (aprofunda primeiro) e **BFS** (explora por camadas).  
Qual delas costuma usar **Fila** e qual delas costuma usar **Pilha**?

---

## PASSO 3: DESAFIO EM CÓDIGO PYTHON (~45 MINUTOS)

Abra o Python no seu computador, copie o código abaixo e preencha **apenas** os trechos marcados com `# COMPLETE AQUI`.

> **ORIENTAÇÃO:** Leia o comentário logo acima de cada `# COMPLETE AQUI`. Ele indica o que você deve escrever.

```python
from collections import deque

# ==========================================================
# PARTE 1: BÁSICO (Pilha, Fila e Recursão)
# ==========================================================

# 1A. Pilha (último que entra é o primeiro que sai)
pilha_telas = ["Inicio", "Perfil", "Configuracoes"]
# COMPLETE AQUI: use pilha_telas.pop() para remover a última tela
ultima_tela = None

# 1B. Fila (primeiro que entra é o primeiro que sai)
fila_tarefas = deque(["Tarefa 1", "Tarefa 2", "Tarefa 3"])
# COMPLETE AQUI: use fila_tarefas.popleft() para remover a primeira tarefa
primeira_tarefa = None

# 1C. Recursão (somar números de n até 1)
def somar_ate(n):
    if n <= 0:
        return 0
    # COMPLETE AQUI: retorne n + somar_ate(n - 1)
    return 0


# ==========================================================
# PARTE 2: INTERMEDIÁRIO (Árvore de Busca - BST)
# ==========================================================

class No:
    def __init__(self, numero):
        self.numero = numero
        self.esquerda = None
        self.direita = None

def inserir(raiz, numero):
    if raiz is None:
        return No(numero)
    
    if numero < raiz.numero:
        # COMPLETE AQUI: raiz.esquerda = inserir(raiz.esquerda, numero)
        pass
    else:
        # COMPLETE AQUI: raiz.direita = inserir(raiz.direita, numero)
        pass
    return raiz

def procurar(raiz, alvo):
    if raiz is None:
        return False
    if raiz.numero == alvo:
        return True
    
    if alvo < raiz.numero:
        # COMPLETE AQUI: retorne procurar(raiz.esquerda, alvo)
        return False
    else:
        # COMPLETE AQUI: retorne procurar(raiz.direita, alvo)
        return False


# ==========================================================
# PARTE 3: AVANÇADO (Grafo e Busca em Largura - BFS)
# ==========================================================

mapa = {
    "A": ["B", "C"],
    "B": ["D"],
    "C": ["D", "E"],
    "D": [],
    "E": []
}

def busca_bfs(mapa, inicio):
    visitados = {inicio}
    fila = deque([inicio])
    caminho = []

    while fila:
        atual = fila.popleft()
        caminho.append(atual)

        for vizinho in mapa[atual]:
            if vizinho not in visitados:
                # COMPLETE AQUI: visitados.add(vizinho)
                # COMPLETE AQUI: fila.append(vizinho)
                pass

    return caminho


# ==========================================================
# TESTES (NÃO ALTERE DAQUI PARA BAIXO)
# ==========================================================
print("--- RESULTADOS DO SEU CÓDIGO ---")
print("1A. Voltou para:", ultima_tela)
print("1B. Próxima tarefa:", primeira_tarefa)
print("1C. Soma até 5 (esperado 15):", somar_ate(5))

arvore = None
for num in [20, 10, 30, 5, 15, 25, 35]:
    arvore = inserir(arvore, num)

print("2A. Achou o 25? (esperado True):", procurar(arvore, 25))
print("2B. Achou o 99? (esperado False):", procurar(arvore, 99))
print("3. Ordem da busca BFS:", busca_bfs(mapa, "A"))
```

### SAÍDA ESPERADA NO TERMINAL

Quando você executar o programa, terminal deve mostrar:
```text
--- RESULTADOS DO SEU CÓDIGO ---
1A. Voltou para: Configuracoes
1B. Próxima tarefa: Tarefa 1
1C. Soma até 5 (esperado 15): 15
2A. Achou o 25? (esperado True): True
2B. Achou o 99? (esperado False): False
3. Ordem da busca BFS: ['A', 'B', 'C', 'D', 'E']
```

---

## PASSO 4: ENVIAR POR E-MAIL (~15 MINUTOS)

Envie o material para **stela.edu@outlook.com** seguindo estas instruções:

* **Para:** `stela.edu@outlook.com`
* **Assunto:** `Atividade Estruturas de Dados - Seu Nome Completo`
* **Itens obrigatórios no envio:**
  1. Respostas das **6 perguntas** (digitadas no e-mail ou foto legível do caderno).
  2. Arquivo `.py` preenchido.
  3. **Print da tela** mostrando o código rodando no terminal.
