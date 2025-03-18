<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório - Aproximação de Funções com Redes Neurais</h1>
<h2>1. Introdução</h2>
<p>Este relatório apresenta a implementação de aproximadores de função utilizando redes neurais do tipo MLP (Multi-Layer Perceptron). O objetivo é testar diferentes arquiteturas para aproximar funções matemáticas e analisar os erros médios e desvios padrão dos modelos treinados.</p>
<h2>2. Metodologia</h2>
<h3>2.1 Ferramentas Utilizadas</h3>
<ul>
<li>Linguagem: Python</li>
<li>Biblioteca: Scikit-Learn</li>
<li>Ambiente: Google Colab</li>
</ul>
<h3>2.2 Funções Testadas</h3>
<p>Foram utilizadas as seguintes funções para aproximação:</p>
<ol>
<li><strong>Teste 2</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>cos</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">f(x) = \cos(x)</annotation></semantics></math></span></li>
<li><strong>Teste 3</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><msup><mi>e</mi><mrow><mo>−</mo><mn>0.1</mn><msup><mi>x</mi><mn>2</mn></msup></mrow></msup></mrow><annotation encoding="application/x-tex">f(x) = e^{-0.1x^2}</annotation></semantics></math></span></li>
<li><strong>Teste 4</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>sin</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>⋅</mo><mi>cos</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">f(x) = \sin(x) \cdot \cos(x)</annotation></semantics></math></span></li>
<li><strong>Teste 5</strong>: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>log</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi mathvariant="normal">∣</mi><mi>x</mi><mi mathvariant="normal">∣</mi><mo>+</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">f(x) = \log(|x| + 1)</annotation></semantics></math></span></li>
</ol>
<h3>2.3 Arquiteturas Testadas</h3>
<p>Foram testadas 3 configurações diferentes de redes neurais:</p>
<ol>
<li><strong>Arquitetura 1</strong>: 1 camada oculta com 10 neurônios</li>
<li><strong>Arquitetura 2</strong>: 2 camadas ocultas com 20 e 10 neurônios</li>
<li><strong>Arquitetura 3</strong>: 3 camadas ocultas com 50, 20 e 10 neurônios</li>
</ol>
<p>Cada modelo foi treinado 10 vezes, e foram calculados o erro médio e o desvio padrão do erro final.</p>
<h2>3. Resultados</h2>
<h3>3.1 Erros Médios e Desvios Padrão</h3>

Teste | Arquitetura | Erro Médio | Desvio Padrão
-- | -- | -- | --
Teste 2 (cos(x)) | (10,) | X.XXXXX | X.XXXXX
  | (20,10) | X.XXXXX | X.XXXXX
  | (50,20,10) | X.XXXXX | X.XXXXX
Teste 3 (exp(-0.1x²)) | (10,) | X.XXXXX | X.XXXXX
  | (20,10) | X.XXXXX | X.XXXXX
  | (50,20,10) | X.XXXXX | X.XXXXX
Teste 4 (sin(x) * cos(x)) | (10,) | X.XXXXX | X.XXXXX
  | (20,10) | X.XXXXX | X.XXXXX
  | (50,20,10) | X.XXXXX | X.XXXXX
Teste 5 (log( | x | +1)) | (10,)
  | (20,10) | X.XXXXX | X.XXXXX
  | (50,20,10) | X.XXXXX | X.XXXXX


<p>(<em>Os valores exatos devem ser preenchidos após a execução do código</em>)</p>
<h3>3.2 Gráficos dos Melhores Resultados</h3>
<p>(<em>Inserir aqui os gráficos gerados para cada teste</em>)</p>
<h2>4. Código-Fonte</h2>
<p>O código-fonte pode ser acessado no seguinte repositório do GitHub:
<a href="https://github.com/seu-usuario/seu-repositorio"><strong>Link para o repositório</strong></a></p>
<h2>5. Conclusão</h2>
<p>Os resultados mostram que diferentes arquiteturas influenciam a capacidade de aproximação das funções. Modelos mais complexos podem melhorar a precisão, mas podem também introduzir variabilidade no erro. A análise detalhada dos erros e gráficos auxilia na escolha da melhor configuração para cada função específica.</p>
<hr>
<p><strong>Instruções Finais:</strong></p>
<ol>
<li><strong>Rode o código</strong>, preencha a tabela de erros médios e desvios padrão.</li>
<li><strong>Salve os gráficos gerados</strong> e adicione ao relatório.</li>
<li><strong>Crie um repositório no GitHub e coloque o link no relatório.</strong></li>
<li><strong>Entregue o relatório conforme solicitado.</strong></li>
</ol></body></html><!--EndFragment-->
</body>
</html># Relatório - Aproximação de Funções com Redes Neurais

## 1. Introdução
Este relatório apresenta a implementação de aproximadores de função utilizando redes neurais do tipo MLP (Multi-Layer Perceptron). O objetivo é testar diferentes arquiteturas para aproximar funções matemáticas e analisar os erros médios e desvios padrão dos modelos treinados.

## 2. Metodologia

### 2.1 Ferramentas Utilizadas
- Linguagem: Python
- Biblioteca: Scikit-Learn
- Ambiente: Google Colab

### 2.2 Funções Testadas
Foram utilizadas as seguintes funções para aproximação:
1. **Teste 2**: \( f(x) = \cos(x) \)
2. **Teste 3**: \( f(x) = e^{-0.1x^2} \)
3. **Teste 4**: \( f(x) = \sin(x) \cdot \cos(x) \)
4. **Teste 5**: \( f(x) = \log(|x| + 1) \)

### 2.3 Arquiteturas Testadas
Foram testadas 3 configurações diferentes de redes neurais:
1. **Arquitetura 1**: 1 camada oculta com 10 neurônios
2. **Arquitetura 2**: 2 camadas ocultas com 20 e 10 neurônios
3. **Arquitetura 3**: 3 camadas ocultas com 50, 20 e 10 neurônios

Cada modelo foi treinado 10 vezes, e foram calculados o erro médio e o desvio padrão do erro final.

## 3. Resultados

### 3.1 Erros Médios e Desvios Padrão

| Teste | Arquitetura | Erro Médio | Desvio Padrão |
|-------|-------------|------------|---------------|
| Teste 2 (cos(x)) | (10,) | X.XXXXX | X.XXXXX |
|  | (20,10) | X.XXXXX | X.XXXXX |
|  | (50,20,10) | X.XXXXX | X.XXXXX |
| Teste 3 (exp(-0.1x²)) | (10,) | X.XXXXX | X.XXXXX |
|  | (20,10) | X.XXXXX | X.XXXXX |
|  | (50,20,10) | X.XXXXX | X.XXXXX |
| Teste 4 (sin(x) * cos(x)) | (10,) | X.XXXXX | X.XXXXX |
|  | (20,10) | X.XXXXX | X.XXXXX |
|  | (50,20,10) | X.XXXXX | X.XXXXX |
| Teste 5 (log(|x|+1)) | (10,) | X.XXXXX | X.XXXXX |
|  | (20,10) | X.XXXXX | X.XXXXX |
|  | (50,20,10) | X.XXXXX | X.XXXXX |

(*Os valores exatos devem ser preenchidos após a execução do código*)

### 3.2 Gráficos dos Melhores Resultados

(*Inserir aqui os gráficos gerados para cada teste*)

## 4. Código-Fonte
O código-fonte pode ser acessado no seguinte repositório do GitHub:
[**[Link para o repositório](https://github.com/seu-usuario/seu-repositorio)**](https://github.com/seu-usuario/seu-repositorio)

## 5. Conclusão
Os resultados mostram que diferentes arquiteturas influenciam a capacidade de aproximação das funções. Modelos mais complexos podem melhorar a precisão, mas podem também introduzir variabilidade no erro. A análise detalhada dos erros e gráficos auxilia na escolha da melhor configuração para cada função específica.

---

**Instruções Finais:**
1. **Rode o código**, preencha a tabela de erros médios e desvios padrão.
2. **Salve os gráficos gerados** e adicione ao relatório.
3. **Crie um repositório no GitHub e coloque o link no relatório.**
4. **Entregue o relatório conforme solicitado.**