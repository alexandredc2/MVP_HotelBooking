# Análise de Reservas em Dois Hóteis Portugueses

MVP de Análise de Dados e Boas Práticas: análise exploratória e pré-processamento da base *Hotel Booking Demand*.

**Autor:** Alexandre Caspechaque

**Google Colab:** [[https://colab.research.google.com/drive/1S-0khMHjJX1XtWKy3oBP0VJZLWXCW4BI#scrollTo=mvp-46](https://colab.research.google.com/drive/1S-0khMHjJX1XtWKy3oBP0VJZLWXCW4BI?usp=sharing)](https://colab.research.google.com/drive/1S-0khMHjJX1XtWKy3oBP0VJZLWXCW4BI?usp=sharing)

## Perguntas

- **H1:** Reservas feitas com maior antecedência têm maior taxa de cancelamento?
- **H2:** A taxa de cancelamento varia conforme o segmento de mercado, e essa diferença aparece nos dois tipos de hotel?

## Principais resultados

- **H1:** a taxa sobe de 9,6% (até 7 dias de antecedência) para 67,7% (mais de um ano). Sem as linhas repetidas, o aumento é mais suave, de 8,4% para 40,9%.
- **H2:** agências online cancelam mais que reservas diretas nos dois hotéis. Já as taxas de grupos e de agências tradicionais dependem do tratamento das linhas repetidas.

São associações descritivas, que não provam causa.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `MVP Alexandre Caspechaque.ipynb` | Relatório completo, com código e resultados |
| `hotel_bookings.csv` | Cópia dos dados originais |

## Fonte dos dados

ANTONIO, N.; DE ALMEIDA, A.; NUNES, L. Hotel booking demand datasets. *Data in Brief*, v. 22, p. 41–49, 2019. https://doi.org/10.1016/j.dib.2018.11.126 (artigo sob licença CC BY 4.0)
