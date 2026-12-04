# Status do pipeline

- **Última execução:** 04/12/2026 07:46 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 03/12/2026
- **Duração:** 213 s (gerar 56 s, bronze 105 s, frota 2 s, telemetria 11 s, manutencao 5 s, gold 15 s, testes 6 s, retencao 2 s, resumo 3 s, dashboard 9 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 03/12/2026 |
| Viagens (gold) | 103.011 |
| Alertas (gold) | 79.784 |
| Ordens de serviço (gold) | 211 |
| Outliers aguardando revisão | 36 |
| OS em quarentena | 3 |
| Tamanho do banco | 268 MB |

## Testes de qualidade

```
Relatório de qualidade — 04/12/2026 10:46:43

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
  bronze: 137
  silver.alertas: 85.922
  silver.viagens: 103.011
  silver.os_manutencao: 211
  gold.fato_alertas: 79.784
  gold.fato_utilizacao: 103.011
  gold.fato_manutencao: 211

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
