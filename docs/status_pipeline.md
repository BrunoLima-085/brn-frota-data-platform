# Status do pipeline

- **Última execução:** 06/12/2026 15:01 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 05/12/2026
- **Duração:** 290 s (gerar 99 s, bronze 136 s, frota 2 s, telemetria 12 s, manutencao 5 s, gold 17 s, testes 7 s, retencao 2 s, resumo 3 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 05/12/2026 |
| Viagens (gold) | 103.926 |
| Alertas (gold) | 80.459 |
| Ordens de serviço (gold) | 212 |
| Outliers aguardando revisão | 36 |
| OS em quarentena | 3 |
| Tamanho do banco | 271 MB |

## Testes de qualidade

```
Relatório de qualidade — 06/12/2026 18:01:18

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
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 36
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 143
  silver.alertas: 86.645
  silver.viagens: 103.926
  silver.os_manutencao: 212
  gold.fato_alertas: 80.459
  gold.fato_utilizacao: 103.926
  gold.fato_manutencao: 212

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
