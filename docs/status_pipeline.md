# Status do pipeline

- **Última execução:** 23/12/2026 13:46 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 22/12/2026
- **Duração:** 298 s (gerar 103 s, bronze 143 s, frota 2 s, telemetria 10 s, manutencao 4 s, gold 20 s, testes 6 s, retencao 2 s, resumo 2 s, dashboard 6 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 22/12/2026 |
| Viagens (gold) | 111.880 |
| Alertas (gold) | 86.647 |
| Ordens de serviço (gold) | 228 |
| Outliers aguardando revisão | 38 |
| OS em quarentena | 3 |
| Tamanho do banco | 190 MB |

## Testes de qualidade

```
Relatório de qualidade — 23/12/2026 16:46:13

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
  bronze: 194
  silver.alertas: 93.314
  silver.viagens: 111.880
  silver.os_manutencao: 228
  gold.fato_alertas: 86.647
  gold.fato_utilizacao: 111.880
  gold.fato_manutencao: 228

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
