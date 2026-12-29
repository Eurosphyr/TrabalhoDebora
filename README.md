# TrabalhoDebora — trabalhos 2 e 3

Dois trabalhos de faculdade (2022, INI-1B turma BB — assinados por Miguel e
Yuri) escritos em C dentro de arquivos `.cpp`.

## O que fazem

- **`Trabalho 2_Débora.cpp`** — mensalidade com reajuste por tipo de usuário:
  o programa lê o valor da mensalidade e o tipo (1, 2 ou 3, com validação em
  laço `do/while`) e aplica multiplicador de 10%, 15% ou 20%.
- **`Trabalho 3_Débora.cpp`** — salário semanal com adicional de hora extra:
  lê horas trabalhadas na semana e valor da hora. Até 40h, sem adicional; de
  41 a 60h, bônus de 50% sobre as horas excedentes; acima de 60h, as horas
  entre 41–60 valem 1,5x e as restantes 2x. Usa a extensão GNU de case com
  intervalo (`case 0 ... 40`), por isso precisa compilar com GCC.

## Como compilar/rodar

```bash
gcc -x c "Trabalho 2_Débora.cpp" -o trab2 && ./trab2
gcc -x c "Trabalho 3_Débora.cpp" -o trab3 && ./trab3
```

`-x c` porque os fontes são C puro mesmo, apesar da extensão `.cpp`.