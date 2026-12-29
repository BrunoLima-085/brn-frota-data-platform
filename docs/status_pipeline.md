# Status do pipeline

- **Última execução:** 29/12/2026 19:00 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 28/12/2026
- **Duração:** 267 s (gerar 102 s, bronze 128 s, frota 2 s, telemetria 2 s, manutencao 1 s, gold 16 s, testes 6 s, retencao 1 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 28/12/2026 |
| Viagens (gold) | 114.620 |
| Alertas (gold) | 88.796 |
| Ordens de serviço (gold) | 234 |
| Outliers aguardando revisão | 41 |
| OS em quarentena | 3 |
| Tamanho do banco | 196 MB |

## Testes de qualidade

```
Relatório de qualidade — 29/12/2026 21:59:57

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
  bronze: 212
  silver.alertas: 95.609
  silver.viagens: 114.620
  silver.os_manutencao: 234
  gold.fato_alertas: 88.796
  gold.fato_utilizacao: 114.620
  gold.fato_manutencao: 234

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
