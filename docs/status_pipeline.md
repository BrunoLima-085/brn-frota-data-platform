# Status do pipeline

- **Última execução:** 26/12/2026 16:47 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 25/12/2026
- **Duração:** 258 s (gerar 93 s, bronze 127 s, frota 2 s, telemetria 3 s, manutencao 1 s, gold 16 s, testes 5 s, retencao 2 s, resumo 2 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 25/12/2026 |
| Viagens (gold) | 113.520 |
| Alertas (gold) | 88.092 |
| Ordens de serviço (gold) | 231 |
| Outliers aguardando revisão | 41 |
| OS em quarentena | 3 |
| Tamanho do banco | 195 MB |

## Testes de qualidade

```
Relatório de qualidade — 26/12/2026 19:47:29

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
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 41
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 203
  silver.alertas: 94.841
  silver.viagens: 113.520
  silver.os_manutencao: 231
  gold.fato_alertas: 88.092
  gold.fato_utilizacao: 113.520
  gold.fato_manutencao: 231

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
