# Status do pipeline

- **Última execução:** 30/12/2026 14:09 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 29/12/2026
- **Duração:** 262 s (gerar 65 s, bronze 139 s, frota 2 s, telemetria 12 s, manutencao 5 s, gold 20 s, testes 6 s, retencao 3 s, resumo 3 s, dashboard 8 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 29/12/2026 |
| Viagens (gold) | 115.179 |
| Alertas (gold) | 89.238 |
| Ordens de serviço (gold) | 234 |
| Outliers aguardando revisão | 42 |
| OS em quarentena | 3 |
| Tamanho do banco | 197 MB |

## Testes de qualidade

```
Relatório de qualidade — 30/12/2026 17:09:10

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
  bronze: 215
  silver.alertas: 96.089
  silver.viagens: 115.179
  silver.os_manutencao: 234
  gold.fato_alertas: 89.238
  gold.fato_utilizacao: 115.179
  gold.fato_manutencao: 234

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
