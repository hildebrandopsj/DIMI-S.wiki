### Instabilidade lateral de vigas

This sentence uses `$` delimiters to show math inline:  $\frac{L}{b_w} \le 50$

A NBR 6118:2014 adota os seguintes limites como verificação simplificada da instabilidade lateral de vigas de concreto armado: 

$$\frac{L}{b_w} \le 50$$

$$\frac{h}{b_w} \ge 2,50$$

Porém a NBR 9062:2017 apresenta índices diferentes para a verificação, a relação 
$$\frac{h}{b_w} \ge 2.5$$
 não existe, mas encontramos a relação $\frac{L \times h}{b^2} \le 500$  e a relação: 
$\frac{L}{b_w} \le 50$

  

O estudo da estabilidade de vigas em relação à flambagem lateral teve seu início com a formulação teórica proposta por Marshall (1948), nela encontra-se pela primeira vez a relação entre altura e largura das vigas h/b =2,5 para três situações de carga.  

1. Carga concentrada no meio do vão;
2. Carga uniformemente distribuída e;
3. Momentos iguais e opostos nas extremidades de vigas.

Neste documento Marshall (1948) descreve a relação: \\frac{L \\times h}{b^2} que para algumas situações podem ser simplificadas como L/b para certas relações h/b . Vale ressaltar que as normas e códigos de construção à época limitavam a relação h/b \\le 20.

  

Hansen (1959) fez um ensaio de dois pontos com dez vigas com relações h/b = 4,5 e L/b entre 28,8 e 86,4 e concluiu que todas as vigas falharam por flexão simples, mesmo as que possuíam relações 2,7 vezes maior do que as limitações permitidas pelo ACI 318-56, ou seja, valores por volta de L/b = 32. 

  

Em seu documento Hansen (1959) propõe que uma viga retangular, composta de material elástico e homogêneo irá flambar lateralmente para um momento igual a:

  

M\_{cr} = \\frac{\\pi}{L} \\times \\sqrt{E \\times I\_y \\times G \\times K\_t} 

  

A constante torsional de vigas retangulares pode ser admitida, com razoável precisão como:

  

K\_t = \\frac{b^3 \\times h}{3}  

  

No mesmo documento ainda é proposta uma formulação para a flambagem inelástica de vigas de concreto armado.

  

M\_{cr} = \\frac{\\pi}{6 \\times \\sqrt{ 2\\times (1+\\nu)}} \\times \\frac{E\_{cs}}{L} \\times b^3 \\times h \\times \\left(k - 0.35 \\times \\frac{b}{h}\\right) 

  

Considerando \\nu=0,16 a equação se reduz para:

  

M\_{cr} = 0,34 \\times \\frac{E\_{cs}}{L} \\times b^3 \\times h \\times \\left(k - 0.35 \\times \\frac{b}{h}\\right)  

  

Vale ressaltar que está fórmula é para uma viga bi-apoiada com momentos iguais e opostos em suas extremidades.

  

Marshall (1969) retoma o assunto de seu artigo original e compara sua formulação proposta em 1948 com os ensaios realizados por Hansen (1959), Massey (1969), Sant & Bletzacker (1961), neste momento vemos pela primeira vez a proposição  \\frac{L \\times d}{b^2} \\le 500 . Aparentemente a NBR 9062:2017 adotou esta limitação.

  

Kalkan (2014) apresenta uma proposta que leva em consideração a contribuição das armaduras na rigidez torcional e estuda a influência de imperfeições geométricas pré-existentes. Entre suas conclusões ele indica que sua formulação e a formulação proposta por Hansen em 1959 apresentam resultados próximos dos ensaios.

  

Para a verificação da flambagem de vigas de concreto armado, adotaremos a formulação proposta por Hansen, desta forma teremos:

  

M\_{cr} = \\frac{\\pi}{6 \\times \\sqrt{ 2\\times (1+\\nu)}} \\times \\frac{E\_{cs}}{L} \\times b^3 \\times d \\times \\left(\\beta - 0.35 \\times \\frac{b}{d}\\right) 

  

Considerando \\nu=0,20 a equação se reduz para:

  
$$
M\_{cr} = 0,338 \\times \\frac{E\_{cs}}{L} \\times b^3 \\times d \\times \\left(\\beta - 0.35 \\times \\frac{b}{d}\\right)
$$
  

Sendo que $\beta = x/d$ \\ge b/d

Considerando \\beta=0,45 e aplicando um coeficiente de segurança de 1,5 teremos:

  

M\_{cr} = 0,225 \\times \\frac{E\_{cs}}{L} \\times b^3 \\times d \\times \\left(0.45 - 0.35 \\times \\frac{b}{d}\\right)