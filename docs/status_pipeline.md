# Status do pipeline

- **Última execução:** 22/12/2026 13:57 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 21/12/2026
- **Duração:** 290 s (gerar 89 s, bronze 146 s, frota 2 s, telemetria 11 s, manutencao 5 s, gold 18 s, testes 8 s, retencao 2 s, resumo 3 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 21/12/2026 |
| Viagens (gold) | 111.333 |
| Alertas (gold) | 86.157 |
| Ordens de serviço (gold) | 227 |
| Outliers aguardando revisão | 38 |
| OS em quarentena | 3 |
| Tamanho do banco | 188 MB |

## Testes de qualidade

```
Relatório de qualidade — 22/12/2026 16:57:11

[OK    ] gold   | fato_alertas = silver.alertas menos a regra do motor ocioso
[OK    ] gold   | fato_utilizacao = silver.viagens
[OK    ] gold   | fato_manutencao = silver.os_manutencao
[OK    ] silver | alertas/viagens com placa fora da dim_veiculo
[OK    ] silver | OS com placa fora da dim_veiculo (deveriam estar na quarentena)
[OK    ] bronze | lotes carregados e ainda não tratados
[OK    ] gold   | viagem com velocidade média implícita > 200 km/h
[OK    ] gold   | fato sem centro de custo (veículo sem alocação na data)
[OK    ] gold   | OS com datas do fluxo fora de ordem
[OK    ] gold   | OS com valor negociado acima do orçamento
[AVISO ] gold   | OS com veículo substituto sem placa do substituto -> 3
[OK    ] gold   | OS com status digitado diferente da etapa pelas datas
[OK    ] gold   | veículo ativo sem alocação vigente
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 38
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 191
  silver.alertas: 92.784
  silver.viagens: 111.333
  silver.os_manutencao: 227
  gold.fato_alertas: 86.157
  gold.fato_utilizacao: 111.333
  gold.fato_manutencao: 227

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
