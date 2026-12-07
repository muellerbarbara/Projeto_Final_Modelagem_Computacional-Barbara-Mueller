Projeto Final — Modelagem Computacional

Autora: Bárbara Fernandes Mueller  
Instituição: Universidade Federal de São Paulo (UNIFESP)  

1. Introdução
As plumas de fumaça apresentam características visuais
complexas, com variações de forma, extensão, orientação,
densidade aparente e contraste em relação ao ambiente.
Este projeto investiga a aplicação de técnicas de visão
computacional para detectar e segmentar plumas de fumaça, 
com base em informações meteorológicas.

2. Objetivos
- Detectar plumas de fumaça utilizando YOLOv8.
- Investigar a segmentação utilizando o Segment Anything Model (SAM).
- Extrair atributos geométricos das regiões segmentadas.
- Analisar deslocamentos aparentes entre frames consecutivos.
- Identificar mudanças de perspectiva e cortes no vídeo.
- Integrar informações meteorológicas provenientes do ERA5.
- Avaliar o desempenho e as limitações da metodologia.

3. Dados utilizados
O estudo de caso utiliza um registro de um incêndio residencial 
ocorrido em Sinop, Mato Grosso, em 4 de junho de 2026.
O vídeo selecionado apresenta as seguintes características:
Total de frames: 1162
Duração: 38,73 segundos
O dataset do Roboflow contém 26 imagens, distribuídas entre treinamento, 
validação e teste. Dentre tais imagens, estão registros da filmagem original 
(referente à queimada em Sinop) e fotos selecionadas para análise.

4. Metodologia
O fluxo computacional foi dividido nas seguintes etapas:
      1. Preparação dos dados e extração de frames;
      2. Anotação e organização do dataset;
      3. Treinamento do modelo YOLOv8n;
      4. Avaliação de desempenho do modelo;
      5. Anotação de caixas delimitadoras;
      6. Segmentação utilizando SAM;
      7. Caracterização geométrica;
      8. Identificação dos cortes do vídeo;
      9. Integração dos dados ERA5;
      10. Avaliação dos resultados.

5. Resultados do YOLOv8
O treinamento foi configurado para até 50 épocas, com encerramento 
antecipado na época 12. Os melhores pesos foram obtidos na época 2.

| Métrica | Validação | Teste |
| Precisão| 0,371     | 0,880 |
| Recall  | 0,400     | 0,333 |
| mAP50   | 0,321     | 0,600 |
| mAP50-95| 0,260     | 0,346 |


| Indicador           | Resultado |
| Frames analisados   | 1162      |
| Frames com detecção | 644       |
| Frames sem detecção | 518       |
| Caixas detectadas   | 1034      |
| Frames com detecção | 55,42%    |

Distribuição dos centroides: (results/figures/distribuicao_centroides.png)


6. Segmentação geométrica
Inicialmente, foram utilizadas caixas delimitadoras produzidas pelo YOLO.
Devido à presença de falsos positivos, também foram utilizados prompts 
manuais em seis frames representativos.
Foram extraídos os seguintes atributos:
- Área aparente em pixels;
- Largura e altura;
- Coordenadas do centroide;
- Razão entre largura e altura;
- Orientação principal por PCA;
- Percentual de ocupação da imagem.

| Frame | Área*  | Ocupação |
| 43    | 146055 | 15,85%   |
| 240   | 15449  | 1,68%    |
| 450   | 165721 | 17,98%   |
| 660   | 132445 | 14,37%   |
| 870   | 114355 | 12,41%   |
| 1080  | 180919 | 19,63%   |

*Representada por dimensões aparentes na imagem.

7. Análise temporal
Foram identificados quatro cortes no vídeo (cinco tomadas).
Nesse sentido, a associação entre detecções consecutivas utilizou:
- Distância entre centroides;
- Intersection over Union (IoU);
- IoU mínimo de 0,3;
- Distância máxima de 100 pixels.
Com isso, foram obtidas 772 associações temporais.

Análise dos deslocamentos: (results/figures/analise_deslocamentos.png)
Os deslocamentos são os movimentos aparentes das caixas delimitadoras,
não trajetórias físicas.

8. Integração meteorológica
Foram utilizados dados horários do Copernicus ERA5.
As variáveis analisadas foram:
- Componente zonal do vento a 10 metros (u10);
- Componente meridional do vento a 10 metros (v10);
- Temperatura do ar a 2 metros (t2m).

Além disso, região analisada foi definida pelas seguintes coordenadas:
- Norte: -11,75;
- Sul: -12,00;
- Oeste: -55,75;
- Leste: -55,50.
Data: 04/06/2026
Horário aproximado: 13h50 local (17h50 UTC)

Com esses dados, obtiveram-se as seguintes informações:

| Variável            | Resultado    |
| Componente U        | -3,84 m/s    |
| Componente V        | 1,10 m/s     |
| Velocidade do vento | 3,99 m/s     |
| Velocidade do vento | 14,38 km/h   |
| Direção de destino  | 285,97 graus |
| Direção de origem   | 105,97 graus |
| Temperatura         | 32,72 graus  |

Na data analisada, vento apresentava direção predominante de
leste-sudeste para oeste-noroeste.

9. Estrutura do repositório

    projeto_pluma/
    |-- data/
    |   |-- meteorologia/
    |-- models/
    |   |-- best.pt
    |-- notebooks/
    |   |-- analise_pluma_final.ipynb
    |-- results/
    |   |-- figures/
    |   |-- masks/
    |   |-- metrics/
    |   |-- training/
    |-- requirements.txt
    |-- .gitignore
    |-- README.md

10. Reprodutibilidade
O notebook foi desenvolvido para execução no Google Colab e as versões das 
bibliotecas utilizadas no ambiente experimental estão registradas 
em requirements.txt.
Os pesos treinados do YOLO estão disponíveis em models/best.pt.
O acesso ao dataset pelo Roboflow requer uma credencial própria, 
configurada nos Secrets do Colab.

11. Conclusão
Portanto, o projeto demonstrou a viabilidade de integrar técnicas de detecção, 
segmentação, e análise temporal meteorológica.
A metodologia constitui uma base experimental para futuros estudos sobre 
monitoramento e caracterização computacional de plumas de fumaça.

12. Referências
- Ultralytics YOLO: https://docs.ultralytics.com/
- Segment Anything: https://segment-anything.com/
- Roboflow: https://roboflow.com/
- Copernicus Climate Data Store: https://cds.climate.copernicus.eu/
- OpenCV: https://opencv.org/
