# Status do pipeline

- **Última execução:** 18/12/2026 21:48 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 17/12/2026
- **Duração:** 260 s (gerar 99 s, bronze 125 s, frota 2 s, telemetria 2 s, manutencao 1 s, gold 16 s, testes 5 s, retencao 2 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 17/12/2026 |
| Viagens (gold) | 109.625 |
| Alertas (gold) | 85.046 |
| Ordens de serviço (gold) | 226 |
| Outliers aguardando revisão | 37 |
| OS em quarentena | 3 |
| Tamanho do banco | 291 MB |

## Testes de qualidade

```
Relatório de qualidade — 19/12/2026 00:48:46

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
  bronze: 179
  silver.alertas: 91.554
  silver.viagens: 109.625
  silver.os_manutencao: 226
  gold.fato_alertas: 85.046
  gold.fato_utilizacao: 109.625
  gold.fato_manutencao: 226

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
