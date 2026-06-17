# Análise de Falsos Diagnósticos Médicos e Desinformação

Projeto de Ciência de Dados

## Tema

Investigação do impacto da desinformação digital no aumento de falsos diagnósticos médicos. O projeto analisa como o uso excessivo de redes sociais, baixa confiança em profissionais de saúde e uso de fontes não confiáveis aumentam o risco de autodiagnósticos incorretos.

## Dataset

`dados_diagnosticos.csv` — 1000 registros sintéticos com variáveis comportamentais e de saúde digital.

| Variável | Descrição |
|---|---|
| `idade` | Idade do indivíduo (18–70) |
| `sexo` | M ou F |
| `escolaridade` | Fundamental, Medio ou Superior |
| `horas_redes_sociais` | Horas/dia em redes sociais (0–12) |
| `confia_internet_saude` | Confiança em informações de saúde na internet (0–10) |
| `confia_medico` | Confiança no médico (0–10) |
| `num_autodiagnosticos_ano` | Autodiagnósticos realizados no último ano (0–15) |
| `consulta_medico_regularmente` | 1 = sim, 0 = não |
| `fonte_principal` | Médico, Google, Redes Sociais ou Família/Amigos |
| `nivel_ansiedade` | Nível de ansiedade geral (0–10) |
| `diagnostico_incorreto` | **Target** — 1 = teve falso diagnóstico, 0 = não teve |

## Modelo

**Random Forest Classifier** para predição de falsos diagnósticos.

## Como executar

1. Instalar dependências:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn nbformat
   ```
2. Abrir e executar o notebook `analise_diagnosticos.ipynb` célula por célula no Jupyter ou VS Code.

## Estrutura

```
projeto-diagnosticos/
├── dados_diagnosticos.csv       # Dataset com 1000 registros
├── analise_diagnosticos.ipynb   # Notebook principal
└── README.md
```
