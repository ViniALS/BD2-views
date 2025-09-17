Universidade Feevale
Banco de Dados II

Avaliação Prática sobre Views
(valerá nota na composição da avaliação da disciplina)


IMPORTANTE: para alunos cuja matrícula termina com um número ÍMPAR.

Criar uma view consolidando as informações bancárias relacionadas às contas. A view deve retornar:
- código e nome da agência
- número da conta
- nome do correntista
- saldo na conta corrente
- SALDO ATUALIZADO (TOTAL) em fundos de investimento (considerar o valor de cota da data mais recente) 
- média de gastos com cartão de crédito nos últimos 3 meses.

Observação: a lógica de cálculo do SALDO ATUALIZADO (TOTAL) foi explicada na especificação dos exercícios 5 e 6. Caso você não tenha feito estes exercícios, sugere-se ao menos que verifique a especificação destes exercícios para entender a lógica do cálculo.

Para a média, considerar os 3 meses completos, anteriores a data do sistema (sysdate). Ex.: considerando que a data do sistema seja xx/09/2025, o período para a média deve ser de 01/06/2025 à 31/08/2025.

Funções de apoio que podem ser utilizadas para chegar a este período de 3 meses:
- TRUNC (com o uso do parâmetro 'MONTH')
- ADD_MONTHS

O SELECT desta View não pode fazer a acesso a outras Views.

O trabalho é INDIVIDUAL. Publicar no Feevale+ até a data definida no Ambiente. Usar o padrão NOME_COMPLETO_ALUNO_view.sql ao publicar o arquivo.
