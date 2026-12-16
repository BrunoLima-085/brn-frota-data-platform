# Status do pipeline

- **Última execução:** 16/12/2026 01:27 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 15/12/2026
- **Duração:** 267 s (gerar 103 s, bronze 116 s, frota 2 s, telemetria 10 s, manutencao 4 s, gold 15 s, testes 5 s, retencao 2 s, resumo 2 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 15/12/2026 |
| Viagens (gold) | 108.529 |
| Alertas (gold) | 84.112 |
| Ordens de serviço (gold) | 224 |
| Outliers aguardando revisão | 37 |
| OS em quarentena | 3 |
| Tamanho do banco | 287 MB |

## Testes de qualidade

```
Relatório de qualidade — 16/12/2026 04:26:54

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
  bronze: 173
  silver.alertas: 90.572
  silver.viagens: 108.529
  silver.os_manutencao: 224
  gold.fato_alertas: 84.112
  gold.fato_utilizacao: 108.529
  gold.fato_manutencao: 224

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
