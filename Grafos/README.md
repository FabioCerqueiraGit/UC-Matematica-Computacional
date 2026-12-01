# Onde abrir um centro de distribuição?

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FabioCerqueiraGit/UC-Matematica-Computacional/blob/main/Grafos/atividade-duplas.ipynb)

Matemática Computacional Aplicada · UNIFACS · Professor Fábio Cerqueira

**Em dupla | 35 minutos para resolver + 15 para comparar + 10 para fechar.**

1. Baixe o CSV designado na lista abaixo.
2. Abra o notebook pelo botão **Abrir no Colab** acima. Se estiver usando o ZIP, vá em **Arquivo → Fazer upload de notebook** e selecione `atividade-duplas.ipynb`. Salve uma cópia no seu Drive.
3. Execute as primeiras células, suba apenas seu CSV e complete os dois TODOs. Rode a comparação e preencha a resposta.

As cidades são reais, os tempos vêm de estimativas de viagem de carro, e as **demandas são simuladas**. Cada rede tem 6 cidades e 3 candidatas. Use Dijkstra com pesos positivos. Compare os 3 candidatos e os 3 pares; o segundo CD só se justifica se poupar pelo menos 15 min na média ponderada. Em empate de média, compare o pior tempo e depois a ordem alfabética. O modelo não estima custos reais nem considera capacidade.

## Fonte e limites dos tempos

Estimativas coletadas em 01/12/2026 pelo serviço de rotas de carro [FOSSGIS/OSRM](https://routing.openstreetmap.de/about.html), com dados © [contribuidores do OpenStreetMap](https://www.openstreetmap.org/copyright) ([corrigir o mapa](https://www.openstreetmap.org/fixthemap)). Pontos dos municípios: [Municípios Brasileiros](https://github.com/kelvins/Municipios-Brasileiros). Usamos a média dos tempos de ida e volta, arredondada ao minuto, para ter um único peso por ligação. A malha é um recorte didático: uma ligação pode percorrer várias estradas e, conforme a rota disponível, incluir travessia veicular. Não é previsão de trânsito, de tempo de caminhão nem de entrega porta a porta.

No Amazonas, foram usados Rio Preto da Eva, Iranduba e Presidente Figueiredo no lugar de Parintins, Tefé e Coari, para trabalhar com um recorte rodoviário conectado sem depender de longas travessias.

## CSV por dupla
- Dupla 01 · [BA](dados/01-BA.csv)
- Dupla 02 · [SP](dados/02-SP.csv)
- Dupla 03 · [AC](dados/03-AC.csv)
- Dupla 04 · [AL](dados/04-AL.csv)
- Dupla 05 · [AP](dados/05-AP.csv)
- Dupla 06 · [AM](dados/06-AM.csv)
- Dupla 07 · [CE](dados/07-CE.csv)
- Dupla 08 · [ES](dados/08-ES.csv)
- Dupla 09 · [GO](dados/09-GO.csv)
- Dupla 10 · [MA](dados/10-MA.csv)
- Dupla 11 · [MT](dados/11-MT.csv)
- Dupla 12 · [MS](dados/12-MS.csv)
- Dupla 13 · [MG](dados/13-MG.csv)
- Dupla 14 · [PA](dados/14-PA.csv)
- Dupla 15 · [PB](dados/15-PB.csv)
- Dupla 16 · [PR](dados/16-PR.csv)
- Dupla 17 · [PE](dados/17-PE.csv)
- Dupla 18 · [PI](dados/18-PI.csv)
- Dupla 19 · [RJ](dados/19-RJ.csv)
- Dupla 20 · [RN](dados/20-RN.csv)
- Dupla 21 · [RO](dados/21-RO.csv)
- Dupla 22 · [RR](dados/22-RR.csv)
- Dupla 23 · [SC](dados/23-SC.csv)
- Dupla 24 · [SE](dados/24-SE.csv)
- Dupla 25 · [TO](dados/25-TO.csv)
