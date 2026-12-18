# Diagnóstico

## Agente e modelo

OpenCode, modelo opencode/big-pickle.

## Trecho do log entregue ao agente

```text
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
E         Full diff: (-: missing in left side, +: extra in left side)
E           {
E         -     '2026-03-01': 4990,
E         +     '2026-03-02': 4990,
E           }

tests/test_relatorio.py:22: AssertionError
========================= 1 failed, 6 passed in 0.02s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente

`loja/relatorio.py` convertia o timestamp com `datetime.fromtimestamp(criado_em)` sem informar o fuso horário. Assim, a data do pedido dependia do `TZ` da máquina: no runner do GitHub Actions, que roda em UTC, `2026-03-02 01:30 UTC` virava 02/03, enquanto no horário da loja (Campina Grande, UTC-3) são 22:30 de 01/03. Os testes gravam os instantes em UTC e esperam o fechamento do caixa no horário local da loja, que é fixo, não o do ambiente onde o código roda.

## A causa estava certa?

Sim. Verifiquei reproduzindo a falha localmente com `TZ=UTC .venv/bin/pytest -q tests/test_relatorio.py` (1 falha, mesma data 2026-03-02) e com `TZ=America/Recife` (3 testes passam). Também confirmei a conversão do instante: ele é `2026-03-02 01:30:00+00:00` em UTC e `2026-03-01 22:30:00-03:00` em Recife. O único job que falhou foi `test`; `lint` e `build` não dependem do fuso.

## Correção aplicada

Defini `FUSO_LOJA = ZoneInfo("America/Recife")` em `loja/relatorio.py` e passei esse fuso para `datetime.fromtimestamp(criado_em, FUSO_LOJA)`. Também adicionei `tzdata` a `requirements.txt` para garantir o banco de fusos em sistemas que não trazem o IANA (como Windows), e o Dockerfile instala esse requisito. A suíte passa agora com `TZ=UTC`, `TZ=America/Recife`, `TZ=Asia/Tokyo` e `TZ=America/Los_Angeles`, e `ruff check .` continua limpo. Não alterei `tests/`, o workflow nem o Dockerfile. Recusei a alternativa de definir `TZ` ou `FUSO` no ambiente do CI: isso esconderia o erro apenas no runner e continuaria errado em outras máquinas.
