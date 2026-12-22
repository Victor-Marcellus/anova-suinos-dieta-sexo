# Dieta, sexo e ganho de peso em suínos

**Pergunta principal:** o ganho de peso de suínos em 16 semanas depende da dieta (A, B ou C), do sexo do animal ou da combinação dos dois?

Exemplo de **ANOVA com dois fatores em blocos**, no estilo de um experimento de zootecnia.

**[Ler o relatório completo (PDF)](relatorio_anova_suinos.pdf)**

## Principais resultados

- **Dieta:** não há evidência de efeito (valor-p 0,197). Ganho médio: A, 151,0 libras; B, 146,4; C, 142,6.
- **Sexo:** não há evidência de efeito (valor-p 0,381).
- **Interação dieta × sexo:** não há evidência (valor-p 0,660).
- **Pressupostos:** sem indício de violação (Shapiro-Wilk 0,668; Bartlett 0,260).

Com 30 animais, o experimento tem pouco poder: não encontrar evidência não prova que as dietas sejam iguais. O relatório mostra como relatar um resultado assim com honestidade.

## O que esta análise mostra

- Efeito da dieta e do sexo no ganho de peso
- Interação entre dieta e sexo
- Uso de blocos (baias) para separar a variação entre locais de criação
- Comparação entre pares de dietas (teste de Tukey), quando cabível
- Verificação dos pressupostos da ANOVA (normalidade e variâncias)
- Explicação dos resultados em linguagem simples

## Dados e métodos

- **Dados:** conjunto `woodman.pig`, do pacote `agridat` do R (experimento de Woodman, Evans, Callow e Wishart, 1936)
- **Métodos:** ANOVA com blocos e interação, teste de Tukey, testes de Shapiro-Wilk e Bartlett
- **Ferramentas:** R, dplyr, ggplot2 e Quarto

## Como reproduzir

Instale o pacote uma vez com `install.packages("agridat")`, abra `relatorio_anova_suinos.qmd` no RStudio e clique em **Render**.

## Autor

Víctor Marcellus, graduando em Estatística
