# Previsão de atraso em pagamentos — Case WeCogno

Resolução de um case de ciência de dados para estimar a probabilidade de uma cobrança ser paga com **cinco dias ou mais de atraso**. As previsões podem apoiar a priorização de ações de cobrança.

O desafio e as bases foram disponibilizados no [repositório da Datarisk](https://github.com/datarisk-io/datarisk-case-ds-junior). Este repositório reúne minha solução do problema.

## O que foi feito

- Análise da qualidade dos dados e do comportamento de pagamentos.
- Construção do alvo e de variáveis de cobrança, cadastro, perfil mensal e histórico de pagamentos.
- Separação temporal entre seleção do modelo, calibração e avaliação posterior (OOT).
- Comparação de regra histórica, regressão logística, scorecard WOE, Random Forest, Extra Trees e Gradient Boosting.
- Avaliação de discriminação, qualidade das probabilidades e concentração de inadimplência por faixa de risco.

O histórico de pagamentos respeita a informação disponível em cada data de corte. Durante os blocos de previsão, ele permanece congelado no início do bloco. As hipóteses de disponibilidade dos demais dados são descritas no notebook.

## Resultados e limites

O **Gradient Boosting** foi escolhido pela menor log loss na validação. Na avaliação posterior, de fevereiro a junho de 2021, apresentou **AUC de aproximadamente 0,924** e **average precision de 0,554**. Após calibração, a log loss foi de aproximadamente **0,1428**.

As probabilidades subestimaram a frequência observada, e a calibração não melhorou a log loss nesse período. A avaliação é retrospectiva e o período OOT já havia sido examinado em versões anteriores do trabalho. Os resultados não representam uma validação prospectiva nem uma medição de recuperação financeira. As demais limitações e próximos passos estão registrados no notebook.

## Arquivos

- [`Case_wecogno.ipynb`](Case_wecogno.ipynb): análise, preparação dos dados, modelagem, avaliação e geração das previsões.
- [`requirements.txt`](requirements.txt): versões das bibliotecas utilizadas.
- [`data/`](data/): as quatro bases fornecidas no desafio.
- [`Enunciado_case.pdf`](Enunciado_case.pdf): descrição do problema, dicionário de dados e orientações originais.
- `.gitignore`: exclusão das previsões geradas e dos arquivos do ambiente local.

As bases e o enunciado originais estão incluídos neste repositório para facilitar a reprodução da análise. O CSV de previsões é gerado durante a execução e não está versionado. Uma prévia de registros individuais foi removida das saídas salvas do notebook para esta publicação; o código, os comentários e os resultados agregados da versão final foram preservados.

## Como executar

Ambiente validado: **Python 3.13.5**.

1. Clone ou baixe este repositório. As quatro bases já estão na pasta `data/`:

   ```text
   data/
   ├── base_cadastral.csv
   ├── base_info.csv
   ├── base_pagamentos_desenvolvimento.csv
   └── base_pagamentos_teste.csv
   ```

2. Crie um ambiente virtual e instale as dependências:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   jupyter lab
   ```

   No Windows, ative o ambiente com `.venv\Scripts\activate`.

3. Abra `Case_wecogno.ipynb`, selecione o kernel do ambiente e execute todas as células, mantendo a raiz do projeto como diretório de trabalho.

A execução gera `submissao_case.csv` com as colunas `ID_CLIENTE`, `SAFRA_REF` e `PROBABILIDADE_INADIMPLENCIA`, preservando todas as linhas e a ordem da base de teste.

## Referências

O enunciado, o dicionário de dados e as referências técnicas utilizadas estão indicados no notebook.
