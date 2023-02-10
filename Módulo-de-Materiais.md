## Dados de Entrada  
Para a utilização deste módulo o usuário deverá preencher os seguintes campos:  

$\gamma_s$ =  
$\gamma_c$ =  
$f_{ck}$ =  
$\alpha_e$ =  
$f_{yk}$ =  
$f_{ywk}$ =  

## Propriedades do Concreto
Resistência à compressão de projeto
$$f_{cd} = \frac{f_{ck}}{\gamma_c}$$
Fator de eficiência
$$\alpha_{v2} = 1 - \frac{f_{ck}}{250}$$
Resistência de nós CCC (Apenas para consulta, não é utilizado no programa)
$$f_{cd1} = 0.85 \times \alpha_{v2} \times f_{cd}$$
Resistência de nós CTT ou TTT (Apenas para consulta, não é utilizado no programa)
$$f_{cd2} = 0.60 \times \alpha_{v2} \times f_{cd}$$
Resistência de nós CCT (Apenas para consulta, não é utilizado no programa)
$$f_{cd2} = 0.72 \times \alpha_{v2} \times f_{cd}$$
Resistência à tração média do concreto para $\le$ 50 MPa 
$$f_{ctm} = 0.30 \times f_{ck}^\frac{2}{3}$$
