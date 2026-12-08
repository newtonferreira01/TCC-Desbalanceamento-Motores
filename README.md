# DETECÇÃO DE DESBALANCEAMENTO EM MOTORES ELÉTRICOS UTILIZANDO ANÁLISE AVANÇADA DE SINAIS DE VIBRAÇÃO E DEFORMAÇÃO

## Sobre o projeto

Este repositório reúne os materiais complementares do Trabalho de Conclusão de Curso (TCC), desenvolvido no Centro Universitário da Fundação Hermínio Ometto (FHO), em 2026.

O trabalho teve como objetivo **desenvolver e avaliar um protocolo experimental de monitoramento** da vibração e da deformação estrutural de um motor elétrico de indução trifásico, submetido à adição progressiva de massas excêntricas. Os resultados mostram alterações nas condições estudadas, **mas não validam o diagnóstico de diferentes falhas mecânicas**.

## Equipamentos utilizados

- Motor elétrico WEG W22, 0,37 kW, 2 polos e alimentação de 60 Hz.
- Acelerômetro triaxial Brüel & Kjær 4535-B (eixos X, Y e Z).
- Roseta extensométrica HBM de 350 Ω, configurada em meia-ponte Tipo I.
- Chassi National Instruments cDAQ-9178 e módulos NI 9234 e NI 9237.
- Software NI FlexLogger e arquivos de aquisição TDMS.
- Python, com NumPy, Pandas, SciPy e Matplotlib.

**Orientação dos eixos:** X = radial vertical; Y = axial; Z = radial horizontal.

## Metodologia

Foram realizadas **18 aquisições originais**, organizadas em três baterias de seis condições experimentais, com massas totais adicionadas de **0; 2,94; 5,86; 8,79; 11,71; 14,64 g**. As massas identificam as condições; o desbalanceamento resultante depende também das posições angulares e não corresponde necessariamente à soma das massas.

A taxa efetiva de amostragem foi de aproximadamente **4.266,67 Hz**. O processamento dos sinais utilizou filtro Butterworth na faixa de **10 a 1.000 Hz**, com análise de:

- Aceleração RMS nas três direções e velocidade RMS estimada por integração espectral.
- Espectros de frequência (FFT) e amplitude de picos selecionados.
- Deformação pico a pico (P2P), com reprocessamento do coeficiente de Poisson de 0,30 para 0,26.
- Tensão mecânica dinâmica estimada pela Lei de Hooke.
- Repetibilidade entre baterias e associação estatística entre vibração e deformação.

## Principais resultados

- Na Bateria 2, o RMS do **eixo X** passou de **0,0401 para 0,2024 g** e o do **eixo Z**, de **0,0462 para 0,3900 g**. O eixo Y apresentou variações menores e sem tendência crescente semelhante.
- No eixo Z, a velocidade RMS passou de aproximadamente **0,57 para 10,14 mm/s**.
- Foi observada uma componente espectral próxima de **59,6 Hz**. Ela **pode estar relacionada à rotação**, mas isso não foi confirmado, pois não houve medição direta com tacômetro.
- A deformação média P2P das três baterias passou de **23,5864 para 33,4847 µε**. Com módulo de elasticidade de referência **E = 110 GPa**, a tensão dinâmica P2P **estimada** variou de **2,5945 a 3,6833 MPa**. O cálculo com **E = 205 GPa** é apenas comparativo, não uma medição da tensão no suporte de aço.
- Os máximos coeficientes de variação foram **3,83% no RMS do eixo Z** e **3,28% na deformação P2P**. O maior valor de **R² foi 0,9920**, refletindo forte associação linear no conjunto avaliado, não precisão de diagnóstico.

**Limitações:** a rotação não foi medida diretamente; a estrutura e os apoios podem afetar a resposta; e outras falhas mecânicas não foram avaliadas. O protocolo representa uma base experimental para estudos futuros.

## Notebook e documentação

| Arquivo | Conteúdo |
|---|---|
| [Notebook Python](notebooks/Codigos_TCC_final_Explicado_Simples.ipynb) | Código original preservado, com explicações e seções correspondentes ao TCC |
| [Rastreabilidade](docs/RASTREABILIDADE.md) | Relação entre as tabelas, figuras, seções do TCC e cálculos |
| [Figuras](resultados/figuras/) | Figuras 5 a 9, exportadas a partir das análises |
| [Tabelas](resultados/tabelas/) | Tabelas 1 a 5 e resultados complementares em CSV |
| [Bibliotecas](requirements.txt) | Dependências do ambiente Python |
| [Orientações sobre dados](dados/README.md) | Organização dos TDMS para execução local |

### Figuras principais

| Figura | Visualizar |
|---|---|
| 5 — RMS por eixo | [Abrir](resultados/figuras/Figura_5_RMS_Bateria_2.png) |
| 6 — FFT da Bateria 2 | [Abrir](resultados/figuras/Figura_6_FFT_Bateria_2_18_paineis.png) |
| 7 — Deformação na carcaça | [Abrir](resultados/figuras/Figura_7_Deformacao_Poisson026.png) |
| 8 — Correlação vibração/deformação | [Abrir](resultados/figuras/Figura_8_Correlacao_multiaxial.png) |
| 9 — Regressão vibração/tensão estimada | [Abrir](resultados/figuras/Figura_9_Regressao_Poisson026_E110.png) |

## Como executar o notebook

1. Instale Python e Jupyter e execute `python -m pip install -r requirements.txt` na pasta do projeto.
2. Disponibilize, em seu computador, as três pastas `medição 1`, `medição 2` e `medição 3`, contendo seis arquivos TDMS por pasta, conforme [orientações sobre dados](dados/README.md).
3. O notebook contém um caminho local de referência. Configure `CAMINHO_BASE` para a sua pasta **ou** defina a variável de ambiente `TCC_DADOS` antes de iniciar o Jupyter.
4. Abra [o notebook](notebooks/Codigos_TCC_final_Explicado_Simples.ipynb) e execute as células em sequência.

Os arquivos `.tdms` brutos não estão neste repositório. **Sem os dados de aquisição, o código pode ser consultado, mas não é possível reproduzir integralmente os cálculos.** O notebook não altera os arquivos TDMS originais.

## Autores

- **Murilo Agostinho de Souza**
- **Newton Gabriel Ferreira**

**Orientador:** Prof. Dr. Daniel Augusto Pagi Ferreira  
**Instituição:** Centro Universitário da Fundação Hermínio Ometto (FHO)  
**Ano:** 2026

---

*Repositório acadêmico. Os gráficos e as tabelas se referem às condições experimentais descritas, não a uma validação industrial ou diagnóstico certificado.*
