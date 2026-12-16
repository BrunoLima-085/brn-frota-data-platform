# Status do pipeline

- **Última execução:** 16/12/2026 06:36 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 15/12/2026
- **Duração:** 243 s (gerar 96 s, bronze 116 s, frota 1 s, telemetria 2 s, manutencao 1 s, gold 14 s, testes 4 s, retencao 1 s, resumo 2 s, dashboard 5 s)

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
Relatório de qualidade — 16/12/2026 09:36:36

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
