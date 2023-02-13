## Dados de Entrada  
Para a utilização deste módulo o usuário deverá preencher os seguintes campos:  

$V_{sd}$ = Força cortante de cálculo  
$N_{cp}$ = Força normal de cálculo, valores positivos indicam compressão  
**Modelo de cálculo** = Seletor do módelo de cálculo 1 ou 2 conforme NBR 6118:2014  
$\theta$ = Ângulo de inclinação das bielas, caso o modelo de cálculo adotado seja igual a 1, o valor presente neste campo é desconsiderado e o programa assuma 45°. Para o modelo 2 é possível selecionar valores entre 30° e 45°.  
$\alpha$ = Ângulo de inclinação dos estribos, limitado a valores entre 45°e 90°  
**Considerar Vc?** =  Caso a usuário selecione a opção não, o programa irá desconsiderar o cálculo de Vc  
**Tipo de armadura transversal** = Quando o usuário selecionar a opção de Tipo de elemento como Lajes no módulo de seções, duas opções ficam disponíveis: estribos; conectores. Quando a opção selecionada no módulo de seções for Viga, apenas a opção de estribos ficará disponível.  

## Dispensa da armadura transversal
A dispensa da armadura transversal somente será calculada caso o tipo de elemento escolhido no módulo de Seções seja definido como **Laje**.

Nesta condição o programa calcula a dispensa da seguinte forma:

$$
V_{Rd1} = [\tau_{Rd} \times k \times (1,20+40 \times \rho_1)+0,15 \times \sigma_{cp}]\times b_w \times d
$$

Sendo:  

$$
\tau_{Rd} = 0,25 \times f_{ctd}
$$

$$
k = 1,6-d ,\text{com d expresso em m e não menor que 1}
$$

$$
\rho_1 =\frac{A_{s1}}{b_w \times d} \text{, não maior que |0,02|}
$$

$$
\sigma_{cp} = \frac{N_{cp}}{A_c} \text{, compressão com sinal positivo}
$$

Algumas ressalvas são feitas para esta fórmula, primeiro o valor de $f_{ck}$ é limitado a 60 MPa, pois a partir desta resistência as fissuras deixam de ocorrer na matriz cimentícia e passam a ocorrer nos agregados.

A expressão deve ser utilizada para lajes até 60 cm, pois o fator de escala $k$ deixa de penalizar a resistência. Para estes casos a formulação prevista no Eurocode deve ser empregada.

$$
V_{Rd,c} = [C_{Rd,c} \times k \times (100 \times \rho_1 \times f_{ck})^\frac{1}{3}+k_1 \times \sigma_{cp}]\times b_w \times d
$$

Sendo:  

$$
C_{Rd,c} = \frac{0,18}{\gamma_c}
$$

$$   
k_1=0,15
$$

$$
k = 1-\sqrt{\frac{200}{d}} ,\text{com d expresso em mm e k não superior a 2}
$$

$$
\sigma_{cp} = \frac{N_{cp}}{A_c}\le 0,20 \times f_{cd} \text{, compressão com sinal positivo}
$$ 

Caso o valor de $V_{Rd,c}$ seja inferior a seguinte equação:

$$
(v_{min}+k_1 \times \sigma_{cp}) \times b_w \times d
$$

Adota-se:

$$
V_{Rd,c}=(v_{min}+k_1 \times \sigma_{cp}) \times b_w \times d
$$