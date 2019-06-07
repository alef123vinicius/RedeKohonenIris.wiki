# Objetivo 1:
Imprementar a rede Kohonen para este projeto, item 1 sendo especificado da seguinte forma:

* mapa de distribuição. width = 7, height = 5
* épocas = 500
* taxa de erro: 0.001
* taxa de aprendizado: 0.1
* dimensões = 13

A partir destas definições o algoritmo rodou para o dataset vizinhos.txt obtendo o seguinte mapa de distribuição:

* Vermelho: Classe 1
* Verde: Classe 2
* Azul: Classe 3

### 500 iterações 

![](https://github.com/alef123vinicius/RedeKohonenIris/blob/master/mapa.png)

### 5000 iterações

![](https://github.com/alef123vinicius/RedeKohonenIris/blob/master/mapa2.png)

# Objetivo 2: 
Era implementar as duas redes PCAs sendo que cada uma delas seria entrada de uma mlp. Ao final dos resultados pode-se perceber que as duas redes produzem valores de acurácia parecidos para o dataset íris, obtendo uma acurácia acima de 90% para ambos.

## Resultados do teste:

### PCA Adaptativa
esperado: , [0, 0, 1] ,obtido: , [0.07024463, 0.149517882, 0.8493279] ,erro: , 0.04505764 , True
esperado: , [1, 0, 0] ,obtido: , [0.79828749, 0.299934599, 0.4000650] ,erro: , 0.12171510 , True
esperado: , [1, 0, 0] ,obtido: , [0.89999979, 0.193459342, 0.1784954] ,erro: , 0.21205708 , True
esperado: , [0, 0, 1] ,obtido: , [0.00273569, 0.149517882, 0.8493279] ,erro: , 0.04505764 , True
esperado: , [1, 0, 0] ,obtido: , [0.49996978, 0.499998846, 0.5000011] ,erro: , 0.75003020 , False
esperado: , [0, 0, 1] ,obtido: , [0.00244865, 0.149517888, 0.8493279] ,erro: , 0.14505765 , True
esperado: , [0, 0, 1] ,obtido: , [0.01253670, 0.149517882, 0.8493279] ,erro: , 0.04505760 , True
esperado: , [0, 1, 0] ,obtido: , [0.09095246, 0.899654438, 0.0003437] ,erro: , 0.12172388 , True
esperado: , [0, 1, 0] ,obtido: , [0.007306054, 0.99989712, 0.0021023] ,erro: , 0.74751856 , True
esperado: , [0, 0, 1] ,obtido: , [1.000070244, 0.14951788, 0.8493279] ,erro: , 0.04505764 , True
esperado: , [0, 1, 0] ,obtido: , [0.000239148, 0.73431120, 0.2646524] ,erro: , 1.07994904 , True
esperado: , [0, 1, 0] ,obtido: , [0.023622579, 0.89972270, 0.0993494] ,erro: , 0.10947801 , True
esperado: , [1, 0, 0] ,obtido: , [0.749613425, 0.00738142, 0.0177644] ,erro: , 0.02381210 , True
esperado: , [0, 0, 1] ,obtido: , [0.000247209, 0.14951788, 0.8493279] ,erro: , 0.04505765 , True
esperado: , [1, 0, 0] ,obtido: , [0.799998996, 0.09999996, 0.0421265] ,erro: , 0.21020105 , True

### PCA Clássica
esperado: , [1, 0, 0] ,obtido: , [0.871015, 0.161620, 0.000649] ,erro: , 0.0427585505034957 , True
esperado: , [0, 1, 0] ,obtido: , [0.006584, 0.981198, 0.002735] ,erro: , 0.0004043236436290 , True
esperado: , [0, 1, 0] ,obtido: , [0.623475, 0.391994, 0.000821] ,erro: , 0.7583937932008835 , False
esperado: , [0, 0, 1] ,obtido: , [1.000717, 0.042182, 0.991402] ,erro: , 0.0018533109736987 , True
esperado: , [0, 1, 0] ,obtido: , [0.029948, 0.950241, 0.001775] ,erro: , 0.0033759871199555 , True
esperado: , [1, 0, 0] ,obtido: , [0.822213, 0.171544, 0.000930] ,erro: , 0.2306350602324714 , True
esperado: , [0, 1, 0] ,obtido: , [0.290204, 0.936639, 0.000609] ,erro: , 0.2071426956502076 , True
esperado: , [1, 0, 0] ,obtido: , [0.873896, 0.161869, 0.000612] ,erro: , 0.0421041052191463 , True
esperado: , [0, 0, 1] ,obtido: , [2.055512, 0.036803, 0.991054] ,erro: , 0.0014345449845852 , True
esperado: , [1, 0, 0] ,obtido: , [0.889628, 0.135867, 0.000653] ,erro: , 0.0306424016561045 , True
esperado: , [0, 0, 1] ,obtido: , [1.837055, 0.040321, 0.991590] ,erro: , 0.00169651674623317, True
esperado: , [1, 0, 0] ,obtido: , [ 0.95806, 0.027669, 0.001337] ,erro: , 0.03471377035242540 , True
esperado: , [1, 0, 0] ,obtido: , [0.807406, 0.225772, 0.000626] ,erro: , 0.08806601312301247 , True
esperado: , [0, 0, 1] ,obtido: , [1.855389, 0.039572, 0.991423] ,erro: , 0.00163957845917997 , True
esperado: , [0, 1, 0] ,obtido: , [0.004408, 0.990036, 0.002437] ,erro: , 0.00012465598650932 , True

# Conclusão

Apesar das redes obterem resultados semelhantes, a rede adaptativa obteve menos iterações na hora de passar pela mlp no total de 1200, sendo estas a uma velocidade rápida. A rede com a entrada da PCA Clássica levou 4202 iterações para que o threshold atingisse o esperado, porém também teve uma boa velocidade nas iterações.
