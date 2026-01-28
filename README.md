# MMI 4×4 90° Hybrid

Projeto de simulação e análise de um interferômetro multimodo (MMI - Multi-Mode Interferometer) 4×4 com configuração híbrida de 90°.

## Descrição

Este projeto realiza simulações ópticas de um dispositivo MMI 4×4 utilizando diferentes metodologias de análise:

- **FDTD (Finite-Difference Time-Domain)**: Simulação eletromagnética no domínio do tempo
- **MODE**: Análise de modos de propagação e características fundamentais
- **EME (Eigen-Mode Expansion)**: Propagação de modos próprios

## Arquivos do Projeto

### Notebooks Jupyter
- **`MMI_MODE.ipynb`**: Análise de modos do MMI, cálculo de parâmetros fundamentais e dimensionamento
- **`MMI_FDTD.ipynb`**: Simulação FDTD completa do dispositivo com varredura de comprimentos de onda

### Arquivos de Simulação (Lumerical)
- **`FSimulacao MMI - FDTD.fsp`**: Arquivo de projeto FDTD configurado no Lumerical
- **`MMI_SIMULACAO - EME.lms`**: Arquivo de projeto MODE/EME configurado no Lumerical

### Documentação
- **`Multimode_Inteferometer__MMI__4x4_90__hybrid.pdf`**: Descrição técnica detalhada do dispositivo
- **`Projeto Final - Apresentação.pdf`**: Apresentação do projeto

## Especificações Técnicas

### Parâmetros do Dispositivo
- **Comprimento de onda central**: 1550 nm
- **Materiais**:
  - Guia de onda: Silício (Si) - Palik
  - Substrato/Cladding: SiO₂ (vidro) - Palik
- **Índices de refração**:
  - Cladding (SiO₂): n_c = 1.444
  - Guia de onda (Si): n_r = 3.476
- **Dimensões**:
  - Altura: 220 nm
  - Espessura: 480 nm
  - Largura do MMI (W_m): 10 μm
  - Número de modos (N): 4

### Parâmetros de Simulação
- **Faixa de comprimentos de onda**: 1530 nm - 1570 nm
- **Pontos de frequência**: 25 pontos
- **Acurácia de malha**: 2
- **Tempo de simulação**: Calculado dinamicamente baseado na geometria

## Requisitos

### Software
- **Lumerical FDTD Solutions** (v2.21 ou compatível)
- **Python 3.7+** com as seguintes bibliotecas:
  - NumPy
  - SciPy
  - Matplotlib
  - Pandas
  - IPython/Jupyter

### Hardware
- Processador multi-core recomendado
- Mínimo 8GB de RAM
- Espaço em disco: ~500MB para resultados de simulação

## Como Usar

### 1. Análise de Modos (MODE)
```bash
jupyter notebook MMI_MODE.ipynb
```
Este notebook realiza:
- Cálculo de parâmetros de modo
- Determinação da largura efetiva (W_e)
- Cálculo do comprimento do MMI (L)
- Dimensionamento do dispositivo

### 2. Simulação FDTD
```bash
jupyter notebook MMI_FDTD.ipynb
```
Este notebook executa:
- Construção do modelo 3D do dispositivo
- Configuração das fontes de excitação
- Simulação FDTD completa
- Coleta e análise de resultados

### 3. Simulação EME (Lumerical MODE)
Abra o arquivo `MMI_SIMULACAO - EME.lms` no Lumerical MODE para análise com método EME.

## Estrutura do Dispositivo

O MMI 4×4 híbrido de 90° consiste em:

1. **Guias de onda de entrada/saída**: 4 portas com tappers de transição
2. **Caixa central MMI**: Região de interferência multimodo
3. **Substrato de suporte**: Camada de SiO₂ para isolamento térmico e óptico
4. **Tappers de transição**: Conexão gradual entre guias e MMI

## Configuração do Ambiente

### Instalação de Dependências Python
```bash
pip install numpy scipy matplotlib pandas jupyter
```

### Configuração da API Lumerical
Os notebooks importam a API Python do Lumerical automaticamente. Certifique-se de que o Lumerical está instalado no caminho padrão ou atualize o caminho no código.

## Resultados Esperados

As simulações produzem:
- Distribuição de campos eletromagnéticos (E e H)
- Potência em cada porta de saída
- Espectro de transmissão
- Eficiência de acoplamento
- Características de dispersão

## Notas Importantes

- As simulações são computacionalmente intensivas e podem levar vários minutos a horas
- A acurácia dos resultados depende da qualidade da malha e tempo de simulação
- Recomenda-se executar as análises de modo antes das simulações FDTD para otimização de dimensões
- Todos os comprimentos estão em metros nas variáveis, mas em micrômetros (μm) ou nanômetros (nm) nos cálculos

## Autor

Projeto desenvolvido para análise de dispositivos fotônicos integrados.

## Referências

- Multimode Interferometer theory and design
- Lumerical FDTD documentation
- Photonic integrated circuits and silicon photonics

---

**Última atualização**: Dezembro de 2024
