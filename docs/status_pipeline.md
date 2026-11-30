# Status do pipeline

- **Última execução:** 30/11/2026 19:44 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 29/11/2026
- **Duração:** 228 s (gerar 88 s, bronze 100 s, frota 1 s, telemetria 7 s, manutencao 3 s, gold 15 s, testes 5 s, retencao 1 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 29/11/2026 |
| Viagens (gold) | 100.772 |
| Alertas (gold) | 77.823 |
| Ordens de serviço (gold) | 205 |
| Outliers aguardando revisão | 35 |
| OS em quarentena | 3 |
| Tamanho do banco | 260 MB |

## Testes de qualidade

```
Relatório de qualidade — 30/11/2026 22:44:41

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
  bronze: 125
  silver.alertas: 83.816
  silver.viagens: 100.772
  silver.os_manutencao: 205
  gold.fato_alertas: 77.823
  gold.fato_utilizacao: 100.772
  gold.fato_manutencao: 205

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
