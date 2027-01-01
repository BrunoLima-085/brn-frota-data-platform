# Status do pipeline

- **Última execução:** 01/01/2027 14:35 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 31/12/2026
- **Duração:** 294 s (gerar 107 s, bronze 135 s, frota 2 s, telemetria 8 s, manutencao 3 s, gold 22 s, testes 6 s, retencao 2 s, resumo 2 s, dashboard 7 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 31/12/2026 |
| Viagens (gold) | 116.281 |
| Alertas (gold) | 90.186 |
| Ordens de serviço (gold) | 234 |
| Outliers aguardando revisão | 42 |
| OS em quarentena | 3 |
| Tamanho do banco | 199 MB |

## Testes de qualidade

```
Relatório de qualidade — 01/01/2027 17:35:48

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
  bronze: 221
  silver.alertas: 97.105
  silver.viagens: 116.281
  silver.os_manutencao: 234
  gold.fato_alertas: 90.186
  gold.fato_utilizacao: 116.281
  gold.fato_manutencao: 234

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
