# Status do pipeline

- **Última execução:** 29/11/2026 15:00 (horário de Fortaleza)
- **Resultado:** ✅ sucesso
- **Simulação até:** 28/11/2026
- **Duração:** 226 s (gerar 69 s, bronze 107 s, frota 2 s, telemetria 12 s, manutencao 5 s, gold 14 s, testes 4 s, retencao 2 s, resumo 3 s, dashboard 8 s)

| Indicador | Valor |
| --- | --- |
| Período dos dados | 01/05/2026 a 28/11/2026 |
| Viagens (gold) | 100.557 |
| Alertas (gold) | 77.793 |
| Ordens de serviço (gold) | 205 |
| Outliers aguardando revisão | 35 |
| OS em quarentena | 3 |
| Tamanho do banco | 260 MB |

## Testes de qualidade

```
Relatório de qualidade — 29/11/2026 17:59:47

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
  bronze: 122
  silver.alertas: 83.781
  silver.viagens: 100.557
  silver.os_manutencao: 205
  gold.fato_alertas: 77.793
  gold.fato_utilizacao: 100.557
  gold.fato_manutencao: 205

15 testes | 12 OK | 3 aviso(s) | 0 crítico(s) falhando
```
