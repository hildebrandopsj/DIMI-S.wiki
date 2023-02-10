Este módulo é independente do restante do programa, desta forma a consideração e uso do resultado da armadura de suspensão deve ser realizada manualmente pelo usuário. 

## Dados de Entrada  
Para a utilização deste módulo, o usuário deverá preencher os seguintes campos:  

$h_1$ = Altura da viga apoiada   
$h_2$ = Altura da viga que serve de apoio   
$F_{sd}$ = Força necessária à ser suspendida   

## Armadura de suspensão
$$
R_{tt} = F_{sd} \times \frac{h_1}{h_2}
$$

Sendo:

- $F_{sd}$ = Reação da viga suportada
- $h_1$ = Altura da viga suportada
- $h_2$ = Altura da viga de suporte

Armadura total de suspensão a ser colocada entre as vigas de suporte e suportada.

Procede-se com a divisão da seguinte forma:

- 70% para a viga de suporte - Distribuída em h2
- 30% para a viga suportada - Distribuída em h1/3 (da face da viga de suporte)

![image](https://user-images.githubusercontent.com/86059123/216206179-dc66a902-8d0c-4c7d-b9d8-cd277d5aad44.png)


O Eurocode EN 1992-1-1 (2004) deixa explicito em seu item 9.2.5 que as armaduras de suspensão devem ser somadas as armaduras existentes. A NBR 6118:2014 no item 18.3.6 é omissa na consideração das armaduras.