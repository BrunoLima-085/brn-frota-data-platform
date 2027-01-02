# Status do pipeline

- **Última execução:** 02/01/2027 13:25 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 01/01/2027
- **Duração:** 276 s (gerar 84 s, bronze 140 s, frota 2 s, telemetria 11 s, manutencao 5 s, gold 17 s, testes 4 s, retencao 3 s, resumo 2 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 01/01/2027 |
| Viagens (gold) | 116.800 |
| Alertas (gold) | 90.694 |
| Ordens de serviço (gold) | 234 |
| Outliers aguardando revisão | 42 |
| OS em quarentena | 3 |
| Tamanho do banco | 200 MB |

## Testes de qualidade

```
Relatório de qualidade — 02/01/2027 16:25:16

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
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 42
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 224
  silver.alertas: 97.645
  silver.viagens: 116.800
  silver.os_manutencao: 234
  gold.fato_alertas: 90.694
  gold.fato_utilizacao: 116.800
  gold.fato_manutencao: 234

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
