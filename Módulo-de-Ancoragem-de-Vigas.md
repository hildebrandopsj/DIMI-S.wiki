## Armaduras Positivas
Para o caso de armaduras positivas definiremos as seguintes variáveis:  


$T_H =$ Comprimento horizontal do gancho dentro do pilar;  
$T_V =$ Comprimento vertical do gancho dentro do pilar;  
$b_p =$ Largura do apoio;  
$b_e =$ Largura efetiva disponível para ancoragem, definida por:  
$b_e = b_p-c-\phi_{t}$

As dimensões da ancoragem para os casos em que $b_e > l_{b,nec}$ resultará em:

$$
T_H = l_{b,nec}
$$
$$
T_V = 0
$$

Para os casos em que $(l_{b,nec} - 10 \phi ) \le b_e < l_{b,nec}$ as dimensões da ancoragem serão:

$$
T_H = b_e
$$
$$
T_V = 13\times \phi_l
$$

Para os casos em que $r+5,5\phi \le b_e < (l_{b,nec} - 10 \phi )$ as dimensões da ancoragem serão:

$$
T_H = b_e
$$
$$
T_V = 13\times \phi_l
$$

⚠️ Adicionalmente serão incluidos grampos para complementar a deficiência da ancoragem.

Para os casos em que $b_e < r+5,5\phi_l$ as dimensões da ancoragem serão:

$$
T_H = b_e
$$
$$
T_V = 13\times \phi_l
$$

⚠️ Porém a ancoragem será realizada exclusivamente por meio de grampos, considerando:

$$
A_{sg} = A_{s,nec}
$$

## Armaduras Negativas
Para o caso de armaduras negativas as seguintes verificações são realizadas:

As dimensões da ancoragem para os casos em que $b_e \ge l_b$ resultará em:

$$
T_H = l_b
$$
$$
T_V = 0
$$

Caso $b_e < l_b$ as dimensões das ancoragens resultarão em:

$$
T_H = b_e
$$
$$
T_V = l_b -b_e
$$