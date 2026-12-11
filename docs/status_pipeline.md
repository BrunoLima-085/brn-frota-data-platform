# Status do pipeline

- **Última execução:** 11/12/2026 04:52 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 10/12/2026
- **Duração:** 222 s (gerar 72 s, bronze 94 s, frota 1 s, telemetria 9 s, manutencao 3 s, gold 21 s, testes 12 s, retencao 1 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 10/12/2026 |
| Viagens (gold) | 106.308 |
| Alertas (gold) | 82.409 |
| Ordens de serviço (gold) | 216 |
| Outliers aguardando revisão | 36 |
| OS em quarentena | 3 |
| Tamanho do banco | 280 MB |

## Testes de qualidade

```
Relatório de qualidade — 11/12/2026 07:52:32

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
  bronze: 158
  silver.alertas: 88.741
  silver.viagens: 106.308
  silver.os_manutencao: 216
  gold.fato_alertas: 82.409
  gold.fato_utilizacao: 106.308
  gold.fato_manutencao: 216

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
