# Status do pipeline

- **Última execução:** 28/12/2026 21:22 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 27/12/2026
- **Duração:** 242 s (gerar 69 s, bronze 131 s, frota 3 s, telemetria 3 s, manutencao 2 s, gold 17 s, testes 6 s, retencao 2 s, resumo 3 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 27/12/2026 |
| Viagens (gold) | 114.072 |
| Alertas (gold) | 88.283 |
| Ordens de serviço (gold) | 232 |
| Outliers aguardando revisão | 41 |
| OS em quarentena | 3 |
| Tamanho do banco | 195 MB |

## Testes de qualidade

```
Relatório de qualidade — 29/12/2026 00:22:33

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
  bronze: 209
  silver.alertas: 95.055
  silver.viagens: 114.072
  silver.os_manutencao: 232
  gold.fato_alertas: 88.283
  gold.fato_utilizacao: 114.072
  gold.fato_manutencao: 232

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
