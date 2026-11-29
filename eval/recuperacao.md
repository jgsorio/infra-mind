# Experimento de recuperação (hit@k)

21 casos com fonte esperada · índice TF-IDF (char 3–5) com 35 trechos de 35 documentos.

| Consulta | hit@1 | hit@2 | hit@4 | hit@6 | MRR@6 |
|---|---|---|---|---|---|
| original | 90.5% | 100.0% | 100.0% | 100.0% | 0.952 |
| reescrita (triagem v3 salva) | 90.5% | 100.0% | 100.0% | 100.0% | 0.952 |

## Falhas em k = 4

- nenhuma

## Casos em que o documento aceito não ficou em 1º

- `t01` (original): 1º = KB-0042, aceito na posição 2
- `t14` (original): 1º = KB-0042, aceito na posição 2
- `t01` (reescrita (triagem v3 salva)): 1º = KB-0042, aceito na posição 2
- `t14` (reescrita (triagem v3 salva)): 1º = KB-0042, aceito na posição 2
