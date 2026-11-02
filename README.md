# DETECÇÃO DE DESBALANCEAMENTO EM MOTORES ELÉTRICOS UTILIZANDO ANÁLISE AVANÇADA DE SINAIS DE VIBRAÇÃO E DEFORMAÇÃO

## Sobre o projeto

Este repositório reúne os materiais complementares do Trabalho de Conclusão de Curso (TCC) desenvolvido no Centro Universitário da Fundação Hermínio Ometto (FHO), em 2026.

O projeto tem como objetivo identificar os efeitos do desbalanceamento em um motor elétrico de indução trifásico, utilizando medições de vibração e deformação estrutural, com processamento dos dados em Python.

## Equipamentos utilizados

- Motor elétrico WEG W22, 0,37 kW, 2 polos e 60 Hz.
- Acelerômetro triaxial Brüel & Kjær 4535-B.
- Roseta extensométrica HBM de 350 Ω.
- Sistema National Instruments cDAQ-9178.
- Módulos NI 9234 e NI 9237.
- Software NI FlexLogger.
- Python para processamento dos sinais.

## Metodologia

Foram realizados 18 ensaios, divididos em três baterias experimentais. Em cada bateria, foram analisadas seis condições, com massas adicionadas gradualmente a um disco fixado no eixo do motor, variando de 0 a 14,64 g.

Os sinais foram adquiridos com frequência efetiva de aproximadamente 4266,67 Hz e processados em Python para obter:

- Aceleração RMS nos três eixos (X, Y e Z).
- Velocidade RMS de vibração.
- Análise de frequências por FFT.
- Deformação estrutural em microstrain (µε).
- Estimativa de tensão mecânica pela Lei de Hooke.
- Análises estatísticas e correlação entre vibração e deformação.

## Principais resultados

Os ensaios apresentaram boa repetibilidade, com coeficiente de variação máximo de 3,83% na aceleração RMS axial.

No eixo Z, a velocidade RMS aumentou de 0,57 mm/s para 10,14 mm/s. A análise FFT identificou o crescimento da componente próxima de 60 Hz, compatível com a frequência estimada de rotação do motor.

A tensão dinâmica pico a pico estimada pela Lei de Hooke atingiu 3,57 MPa. A análise estatística apresentou coeficiente de determinação máximo de R² = 0,9920, indicando uma forte associação entre as medições de vibração e deformação.

## Materiais complementares

Este repositório será organizado para disponibilizar:

- Códigos Python utilizados no processamento dos sinais.
- Gráficos e resultados adicionais dos ensaios.
- Fotografias da bancada experimental e dos sensores.
- Informações técnicas sobre a instrumentação e a aquisição de dados.
- Documentação complementar do projeto.

## Autores

- Murilo Agostinho de Souza
- Newton Gabriel Ferreira

**Orientador:** Prof. Dr. Daniel Augusto Pagi Ferreira

**Instituição:** Centro Universitário da Fundação Hermínio Ometto (FHO)

**Ano:** 2026

---

Este repositório tem finalidade acadêmica e reúne materiais de apoio ao estudo experimental do desbalanceamento em motores elétricos.
