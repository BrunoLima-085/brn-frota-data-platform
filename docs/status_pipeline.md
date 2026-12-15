# Status do pipeline

- **Última execução:** 15/12/2026 03:49 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 14/12/2026
- **Duração:** 264 s (gerar 93 s, bronze 120 s, frota 2 s, telemetria 9 s, manutencao 4 s, gold 19 s, testes 8 s, retencao 2 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 14/12/2026 |
| Viagens (gold) | 107.978 |
| Alertas (gold) | 83.627 |
| Ordens de serviço (gold) | 222 |
| Outliers aguardando revisão | 37 |
| OS em quarentena | 3 |
| Tamanho do banco | 285 MB |

## Testes de qualidade

```
Relatório de qualidade — 15/12/2026 06:49:19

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
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 37
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 170
  silver.alertas: 90.051
  silver.viagens: 107.978
  silver.os_manutencao: 222
  gold.fato_alertas: 83.627
  gold.fato_utilizacao: 107.978
  gold.fato_manutencao: 222

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
