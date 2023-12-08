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

A inclusão de Wi-Fi no microcontrolador permite que o vídeo da câmera seja transmitido via rede, permitindo monitoramento remoto e também teste do funcionamento da câmera.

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

Com essas observações nota-se que o cenário ideal para utilização do modelo FOMO envolve objetos que sejam todos de tamanho similar, e ocupem pelo menos uma grade por completo. Também é importante que objetos distintos não estejam tão próximos uns dos outros, pois se objetos diferentes ocuparem a mesma célula da grade, apenas o objeto de maior probabilidade será considerado. Uma maneira de contornar essa limitação seria aumentando a resolução da imagem como na figura abaixo (320x320), aumentando assim o número de células, porém exigindo mais poder computacional do dispositivo embarcado.

![](https://github.com/viniwestphal/PI3/blob/main/Figuras/320x320_fomo.png)

Dada essas limitações percebe-se que FOMO é melhor aplicado em situações onde a posição da câmera é fixa, para objetos de tamanho similar e que estejam a uma mesma distância da câmera. 

A resolução da imagem pode ainda ser ajustada dependendo da situação de uso, é possível treinar o modelo em uma resolução menor, e redimensioná-la durante a inferência, isso permite adaptar um modelo já existente para diferentes dispositivos embarcados.
Devido a natureza totalmente convolucional do modelo FOMO, apenas a proporção da imagem é fixa e é possível usá-lo como complemento para qualquer rede convolucional de imagens (incluindo modelos de transferência de aprendizado).

De acordo com seus desenvolvedores, o modelo FOMO pode ter um desempenho muito melhor em um maior número de objetos pequenos do que YOLOv5.
Isso torna FOMO um modelo bastante atrativo para implementar detecção de objetos a um microcontrolador, tendo em vista que já foi projetado para essa função.

### Fluxo de trabalho para detecção de objetos
Um fluxo de trabalho típico para detecção de objetos envolve diversas etapas, sendo elas:

* **Coleta de dados**: envolve reunir um conjunto de dados diversificado contendo imagens relevantes dos objetos que se deseja detectar. Então é necessário rotular os objetos de interesse com caixas delimitadoras. O conjunto de dados é dividido em conjuntos de treinamento e teste, sendo um divisão comum 80-20 para transferência de aprendizado.

* **Pré-processamento de dados**: as imagens são redimensionadas para um tamanho padronizado.

* **Treinar o modelo**: é então escolhida uma arquitetura de modelo pré-existente e que atende aos requisitos de precisão, velocidade e restrições de recursos. Se o conjunto de dados for grande o suficiente é possível treinar o modelo do zero, mas também é possível utilizar transferência de aprendizado começando com um modelo pré-treinado em um conjunto grande de dados como COCO e fazer seu ajuste fino para um conjunto de dados específico.

* **Avaliar o modelo**: o modelo treinado é avaliado usando o conjunto de teste para medir seu desempenho em termos de precisão, sendo uma etapa importante antes da implementação do modelo caso não atenda a requisitos mínimos de precisão.

* **Executar o modelo**: o modelo treinado é implementado em um sistema para uso no mundo real .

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

### Testando o modelo
O modelo é testado automaticamente com base no conjunto de imagens de teste. Um teste ao vivo do modelo pode ser feito via nuvem através da câmera do smartphone, bastante útil para detectar limitações ou falhas na detecção. O modelo apresentou resultado satisfatório mesmo com um banco de dados contendo apenas 48 imagens, com um score F1 na faixa de 91%.

### Implementação em um ESP32-CAM
A implementação do modelo no ESP32-CAM pode exportando o modelo como uma biblioteca do Arduino e importando-o no Arduino IDE. Tanto a biblioteca gerada pelo Edge Impulse quanto a biblioteca "EloquentESP32cam" contém exemplos de "sketches" para detecção de objetos. As sketches envolvem realizar um loop que fotografa um frame, roda o algoritmo de detecção de objetos, e imprime o rótulo, posição e tamanho ocupado baseado em quantas grades o objeto ocupa.

### Resultados no ESP32-CAM
Nota-se que o modelo treinado com um banco de imagens numa resolução de 96x96 teve um consumo de recursos computacionais previsto elevado para um ESP32 e ao testar sua inferência via nuvem teve uma performance satisfatória. Entretanto ao implementá-lo no ESP32-CAM a performance foi bastante prejudicada e não foi possível detectar nenhum objeto de maneira concisa. Foi então reajustado na etapa de pré-processamento das imagens uma resolução de 48x48, onde ao realizar novo treinamento o consumo de recursos computacionais foi consideravelmente reduzido, entretanto a performance em termos métricos de precisão não foi tão prejudicada, mantendo um score F1 em torno de 80%. Ao testar o novo modelo no ESP32-CAM foi possível realizar a detecção dos veículos, incluindo múltiplos veículos simultaneamente, entretanto veículos muito próximos um dos outros não eram detectados, uma limitação já esperada devido ao modo de como o modelo FOMO funciona, onde devido a resolução de 48x48 o número de grades que a compõem são reduzidos e os objetos podem acabar ocupando a mesma célula, o que acarreta na detecção de apenas um deles. 
Clique na imagem abaixo para abrir um vídeo de demonstração.

[![](https://github.com/viniwestphal/PI3/blob/main/Figuras/testesp32.jpg)](https://youtu.be/a5SmDQwlGaU)

## Considerações finais
Nota-se que o ESP32-CAM foi capaz de rodar o modelo FOMO para detecção de objetos com relativo sucesso. Devido às limitações de como o modelo FOMO funciona, as aplicações para uma implementação num ESP32-CAM também acabam restringidas. Uma possível aplicação real para detecção de veículos que se adeque às limitações do modelo, exigindo objetos de tamanho similar a uma mesma distância da câmera, envolveria contabilizar o número de veículos em um estacionamento durante o dia, onde a resolução da imagem poderia ser ajustada para que cada veículos ocupe exatamente uma grade de maneira ideal, porém espera-se também que haja mais poder computacional envolvido e provavelmente um ESP32-CAM não seja totalmente capaz de realizar essa tarefa.