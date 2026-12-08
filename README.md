# DETECÇÃO DE DESBALANCEAMENTO EM MOTORES ELÉTRICOS UTILIZANDO ANÁLISE AVANÇADA DE SINAIS DE VIBRAÇÃO E DEFORMAÇÃO

## Sobre o projeto

Este repositório reúne os materiais complementares do Trabalho de Conclusão de Curso (TCC), desenvolvido no Centro Universitário da Fundação Hermínio Ometto (FHO), em 2026.

O objetivo do trabalho foi desenvolver e avaliar um método experimental para acompanhar a **vibração e a deformação de um motor elétrico**.

Para isso, adicionamos massas a um disco instalado no motor e analisamos como seu comportamento mudava.

Utilizamos sensores e códigos em Python para coletar, processar e comparar os resultados.

O estudo demonstrou alterações na vibração e na deformação, mas não teve como objetivo comprovar o diagnóstico de diferentes falhas mecânicas.

## Equipamentos utilizados

- **Motor:** WEG W22, trifásico, 0,37 kW, 2 polos e 60 Hz.
- **Acelerômetro:** Brüel & Kjær 4535-B, responsável por medir a vibração nos três eixos.
- **Roseta extensométrica:** HBM de 350 Ω, utilizada para medir a deformação da carcaça.
- **Sistema de aquisição:** National Instruments cDAQ-9178.
- **Módulos:** NI 9234 (vibração) e NI 9237 (deformação).
- **Software de aquisição:** NI FlexLogger.
- **Processamento:** Python, utilizando NumPy, Pandas, SciPy e Matplotlib.

**Direções medidas:** X = radial vertical; Y = axial; Z = radial horizontal.

## Como os ensaios foram realizados

Foram realizadas **18 aquisições**, divididas em três baterias de seis medições.

Em cada bateria, adicionamos gradualmente massas a um disco impresso em 3D, passando de 0 até 14,64 g.

Essas massas representam as condições dos ensaios. O desbalanceamento real também depende da posição dos parafusos no disco.

Os sinais foram registrados pelo FlexLogger, com uma frequência de amostragem de aproximadamente **4.266,67 Hz**.

Depois, utilizamos o Python para:

- Calcular os níveis de vibração do motor.
- Identificar as frequências presentes nos sinais.
- Analisar a deformação registrada pela roseta.
- Estimar a tensão mecânica na região instrumentada.
- Comparar os resultados das três baterias.

## Principais resultados

A vibração aumentou principalmente nos eixos X e Z, que representam as direções radiais do motor.

No eixo Z, a velocidade RMS aumentou de aproximadamente **0,57 para 10,14 mm/s**.

Também identificamos uma frequência próxima de **59,6 Hz**, que pode estar relacionada à rotação do motor. Entretanto, essa relação não foi confirmada, pois a rotação não foi medida diretamente.

A deformação média pico a pico aumentou de aproximadamente **23,59 para 33,48 µε**. A tensão mecânica estimada passou de **2,59 para 3,68 MPa**.

As três baterias apresentaram resultados semelhantes, indicando boa repetibilidade nas condições estudadas.

O trabalho mostrou que os dois sensores conseguem acompanhar alterações no comportamento do motor, mas novos estudos são necessários para identificar diferentes tipos de falha.

## Materiais complementares

Este repositório contém fotografias, documentos e códigos utilizados durante o desenvolvimento do TCC.

Os arquivos estão organizados nas seguintes pastas:

- [Notebooks](./notebooks/) — códigos Python utilizados para analisar os dados e gerar os resultados.
- [Disco impresso em 3D](./disco-impresso-3d/) — fotografias e desenho da peça utilizada nos ensaios.
- [Instrumentação e aquisição](./instrumentacao-e-aquisicao/) — sistema National Instruments, módulos e registros de aquisição.
- [Massas e pesagem](./massas-e-pesagem/) — fotografias das massas utilizadas.
- [Preparação e proteção](./preparacao-e-protecao/) — materiais utilizados na preparação e proteção dos sensores.
- [Sensores e calibração](./sensores-e-calibracao/) — fotografias do acelerômetro, da roseta e documentos de calibração.

As principais figuras, tabelas e análises dos resultados estão apresentadas no TCC. Este GitHub reúne materiais adicionais para complementar essas informações.

## Códigos Python

O notebook reúne os códigos utilizados para processar os sinais registrados durante os ensaios.

**[Acessar o notebook Jupyter](./notebooks/Codigos_TCC_final_Explicado_Simples.ipynb)**

O arquivo contém explicações sobre os cálculos realizados e indica quais partes do código foram utilizadas para gerar as tabelas e figuras do trabalho.

Para executar os códigos em outro computador, é necessário instalar as bibliotecas Python utilizadas, disponibilizar os arquivos TDMS originais e configurar o caminho da pasta de dados no notebook.

**Observação:** os arquivos TDMS originais não foram publicados neste repositório. Sem eles, é possível consultar os códigos, mas não reproduzir completamente os cálculos.

## Autores

**Murilo Agostinho de Souza**

**Newton Gabriel Ferreira**

**Orientador:** Prof. Dr. Daniel Augusto Pagi Ferreira

**Instituição:** Centro Universitário da Fundação Hermínio Ometto (FHO)

**Ano:** 2026

---

Este repositório possui finalidade acadêmica e reúne materiais complementares utilizados no desenvolvimento do TCC.
