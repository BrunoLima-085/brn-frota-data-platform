# Status do pipeline

- **Última execução:** 10/12/2026 03:01 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 09/12/2026
- **Duração:** 222 s (gerar 59 s, bronze 113 s, frota 2 s, telemetria 11 s, manutencao 5 s, gold 15 s, testes 6 s, retencao 2 s, resumo 3 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 09/12/2026 |
| Viagens (gold) | 105.780 |
| Alertas (gold) | 81.915 |
| Ordens de serviço (gold) | 216 |
| Outliers aguardando revisão | 36 |
| OS em quarentena | 3 |
| Tamanho do banco | 278 MB |

## Testes de qualidade

```
Relatório de qualidade — 10/12/2026 06:00:57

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
  bronze: 155
  silver.alertas: 88.213
  silver.viagens: 105.780
  silver.os_manutencao: 216
  gold.fato_alertas: 81.915
  gold.fato_utilizacao: 105.780
  gold.fato_manutencao: 216

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
