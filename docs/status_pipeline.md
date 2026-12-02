# Status do pipeline

- **Última execução:** 02/12/2026 04:03 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 01/12/2026
- **Duração:** 208 s (gerar 74 s, bronze 93 s, frota 2 s, telemetria 9 s, manutencao 3 s, gold 14 s, testes 4 s, retencao 1 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 01/12/2026 |
| Viagens (gold) | 101.911 |
| Alertas (gold) | 78.795 |
| Ordens de serviço (gold) | 209 |
| Outliers aguardando revisão | 35 |
| OS em quarentena | 3 |
| Tamanho do banco | 264 MB |

## Testes de qualidade

```
Relatório de qualidade — 02/12/2026 07:03:21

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
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 35
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 131
  silver.alertas: 84.866
  silver.viagens: 101.911
  silver.os_manutencao: 209
  gold.fato_alertas: 78.795
  gold.fato_utilizacao: 101.911
  gold.fato_manutencao: 209

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
