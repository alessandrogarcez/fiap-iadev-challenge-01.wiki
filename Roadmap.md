## Plano de trabalho

### 1. Preparar a tabela ✅
- **O que vamos fazer:** Conferir ausentes, duplicatas e tipos. Separar `diagnosis` em `y` e retirar o `id` e a coluna vazia de `X`.
- **Como saber que terminou:** `X` tem **569 × 30**, e as verificações de qualidade passaram no `01_exploracao.ipynb`.

### 2. Dividir os dados e explorar o treino
- **O que vamos fazer:** Fazer a divisão estratificada **60/20/20** com semente fixa. No treino, calcular estatísticas descritivas, comparar as distribuições de medidas como raio e área entre `B` e `M` e analisar a correlação entre as medidas.
- **Como saber que terminou:** Temos gráficos **com interpretação escrita**. Por exemplo, o grupo consegue explicar o que observou entre raio, perímetro e área e se isso justifica algum experimento.

### 3. Montar as pipelines e treinar
- **O que vamos fazer:** Usar `StandardScaler → LogisticRegression` para a regressão logística. Na árvore, treinar `DecisionTreeClassifier` com as medidas na escala original. Como as 30 medidas são numéricas e preenchidas, documentar por que o CSV dispensa imputação e codificação categórica.
- **Como saber que terminou:** Os dois modelos são treinados com as mesmas linhas, e a padronização aprende seus parâmetros apenas no treino.

### 4. Comparar e ajustar na validação
- **O que vamos fazer:** Comparar os dois modelos com uma referência que sempre prevê a classe majoritária. Testar alguns valores de regularização na regressão e de profundidade máxima na árvore.
- **Como saber que terminou:** Temos uma configuração final por modelo, escolhida olhando **recall e F1 de `M`** e os erros na validação.

### 5. Avaliar no teste e interpretar
- **O que vamos fazer:** Com as configurações definidas, calcular acurácia, recall e F1, gerar as matrizes de confusão e usar, por exemplo, importância por permutação para investigar quais medidas influenciam o desempenho.
- **Como saber que terminou:** Conseguimos dizer quantos casos malignos cada modelo deixou passar, quais medidas se destacaram e quais são os limites dos resultados.

### 6. Fechar a entrega da FIAP
- **O que vamos fazer:** Testar a execução do projeto, atualizar o README e o Dockerfile, montar o relatório em PDF com o link do GitHub e gravar o vídeo de até 15 minutos.
- **Como saber que terminou:** Outra pessoa do grupo consegue reproduzir a análise e explicar as decisões.