# Status do pipeline

- **Última execução:** 12/12/2026 04:55 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 11/12/2026
- **Duração:** 228 s (gerar 60 s, bronze 115 s, frota 2 s, telemetria 12 s, manutencao 5 s, gold 16 s, testes 6 s, retencao 2 s, resumo 3 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 11/12/2026 |
| Viagens (gold) | 106.836 |
| Alertas (gold) | 82.904 |
| Ordens de serviço (gold) | 218 |
| Outliers aguardando revisão | 37 |
| OS em quarentena | 3 |
| Tamanho do banco | 282 MB |

## Testes de qualidade

```
Relatório de qualidade — 12/12/2026 07:55:22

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
  bronze: 161
  silver.alertas: 89.268
  silver.viagens: 106.836
  silver.os_manutencao: 218
  gold.fato_alertas: 82.904
  gold.fato_utilizacao: 106.836
  gold.fato_manutencao: 218

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
