# Status do pipeline

- **Última execução:** 20/12/2026 16:40 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 19/12/2026
- **Duração:** 251 s (gerar 101 s, bronze 118 s, frota 1 s, telemetria 2 s, manutencao 1 s, gold 16 s, testes 4 s, retencao 1 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 19/12/2026 |
| Viagens (gold) | 110.590 |
| Alertas (gold) | 85.694 |
| Ordens de serviço (gold) | 227 |
| Outliers aguardando revisão | 38 |
| OS em quarentena | 3 |
| Tamanho do banco | 294 MB |

## Testes de qualidade

```
Relatório de qualidade — 20/12/2026 19:40:06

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
[AVISO ] silver | outliers aguardando revisão (Pendente) -> 38
[AVISO ] silver | OS em quarentena -> 3

Contagens:
  bronze: 185
  silver.alertas: 92.274
  silver.viagens: 110.590
  silver.os_manutencao: 227
  gold.fato_alertas: 85.694
  gold.fato_utilizacao: 110.590
  gold.fato_manutencao: 227

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
