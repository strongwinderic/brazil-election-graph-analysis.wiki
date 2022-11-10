I created this repository because I thought the chart of Brazillian elections voting count through time in the past elections has a statistical abnormality. We can observe a linear trend of growth for a candidate while having the same linear trend of a decrease for the other candidate until the result is changed.

Example: chart for 2022 2nd round - [source](https://g1.globo.com/politica/eleicoes/2022/eleicao-em-numeros/noticia/2022/10/02/lula-ultrapassou-bolsonaro-as-20h02-confira-evolucao-dos-votos-por-candidatos.ghtml)
![image](https://user-images.githubusercontent.com/9271579/201222696-bf860ed8-691a-4fe0-96bd-a5adec742d3d.png)

To check the probability of this tendency on voting counting considering that random ballots are selected, I coded this console app in other to generate some charts based on the official TSE data for the 2022 election for the second round. I generated 100 charts, and they all look similar, but nothing like the above:

![chart](https://user-images.githubusercontent.com/9271579/201225344-c40e98d2-c49d-4cea-b3f2-73a9cf9064c4.gif)

All previous elections had a similar tendency as it can be seen below.

### 2014 2nd round - [source](http://g1.globo.com/politica/eleicoes/2014/blog/eleicao-em-numeros/post/dilma-superou-votacao-de-aecio-19h32-veja-grafico.html)
![image](https://user-images.githubusercontent.com/9271579/201210055-ee47858c-a29e-4d89-9aa1-ea71820370f5.png)

### 2018 1st round - [soruce](https://g1.globo.com/politica/eleicoes/2018/eleicao-em-numeros/noticia/2018/10/11/bolsonaro-teve-mais-de-50-dos-votos-validos-por-1-hora-e-15-minutos-durante-a-apuracao.ghtml)
![image](https://user-images.githubusercontent.com/9271579/201210618-4fe7b669-dadb-41df-9a6b-035ead9cb629.png)
_- This chart is by the time of the day, and not by the percentage of voting ballots counted. This is why the linear movement seems more intense. I could not find a chart based on the percentage of ballots counted._

### 2018 2nd round - [source](https://g1.globo.com/politica/eleicoes/2018/eleicao-em-numeros/noticia/2018/11/01/bolsonaro-chegou-a-ter-62-dos-votos-validos-durante-a-apuracao-haddad-liderou-por-10-minutos.ghtml)
![image](https://user-images.githubusercontent.com/9271579/201223622-cf6b8b55-81a2-4750-8b8e-df460c251723.png)
_- This chart is by the time of the day, and not by the percentage of voting ballots counted. This is why the linear movement seems more intense. I could not find a chart based on the percentage of ballots counted._

### 2022 1st round - [source](https://valorinveste.globo.com/mercados/brasil-e-politica/noticia/2022/10/02/veja-grafico-com-virada-de-lula-no-primeiro-turno.ghtml)
![image](https://user-images.githubusercontent.com/9271579/201221865-a977ea34-bdde-47d7-a0fa-e23334b0a3f1.png)


### 2022 2nd round - [source](https://g1.globo.com/politica/eleicoes/2022/eleicao-em-numeros/noticia/2022/10/02/lula-ultrapassou-bolsonaro-as-20h02-confira-evolucao-dos-votos-por-candidatos.ghtml)
![image](https://user-images.githubusercontent.com/9271579/201222696-bf860ed8-691a-4fe0-96bd-a5adec742d3d.png)

