I created this repository because I thought the chart of Brazillian elections voting count through time in the past elections has a statistical abnormality. We can observe a linear trend of growth for a candidate while having the same linear trend of a decrease for the other candidate until the result is changed.

Example: chart for 2022 2nd round - [source](https://g1.globo.com/politica/eleicoes/2022/eleicao-em-numeros/noticia/2022/10/02/lula-ultrapassou-bolsonaro-as-20h02-confira-evolucao-dos-votos-por-candidatos.ghtml)
![image](https://user-images.githubusercontent.com/9271579/201222696-bf860ed8-691a-4fe0-96bd-a5adec742d3d.png)

To check the probability of this tendency on voting counting considering that random ballots are selected, I coded this console app in other to generate some charts based on the official TSE data for the 2022 election for the second round. I generated 100 charts, and they all look similar, but nothing like the above:

![chart](https://user-images.githubusercontent.com/9271579/201225344-c40e98d2-c49d-4cea-b3f2-73a9cf9064c4.gif)

All previous elections had a similar tendency as can be seen [here](https://github.com/strongwinderic/brazil-election-graph-analysis/wiki/Previous-elections-tendency).