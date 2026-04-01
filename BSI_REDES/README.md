# BSI e REDES

### Inscritos das turmas de BSI e REDES

Vocês terão que resolver sete problemas de Lógica de Programação.

> Os problemas de Lógica de Programação poderão ser resolvidos utilizando linguagem de programação JavaScript ou Python, conforme a preferência de cada inscrito.

Vocês deverão criar um repositório para os problemas de Lógica de Programação, onde deverão criar um arquivo para cada problema, nomeando-os como `problema1.py` ou `problema1.js`, `problema2.py` ou `problema2.js`, etc.

Ao final do teste, o envio será da seguinte forma:
- Enviar e-mail para o endereço **`fabricadesoftware.araquari@ifc.edu.br`**, com o assunto "Teste Seletivo Fábrica de Software - BSI e REDES". No corpo do e-mail você deverá incluir:
    - Seu nome completo
    - O link do repositório de Lógica de Programação


## Os problemas de Lógica de Programação são:

1. **Validador de E-mail Simples**: Validador de E-mail Simples: Crie uma função que receba uma string e verifique se ela representa um e-mail válido. O e-mail deve conter exatamente um @, pelo menos um caractere antes do @, e pelo menos um . após o @ com caracteres válidos entre eles.

2. **Classficação de Número**: Peça para o usuário inserir um número inteiro e classifique-o como:
- Positivo par
- Positivo ímpar
- Negativo par
- Negativo ímpar
- Zero

3. **Validação de Acesso**: Crie um programa que receba a idade de um usuário e determine se ele tem acesso permitido, restrito ou negado a um conteúdo específico. A classificação deve ser feita da seguinte forma:
- Acesso permitido: idade entre 18 (inclusive) e 60 (inclusive)
- Acesso restrito: Idade entre 15 e 17 anos
- Acesso negado: idade menor que 15 ou maior que 60 anos

4. **Sistema de desconto progressivo**: Crie um programa que calcule o preço final da compra de um cliente, aplicando descontos progressivos conforme a quantidade:
- até R$ 100,00: sem desconto
- até R$ 300,00: 10% de desconto
- até R$ 500,00: 15% de desconto
- acima de R$ 500,00: 20% de desconto
Calcule e apresente o valor final a ser pago pelo cliente, de acordo com a tabela de descontos apresentada neste problema.

5. **Verificação de Triângulo**: Crie um programa que receba as medidas dos três lados de um triângulo e determine se eles formam um triângulo válido. Se não formar um triângulo, informe o motivo (por exemplo, "A soma de dois lados deve ser maior que o terceiro lado"). Se formar um triângulo, classifique-o como:
- Equilátero: todos os lados iguais
- Isósceles: dois lados iguais
- Escaleno: todos os lados diferentes

6. **Sistema de notas com recuperação**: Crie um programa que receba as notas de um aluno em três avaliações e calcule a média. Se a média for menor que 5, o aluno estará reprovado. Se a média for entre 5 e 6, o aluno estará em recuperação. Se a média for maior ou igual a 6, o aluno estará aprovado. Apresente a média calculada e a situação do aluno (aprovado, recuperação ou reprovado).

7. **Sistema de classificação de crédito (múltiplas condições + prioridade)**: Crie um programa que classifique o crédito de um cliente com base em múltiplas condições. As condições a serem analisadas envolvem o salário, tempo de trabalho (em anos) e se possui nome limpo (1-sim ou 0-não). A classificação deve seguir as seguintes regras:
- Se não tiver nome limpo, o crédito é negado.
- Se tiver nome limpo:
  - Salário menor que R$ 2000,00 e tempo de trabalho menor que 1 ano: crédito sob análise.
  - Salário entre R$ 2000,00 e R$ 5000,00 e tempo de trabalho entre 1 e 3 anos: crédito aprovado com restrições.
  - Salário acima de R$ 5000,00 e tempo de trabalho acima de 3 anos: crédito aprovado sem restrições.
  - Para qualquer outra combinação de salário e tempo de trabalho, o crédito é aprovado com restrições.
Apresente a classificação do crédito do cliente com base nas condições fornecidas, seguindo as regras de prioridade estabelecidas.