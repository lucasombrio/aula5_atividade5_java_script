# O que é JavaScript;
Java Script é uma linguagem de programação que é utilizada para colocar funções na pagina de HTML 
# para que JavaScript serve em páginas web;
Tornar as páginas web mais dinamicas e com mais interação
# como JavaScript se relaciona com HTML e CSS;
O java script ele pode ser utilizado para manipular o html e o css como os botões e outras funcionalidades do html.
# onde JavaScript pode ser usado no HTML;
Ele pode ser usado em atributos de eventos, tags, e interações com o usuário
# diferença entre script dentro do HTML e script em arquivo separado;
O java script em um arquivo separado serve para organizar melhor o código e não poluir tanto deixando assim mais fácil de coompreender o código caso alguem mais queira mexer
# como declarar variáveis;
Há tres tipos para declarar um váriavel, let, var e const para declarar a variavel é necessário especificar o tipo de variavel e dar um nome a ela ex: "var idade = 18". as variavéis devem ser chamadas do mesmo jeito que foram declaradas e não podem mudar nem mesmo uma letra ou seja "idade" e "Idade" são duas variaveis diferentes
# diferença entre var, let e const;
A variáveis delcaradas como var podem ser atualizadas e declaradas novamente dentro do codigo novamente. A let pode atualizada também porem apenas dentro de um bloco e não podem ser declaradas novamente. As const são variaveis constantes e não pode ser atualizadas e devem ser declaradas apenas uma vez,
# o que é escopo de variável;
Um escopo de variável é onde determina onde a variável pode ser chamada dentro do codigo, e há tres tipos de escopos, global, local e bloco.
# diferença entre == e ===;
'==' significa uma comparação relaxada, o que por exemplo, se formos comparar 7 (número) e 7 (letra) será dado como igual (true), pois relevará o fato de ser atributos diferentes.
'===' esse significa comparação estrita, o que se por algum motivo for se comparar 3 (letra) e 3 (número) será dado como false, não ira ser relevado o fato de ser atributos diferentes.

# diferença entre != e !==;
'!=' significa desigualdade, compara se o um valor é diferente do outro. ' 5 != "5" ' resulta em false, pois converterá o string de 5 para número e verá que são iguais.
'!==' também significa desigualdade, porém estrita, compara se o valor e o tipo de 'a' é difenrte do valor e tipo de 'b' -> 'a !==b'.

# como declarar funções;
Para declarar alguma função é necessário "chama-lá" e mostrar que é uma função. Exemplo: function saudacao() { console.log('olá, seja bem-vindo!') }
Agora, sempre que você quiser ver essa mensagem, deve chamar a função.

# como fazer operações aritméticas e lógicas básicas;
Para fazer operações aritméticas, basta usar os operadores:
(+) - Adição - Soma valores.
(-) - Subtração - Subtrai o número da direita pra esquerda (20 - 0).
(*) - Multiplicação - Multiplica os números.
(/) - Divisão - Dividade o número da esquerda pelo número da direira (10 / 5).
(%) - Restante - Retorna o resto da divisão em número inteiros.

# como usar estruturas condicionais;
Para usar estruturas condicionais, declara-se if...else ou seja 'se'...'senão'.
if(condição){
    executará caso seja verdadeira
} else{
    senão, executará isso
}

Caso queira adicionar mais de uma condição, usa-se 'else if' em seguida do 'if' e no fim apenas o 'else'.
Nas condições é utilizado aoperadores de comparação.

# como usar estruturas de repetição;
De modo geral, existem duas, o for e o while
for: É repetido até que a condição especificada seja falsa.

while: Uma declaração while executa suas instruções, desde que uma condição especificada seja avaliada como verdadeira.

do...while: Se a condição seja verdadeira, então o laço será executado novamente. Ao final de cada execução, a condicao é verificada. Quando a condição contida no while for falsa a execução do laço é terminada e o controle é passado para a instrução seguinte a do...while.

# como JavaScript pode interagir com elementos da página
Para interagir com elemntos da página, ele precisa ser chamado no código javascript através de variáveis que "chamam" o elemento.
.getElementById() - Puxa os elementos de acordo com  a id
.getElementByClass() - Puxa os elementos de acordo com  a classe
.querySelector() - Retorna o primeiro elemento dentro do documento
