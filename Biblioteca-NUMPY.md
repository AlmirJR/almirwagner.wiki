Numpy é uma biblioteca matemática de código aberto para Python, com suporte a matrizes e vetores grandes, além de um grande número de funções matemáticas. O site oficial é http://numpy.scipy.org/ . É importante lembrar que Python possui uma biblioteca matemática padrão, chamada Math. Essa biblioteca precisa ser instalada antes de ser usada, não vem por padrão. <br>
<br>
>>> import numpy<br>
>>> a = numpy.random.randn(25) #Cria um array com 25 valores aleatórios<br>
>>> len(a) #Informa o tamanho do array<br>
25<br>
>>> a #Mostra os valores do array<br>
array([-0.97662319, -0.91427827, -0.17596519, -1.07721448, -0.64067605,<br>
       -1.21453417, -0.508037  ,  1.0928856 , -0.4206412 , -0.40750775,<br>
       -0.83259417,  0.41311712, -0.03811292, -0.41181049,  0.45493473,<br>
        0.5168261 ,  0.38207838,  1.27969391, -0.91343678, -0.89708382,<br>
       -0.94028084,  0.33992957, -1.73894293,  0.5228072 ,  0.57514934])<br>
<br>
>>> a[0:10] #Mostra os valores do array, de 0 até 10<br>
array([-0.97662319, -0.91427827, -0.17596519, -1.07721448, -0.64067605,<br>
       -1.21453417, -0.508037  ,  1.0928856 , -0.4206412 , -0.40750775])<br>
>>> a[0:4]*2 #Multiplicação dos valores 0 até 4 por 2<br>
array([-1.95324639, -1.82855654, -0.35193039, -2.15442897])<br>
>>><br>