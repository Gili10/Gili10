## Projetos em destaque

### Extensionista III — Agro Xaxim Pro

Sistema de controle de estoque inteligente para agricultura familiar e segurança alimentar, desenvolvido no projeto de extensão da UNINTER.

<p align="center">
  <img src="assets/extensionista-iii-dashboard.png" alt="Dashboard do Agro Xaxim Pro" width="48%">
  <img src="assets/extensionista-iii-showcase.png" alt="Apresentação do projeto Agro Xaxim Pro" width="48%">
</p>

### Programação III — Estrutura de Dados

Projeto acadêmico com lista encadeada com prioridade e tabela hash, incluindo um sistema de triagem hospitalar.

<p align="center">
  <img src="assets/programacao-iii.png" alt="Projeto de Programação III sobre estruturas de dados" width="90%">
</p>

# Classificação de imagens de células sanguíneas

Projeto de treinamento e comparação de modelos de redes neurais convolucionais para classificação de imagens. A descrição abaixo documenta o pipeline de treinamento apresentado no código; os dados, modelos treinados, gráficos e scripts auxiliares precisam estar disponíveis no ambiente de execução.

## Objetivo

Treinar e comparar quatro arquiteturas para classificação de imagens de células sanguíneas: uma CNN própria e três modelos pré-treinados — VGG16, ResNet50 e EfficientNetB0. O código configura duas classes de saída e acompanha métricas de treino e validação.

## Tecnologias Utilizadas

- Python
- TensorFlow e Keras
- NumPy
- Matplotlib

## Arquitetura da Solução

1. O pipeline carrega imagens das pastas de treino e validação usando `image_dataset_from_directory`, com imagens redimensionadas para `128 × 128` e lotes de 32.
2. O código verifica se treino e validação apresentam as mesmas classes na mesma ordem e aplica `prefetch` para otimizar o carregamento.
3. Aumento de dados (*Data Augmentation*): redimensionamento dos valores de pixel para a CNN própria, VGG16 e ResNet50; rotação aleatória e inversão horizontal/vertical. Para EfficientNetB0, o código não aplica `Rescaling` antes da rede-base.
4. Cada modelo é compilado com Adam (`learning_rate=1e-4`), entropia cruzada categórica e métricas de acurácia, precisão e revocação.
5. `EarlyStopping` monitora `val_loss`, com paciência de 5 épocas e restauração dos melhores pesos. `ModelCheckpoint` salva o modelo com menor perda de validação no formato `.keras`.
6. Após o treinamento de cada arquitetura, o pipeline gera um gráfico com acurácia e perda de treino e validação. O gráfico destaca a época de menor `val_loss`.

## Modelos Treinados

- **CNN própria:** camadas convolucionais, *max pooling*, camada densa e *dropout*.
- **VGG16:** pesos ImageNet, sem a camada de classificação original e com a rede-base congelada.
- **ResNet50:** pesos ImageNet, sem a camada de classificação original e com a rede-base congelada.
- **EfficientNetB0:** pesos ImageNet, sem a camada de classificação original e com a rede-base congelada.

As três arquiteturas pré-treinadas recebem camadas de *Global Average Pooling*, camada densa, *dropout* e uma camada de saída softmax.

## Resultados

O script salva um gráfico individual por arquitetura e um checkpoint `.keras` correspondente ao melhor valor de perda de validação observado. Os gráficos apresentam acurácia e perda para treino e validação; o treinamento também acompanha precisão e revocação.

Os resultados numéricos dependem da execução com os dados. Este repositório, no estado consultado, não contém imagens de resultados, relatórios ou modelos treinados; portanto, não há valores de desempenho publicados aqui.

## Estrutura do Projeto

O código define estes caminhos relativos ao diretório do script:

```text
<diretório do projeto>/
├── dados/
│   ├── train/                  # imagens de treino, organizadas por classe
│   └── val/                    # imagens de validação, organizadas por classe
├── models/                     # checkpoints .keras gerados
├── assets/
│   └── images/
│       └── resultados/         # gráficos PNG gerados
└── <script de treinamento>     # arquivo que contém o pipeline apresentado
```

As pastas `dados/train` e `dados/val` precisam existir antes de iniciar o treinamento. O código informa que elas são criadas por `dividir_dados.py`, mas esse script auxiliar não está incluído no código apresentado. A estrutura acima representa os caminhos utilizados pelo pipeline, não uma confirmação de que esses arquivos e pastas já estejam publicados no repositório.

## Como Executar

1. Instale Python e as dependências usadas pelo código: TensorFlow, NumPy e Matplotlib.
2. Disponibilize as imagens nas pastas `dados/train` e `dados/val`, separadas em subpastas por classe. O nome das classes deve ser igual nos dois conjuntos.
3. Salve o código de treinamento em um arquivo Python no diretório esperado pela estrutura acima.
4. Execute o script com Python:

   ```bash
   python <script_de_treinamento>.py
   ```

O pipeline está configurado para até 20 épocas e processa, em sequência, os quatro modelos. Os checkpoints são gravados em `models/` e os gráficos em `assets/images/resultados/`.
