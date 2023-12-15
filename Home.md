# Home
## Proposta de Tema de PI3
Título: Câmera de Filmagem Inteligente para Contagem e Detecção de Veículos

Aluno: Vinicius Westphal de Paula

Orientador: Prof. Ênio dos Santos Silva

## Objetivo geral
Implementar uma câmera baseada em microcontroladores capaz de detectar veículos em tempo real.

## Objetivos específicos
- Pesquisa de microcontroladores com suporte à câmera de filmagem;
- Pesquisa de modelos de detecção de objetos para dispositivo de baixa potência;
- Treinar um modelo capaz de detecção de veículos automóveis;
- Implementar e testar o modelo em um microcontrolador.
## Resumo
RESUMO: Como parte da disciplina de Projeto Integrador 3, foi proposto um projeto envolvendo a implementação de um sistema embarcado contendo um equipamento de filmagem e com capacidade para detecção de veículos em tempo real, utilizando um microcontrolador e técnicas de aprendizado de máquina. O objetivo principal foi avaliar a viabilidade de implementar um modelo de detecção de objetos em um microcontrolador, considerando os obstáculos associados às restrições de recursos computacionais nesses dispositivos e aos requisitos para executar em tempo real tal modelo. Como método foram realizadas duas pesquisas principais: uma acerca de microcontroladores com capacidade de integrar câmera; outra focada no campo de aprendizado de máquina para aprender sobre modelos de detecção de objetos. Foram então realizados testes com um módulo microcontrolador ESP32-CAM, verificando a funcionalidade da sua câmera integrada. A pesquisa no campo do aprendizado de máquina foi voltada à abordagem tinyML, que foca em executar modelos diretamente em dispositivos com recursos limitados como microcontroladores, o que exige a otimização e criação de algoritmos leves para que possam executar de maneira eficiente dentro das restrições desses dispositivos. Foi então implementado no ESP32-CAM um modelo chamado FOMO (Faster Objects, Moving Objects), desenvolvido especificamente para executar uma versão simplificada de detecção de objetos em microcontroladores. Treinou-se o modelo, com auxílio da plataforma Edge Impulse, com imagens próprias de veículos. Após implementação, foi possível realizar a detecção dos veículos treinados, podendo diferenciá-los por quantidade, porém com algumas limitações, abrindo espaço para testes utilizando dispositivos com mais recursos, como as placas Raspberry Pi.

**Palavras-chave**: microcontroladores; detecção de objetos; tinyML.

## Metodologia
Este capítulo trata das ferramentas utilizadas para desenvolvimento do projeto. Em ordem cronológica, foi realizada uma revisão de literatura abordando os conceitos de sistemas embarcados, o uso de módulos de câmera integrados a microcontroladores, os conceitos básicos de aprendizado de máquina voltado à visão computacional para detecção de objetos, e como a implementação de aprendizado de máquina em sistemas embarcados pode ser feita através de TinyML. Em seguida é feita uma análise dos principais modelos de detecção de objetos e suas principais limitações para sistemas embarcados. Por fim busca-se um modelo de detecção de objetos que tenha uma implementação viável rodando diretamente em um microcontrolador utilizando uma câmera integrada, buscando treiná-lo para detecção de veículos.

### Sistemas embarcados
Sistemas embarcados são sistemas computacionais especializados, projetados incluindo uma combinação de hardware eletrônico e partes mecânicas junto a software para desempenhar uma função específica. Sistemas embarcados modernos são geralmente baseados em microcontroladores, o que acarreta em restrições em termos de poder de processamento, memória e armazenamento. São otimizados para eficiência e possuem recursos limitados em comparação à sistemas computacionais de uso geral. 

### Microcontroladores
De maneira geral, microcontroladores são circuitos integrados compactos que funcionam como um pequeno computador em um único chip semicondutor. São projetados para uso em aplicações embarcadas, em contraste com os microprocessadores usados em computadores pessoais ou em outra aplicação de propósito geral composta por vários chips discretos. Operam de maneira eficiente com um consumo de potência mínimo, o que os torna ideal para dispositivos alimentados por bateria ou sistemas onde a eficiência de energia é crucial.

Existem diversos microcontroladores disponíveis no mercado que suportam interface à câmera para aplicações diversas. Os mais populares incluem:

- ESP32-CAM: é um microcontrolador que possui uma câmera de vídeo integrada e um leitor para cartão microSD para armazenamento, além de possuir Wi-Fi e Bluetooth integrados. 

- Raspberry Pi: apesar de não ser estritamente um microcontrolador, as placas Raspberry Pi são computadores de placa única (single-board computers) que suportam módulos de câmera, sendo capazes de gerenciar tarefas de processamento de imagem, ainda permitindo uma configuração embarcada. Assim como o ESP32-CAM, também incluem Wi-Fi e leitor para cartão microSD.

- Arduino: o popular microcontrolador Arduino não possui suporte nativo à câmeras, porém existem "shields" para serem usados para interface de câmeras. Entretanto o Arduino também não possui suporte nativo a Wi-Fi e leitor de cartão microSD, o que o torna uma opção menos atrativa em comparação aos demais microcontroladores que já possuem essas funções.

A inclusão de Wi-Fi no microcontrolador permite que o vídeo da câmera seja transmitido via rede, permitindo monitoramento remoto e também teste do funcionamento da câmera. Jamshedji (2020) descreve uma desvantagem do ESP32-CAM o fato da placa não possuir um conector USB para sua programação, sendo necessário utilizar um adaptador FTDI, o que exige uma série de conexões externas. De maneira alternativa, é possível adquirir uma placa adaptadora USB, com uma implementação bastante simples, já que a placa ESP32-CAM simplesmente se encaixa nela. Conjuntos contendo a placa ESP32-CAM, a placa adaptadora USB e um módulo de câmera baseado no sensor OV2640, são facilmente encontrados para compra on-line. O módulo OV2640 possui um sensor de 2MP (megapixels) e capacidade de transferência de imagem numa taxa de 15 a 60 quadros por segundo. Jamshedji (2020) descreve a possibilidade de trabalhar com placas ESP32, incluindo o ESP32-CAM, com o Arduino IDE, sendo necessário adicionar o gerenciador de placas (Board Manager) "esp32 by Espressif Systems”. Dessa forma, o módulo ESP32-CAM se mostrou bastante atrativo para execução do projeto, atendendo os requisitos básicos esperados de um microcontrolador contendo suporte à câmera, e com programação facilitada por meio do Arduino IDE.

 
### Aprendizado de máquina
Aprendizado de máquina é um subcampo da Inteligência Artificial (IA) que envolve a criação de algoritmos e modelos que permitem computadores aprender e fazer previsões ou decisões baseado em dados, sem programação explícita. O objetivo primário do aprendizado de máquina é desenvolver algoritmos que possam aprender automaticamente e melhorar a partir de experiência ou informações. Existem vários tipos de aprendizado de máquina, cada um com abordagens distintas para a construção de modelos e a realização de tarefas específicas, com destaque para Aprendizado Supervisionado, Aprendizado Não Supervisionado, Aprendizado Semi-Supervisionado, Aprendizado por Reforço e Aprendizado Profundo. 

### Aprendizado Profundo
Aprendizado Profundo (Deep Learning) é uma subárea do aprendizado de máquina baseada em redes neurais artificiais compostas por várias camadas de nós interconectados, também conhecidos como neurônios, organizados da seguinte forma: uma camada de entrada (input layer), uma ou várias camadas ocultas (hidden layers) e uma camada de saída (output layer). A capacidade dessas redes são capazes de aprender padrões complexos e representações a partir de dados brutos têm possibilitado sucesso em tarefas de visão computacional.

### Transferência de Aprendizado
Um dos componentes chave do Aprendizado Profundo inclui a técnica de Transferência de Aprendizado (Transfer Learning). Essa técnica envolve a utilização de modelos pré treinados em grandes bancos de dados e ajustá-los (fine-tuning) para tarefas específicas, ao invés de iniciar o processo de treinamento do zero. Isso poupa recursos computacionais e tempo, permitindo o trabalho com um conjunto de dados menor.
A transferência de aprendizado pode ser feita de diferentes maneiras:

- **Extração de características**: nas camadas iniciais de um modelo pré-treinado, que capturam características gerais, pode-se utilizar um extrator de características fixo. Os pesos dessas camadas são congelados, e apenas as camadas finais são retreinadas no novo conjunto de dados para a tarefa específica. Este método é eficaz quando o novo conjunto de dados é relativamente pequeno ou similar ao conjunto de dados original.

- **Ajuste fino (fine-tuning)**: ao invés de manter as camadas pré-treinadas fixas, os pesos de algumas ou de todas as camadas são ajustados ou refinados usando o novo conjunto de dados. O ajuste fino permite que o modelo se adapte aos detalhes da nova tarefa, ao mesmo tempo em que aproveita o conhecimento adquirido do modelo pré-treinado.

### Computação de borda
Computação de borda é um conceito na computação que envolve processamento de informação mais próximo de onde é realizada a geração dos dados, ao invés de depender de um servidor centralizado baseado em nuvem. O modelo busca trazer poder computacional e armazenamento mais próximos de onde as informações são geradas, tipicamente dentro ou perto da "borda" da rede de informações, reduzindo latência e uso de largura de banda enquanto permite tempos de resposta mais rápidos e um processamento de dados mais eficiente.

### Aprendizado de máquina minúsculo (TinyML)
Aprendizado de máquina minúsculo (do inglês Tiny Machine Learning) se refere ao campo de Aprendizado de Máquina que foca em executar modelos diretamente em dispositivos com recursos limitados como microcontroladores.
Esse conceito está fortemente atrelado ao conceito de computação de borda, onde combinando as tecnologias busca-se a implementação de modelos de aprendizado de máquina diretamente nos dispositivos de borda, aumentando ainda mais sua capacidades para análise, automação e tomada de decisões local, sem depender fortemente de uma infraestrutura centralizada de nuvem. 

Entretanto, desenvolver modelos TinyML requer otimização e criação de algoritmos leves para que possam executar de maneira eficiente dentro das restrições desses dispositivos. Técnicas como quantização de modelo, poda e arquiteturas especializadas são usadas para reduzir o tamanho dos modelos ainda mantendo uma precisão aceitável.

### Detecção de Objetos
Detecção de objetos é uma técnica de visão computacional usada para identificar e localizar objetos dentro de imagens ou vídeos. Envolve a detecção de instâncias de objetos dentro de uma imagem, determinar sua classe ou categoria específica, assim como sua localização específica dentro da imagem.

### Modelos de detecção de objetos
Existem diversas abordagens para detecção de objetos, alguns dos métodos mais populares incluem o uso de abordagens baseadas em Aprendizado Profundo que utilizam redes neurais profundas, como Redes Neurais Convolucionais (CNNs).

YOLO: uma arquitetura proeminente para detecção de objetos é YOLO (You Only Look Once), um sistema de detecção de objetos em tempo real que divide uma imagem em grades e prevê caixas delimitadoras (bounding boxes) e probabilidade de classes partindo diretamente das células da grade.
Entretanto, executar YOLO em dispositivos embarcados pode apresentar várias limitações devido às restrições de recursos e requisitos computacionais do algoritmo, como alcançar desempenho satisfatório em tempo real alcançando 30 quadros por segundo, por exemplo. Taxas de quadros mais baixas podem afetar a usabilidade em aplicações que exigem processamento em tempo real. A otimização do YOLO para dispositivos embarcados requer técnicas especializadas, como quantização de modelo, poda ou o uso de variantes mais leves do modelo (como Tiny YOLO), sacrificando precisão em troca de uma velocidade de inferência mais rápida e menos requisitos computacionais, e ainda não há garantia que o modelo terá um desempenho satisfatório nesses dispositivos.


FOMO: (Faster Objects, Moving Objects) é um modelo que implementa uma versão simplificada de detecção de objetos, chamada também de detecção constrita de objetos, para casos onde o tamanho do objeto não é relevante, apenas sua posição na imagem. Ao invés de utilizar caixas delimitadoras, é feita uma detecção baseada nos centróides dos objetos, sendo uma abordagem que foi pensada especificamente para executar detecção de objetos em microcontroladores.

FOMO divide uma imagem de entrada em uma grade e executa o equivalente a classificação de imagem em todas as células da grade de forma independente e em paralelo. Por padrão, o tamanho da grade é de 8x8 pixels, o que significa que para uma imagem de 96x96, a saída será de 12x12.
Em outras palavras, FOMO executa a detecção de objetos em cada uma das células e determina a probabilidade de um objeto estar presente naquela célula. 
Para um resolução de entrada de 96x96, observa-se na figura abaixo (contendo parafusos) que o tamanho das células das grades é de 1/8 da resolução de entrada e em um formato quadrado. 

![](https://github.com/viniwestphal/PI3/blob/main/Figuras/96x96_fomo_inference.png)

Para determinar o centroide de um objeto, é então escolhida a célula com maior probabilidade de conter determinado objeto, enquanto as células adjacentes com probabilidade menor de conter o mesmo objeto são ignoradas. 

![](https://github.com/viniwestphal/PI3/blob/main/Figuras/96x96_fomo_inference_done.png)

Moreau e Kelcey (2022) argumentam que o cenário ideal para utilização do modelo FOMO envolve objetos que sejam todos de tamanho similar, e ocupem pelo menos uma grade por completo. Também é importante que objetos distintos não estejam tão próximos uns dos outros, pois se objetos diferentes ocuparem a mesma célula da grade, apenas o objeto de maior probabilidade será considerado. Uma maneira de contornar essa limitação seria aumentando a resolução da imagem como na figura abaixo (320x320), aumentando assim o número de células, porém exigindo mais poder computacional do dispositivo embarcado.

![](https://github.com/viniwestphal/PI3/blob/main/Figuras/320x320_fomo.png)

Dada essas limitações percebe-se que FOMO é melhor aplicado em situações onde a posição da câmera é fixa, para objetos de tamanho similar e que estejam a uma mesma distância da câmera. 

A resolução da imagem pode ainda ser ajustada dependendo da situação de uso, é possível treinar o modelo em uma resolução menor, e redimensioná-la durante a inferência, isso permite adaptar um modelo já existente para diferentes dispositivos embarcados.
Devido a natureza totalmente convolucional do modelo FOMO, apenas a proporção da imagem é fixa e é possível usá-lo como complemento para qualquer rede convolucional de imagens (incluindo modelos de transferência de aprendizado).

De acordo com seus desenvolvedores, o modelo FOMO pode ter um desempenho muito melhor em um maior número de objetos pequenos do que YOLOv5.
Isso torna FOMO um modelo bastante atrativo para implementar detecção de objetos a um microcontrolador, tendo em vista que já foi projetado para essa função.

### Fluxo de trabalho para detecção de objetos
Para implementar um modelo de detecção de objetos, seja ele FOMO ou qualquer outro, é necessário treiná-lo em um banco de dados, o que geralmente segue um fluxo de trabalho bem definido. O processo de treinamento começa com a coleta e preparação dos dados, onde são coletadas imagens e rotulados os objetos de interesse para formar um conjunto de dados, seguido pela escolha da arquitetura do modelo, como FOMO, por exemplo. Posteriormente, realiza-se o pré-processamento dos dados, definindo uma resolução padrão onde, no caso do modelo FOMO, geralmente utiliza-se uma resolução de 96x96 pixels com imagens em escala de cinza, e é feita a divisão dos dados em conjuntos de treinamento e teste.
Devido à natureza convolucional do modelo FOMO, é possível utilizar técnicas como transferência de aprendizado a partir de modelos pré-treinados em banco de dados muito maiores, ao invés de iniciar o processo de treinamento do zero, permitindo o trabalho com um conjunto de dados consideravelmente menor. O treinamento é então realizado por meio de previsões, ajustando os pesos com base nas diferenças entre as previsões e os rótulos reais para minimizar a função de perda. Esse processo é repetido por várias épocas até que o modelo atinja um desempenho satisfatório, medido por métricas como o F1 score, determinando precisão e recall. Após o treinamento, o modelo é avaliado no conjunto de testes para verificar sua eficácia antes de ser implantado para uso prático. Uma das vantagens do modelo FOMO é que, depois de treinado, pode ser exportado como uma biblioteca do Arduino, facilitando sua implementação no ESP32-CAM.


### Edge Impulse
Edge Impulse é uma plataforma projetada para gerenciar modelos de aprendizado de máquina em dispositivos de borda, sem a necessidade de um conhecimento extenso em ciência de dados ou sistemas embarcados. A plataforma simplifica todo o fluxo de trabalho, simplificando o processo de aquisição de dados, treinamento, e implementação, permitindo desenvolvedores criar e executar modelos de aprendizado de máquina para dispositivos de borda de maneira eficiente.

Uma das vantagens da utilização da plataforma Edge Impulse é que seus desenvolvedores são os mesmos do modelo FOMO, permitindo a implementação a diversos dispositivos embarcados de maneira facilitada.

## Resultados e Discussão
Esta seção aborda as etapas de implementação de um modelo de detecção de objetos em um microcontrolador com câmera integrada, desde a escolha do microcontrolador, treinamento do modelo de detecção de objetos, até execução no microcontrolador de escolha. 

### Escolha do Microcontrolador
Baseando-se na revisão de literatura, a escolha do microcontrolador ficou entre as placas que já possuem Wi-Fi e câmera integrados: o ESP32-CAM e um modelo de placa Raspberry Pi. Em termos de preço, um ESP32-CAM tem um custo de R$65,00 incluindo a câmera, enquanto a placa Raspberry Pi mais básica contendo Wi-fi, o modelo Raspberry Pi Zero W, tem um custo de R$150,00 mais um acréscimo de R$40,00 para o módulo de câmera mais básico. O modelo mais popular Raspberry Pi 4 oferece mais recursos computacionais em comparação ao modelo Zero W, mas com um preço muito mais elevado partindo da faixa dos R$500,00, tornando sua aquisição díficil.

Dessa forma, optou-se por utilizar um ESP32-CAM devido ao seu custo, e por já possuir os requisitos mínimos do projeto. 

### Configuração & teste da câmera
A configuração do ESP32-CAM pode ser feita através do Arduino IDE, sendo necessários adicionar o gerenciador de placas ESP na aba "Boards Manager", selecionando "esp32 by Espressif Systems".

### Treinando o Modelo
O modelo foi treinado com auxílio da plataforma Edge Impulse. A primeira etapa envolve a coleta de dados, capturando imagens dos objetos de interesse. Isso pode ser feito de diversas formas, utilizando webcams, smartphones ou até mesmo o próprio ESP32-CAM. Para utilizar o ESP32-CAM a biblioteca "EloquentESP32cam" inclui um "sketch" que permite conectar remotamente ao ESP32-CAM por meio da rede Wi-Fi pelo navegador, fotografar imagens de baixa resolução e descarregá-las no computador. O método escolhido para captura de imagens foi através da câmera de um smartphone, que já fazia upload automático para a plataforma do Edge Impulse. Foram utilizadas 48 imagens contendo veículos, divididas numa razão treinamento/teste de 73/27. A imagem abaixo demonstra um exemplo de imagem usada no conjunto de dados.

![](https://github.com/viniwestphal/PI3/blob/main/dataset/training/unknown.4gurvbqd.ingestion-69b9cf8cd9-ckws6.jpg)

Com as imagens prontas é necessário realizar a rotulação de todos os objetos de interesse contidos no banco de imagens, um processo que gasta tempo considerável, porém a plataforma Edge Impulse disponibiliza ferramentas que agilizam o processo, como rastrear os objetos entre as imagens, facilitam no momento de rotular vários dos mesmos objetos já contidos em imagens anteriores. Com a etapa de rotulação pronta é necessário realizar o pré-processamento das imagens, deixando-as em um formato quadrado padrão, geralmente 96x96 pixels e alterar a escala de cores para cinza para se adequar ao modelo FOMO.

Após essas etapas, é possível treinar o modelo FOMO baseado em MobileNet V2 pré-treinado no banco de dados COCO, ainda escolhendo uma das placas suportadas diretamente pela plataforma para implementação. Após o treinamento, a plataforma disponibiliza uma métrica de precisão do modelo e uma estimativa dos recursos computacionais utilizados no modelo para o dispositivo ao qual se deseja implementar, como tempo de inferência, uso de RAM e flash.

O treinamento foi realizado utilizando FOMO baseado em MobileNetV2 com um fator de escala 0.1, utilizando 30 ciclos de treinamento (épocas), com uma taxa de aprendizado de 0.001. 

### Testando o modelo
O modelo é testado automaticamente com base no conjunto de imagens de teste. Um teste ao vivo do modelo pode ser feito via nuvem através da câmera do smartphone, bastante útil para detectar limitações ou falhas na detecção. O primeiro treinamento obteve um F1 score 88.4%, indicando uma boa precisão de previsões para os objetos treinados. Posteriormente foi realizado um segundo treinamento, ajustando a etapa de pré-processamento das imagens ao utilizar uma resolução menor, de 48x48 pixels, ainda definidas em escala de cinza. Houve uma diminuição do F1 score para 83.3%, indicando uma precisão menor das previsões. 

![](https://github.com/viniwestphal/PI3/blob/main/Figuras/treinoresultado.PNG)

### Implementação em um ESP32-CAM
A implementação do modelo no ESP32-CAM pode exportando o modelo como uma biblioteca do Arduino e importando-o no Arduino IDE. Tanto a biblioteca gerada pelo Edge Impulse quanto a biblioteca "EloquentESP32cam" contém exemplos de "sketches" para detecção de objetos. As sketches envolvem realizar um loop que fotografa um frame, roda o algoritmo de detecção de objetos, e imprime o rótulo, posição e tamanho ocupado baseado em quantas grades o objeto ocupa.

### Resultados no ESP32-CAM
Nota-se que o primeiro modelo treinado com um banco de imagens numa resolução de 96x96 teve um consumo de recursos computacionais previsto elevado para um ESP32 indicando um tempo de inferência dentro dispositivo acima de 1 segundo, um resultado muito elevado. Na prática ao exportar o modelo e executá-lo diretamente no ESP32-CAM, onde não foi possível detectar nenhum objeto de maneira concisa.
Realizando o segundo treinamento, o consumo de recursos computacionais foi consideravelmente reduzido. Ao testar o novo modelo no ESP32-CAM foi possível realizar a detecção dos veículos, incluindo múltiplos veículos simultaneamente, entretanto veículos muito próximos um dos outros não eram detectados, uma limitação já esperada devido ao modo de como o modelo FOMO funciona, onde devido a resolução de 48x48 o número de grades que a compõem são reduzidos e os objetos podem acabar ocupando a mesma célula, o que acarreta na detecção de apenas um deles. 
Clique na imagem abaixo para abrir um vídeo de demonstração.

[![](https://github.com/viniwestphal/PI3/blob/main/Figuras/testesp32.jpg)](https://youtu.be/a5SmDQwlGaU)

Conforme observa-se no vídeo, foi possível diferenciar os veículos do fundo branco e contá-los por quantidade. Retirando os veículos de cena também refletia na perda de sua detecção. Isso mostrou que houve sucesso na implementação do modelo FOMO no ESP32-CAM. Entretanto houveram limitações na detecção, principalmente em momentos onde os veículos se encontravam muito próximos uns dos outros. Esse era um problema já esperado, dada a forma como o modelo FOMO funciona, onde devido a resolução de 48x48 pixels no pré-processamento das imagens, o número de células que integraram a grade da imagem foi reduzido, e objetos puderam acabar ocupando a mesma célula mais facilmente, acarretando na perda detecção de objetos próximos.
Para contornar esse problema seria necessário uma resolução maior no pré-processamento das imagens, mas como observado pelo primeiro treinamento, essa não seria uma solução viável de ser implementada em um ESP32-CAM.


## Considerações finais
Nota-se que o ESP32-CAM é capaz de executar o modelo FOMO para detecção de objetos com sucesso. 

Devido às limitações do funcionamento do modelo FOMO, as aplicações para uma implementação no ESP32-CAM se restringem. 

Uma aplicação real plausível para detecção de veículos que se ajusta às limitações do modelo FOMO envolve contabilizar o número de veículos em um estacionamento durante o dia, onde a resolução da imagem pode ser ajustada para que cada veículo ocupe exatamente uma célula da grade de imagem de maneira ideal.

Uma placa Raspberry Pi pode ser considerada como um substituto viável para essa aplicação.

No entanto, o uso de uma placa Raspberry Pi implica um ambiente de programação distinto do Arduino IDE, exigindo ajustes específicos para adaptação.