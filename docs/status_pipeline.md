# Status do pipeline

- **Última execução:** 01/12/2026 03:12 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 30/11/2026
- **Duração:** 234 s (gerar 69 s, bronze 111 s, frota 2 s, telemetria 11 s, manutencao 5 s, gold 17 s, testes 5 s, retencao 2 s, resumo 3 s, dashboard 9 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 30/11/2026 |
| Viagens (gold) | 101.348 |
| Alertas (gold) | 78.289 |
| Ordens de serviço (gold) | 207 |
| Outliers aguardando revisão | 35 |
| OS em quarentena | 3 |
| Tamanho do banco | 262 MB |

## Testes de qualidade

```
Relatório de qualidade — 01/12/2026 06:12:25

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
  bronze: 128
  silver.alertas: 84.327
  silver.viagens: 101.348
  silver.os_manutencao: 207
  gold.fato_alertas: 78.289
  gold.fato_utilizacao: 101.348
  gold.fato_manutencao: 207

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
