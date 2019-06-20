# AG - Representação números Reais
Na representação real, os genes são representados por números reais, o que torna o algoritmo um pouco mais simples de ser implementado. Para utilizar esta representação, basicamente foram feitas alterações no código para que os genes fossem números reais, e utilizasse a mutação não uniforme.

## Mutação não uniforme 
Substitui um gene por um número extraído de uma distribuição não-uniforme.


   
    #Executa a mutação na população
    def _mutate(self,individual):
        if random.random() < self.tx_mutacao:
            #individual.mutacao(gene)
            self.mutacao_nao_uniforme(individual)

    #Mutacao não uniforme
    def mutacao_nao_uniforme(self,individual):
        r1 = random.uniform(0,1)
        r2 = random.uniform(0,1)
        fG = (r2*(1-(self.geracao/self.max_geracoes)))**limites[1]
        c = 0.0
        if(r1<0.5):
            individual.cromossomo = individual.cromossomo + (limites[1] - individual.cromossomo)*fG
        elif(r1>=0.5):
            individual.cromossomo = individual.cromossomo - (individual.cromossomo - limites[0])*fG


# Execução
Para executar é necessário dar o comando
python AG_Real.py NUM_INDIVIDUOS QTD_GERACOES

# Resultados
Estes resultados foram obtidos após a execução do algoritmo seguindo o que foi pedido no trabalho. Tamanho da população 4 e variar na quantidade de gerações, 5 , 10 e 100.

Pode ser visto que utilizando a representação real os resultados convergem e se estabilizam muito mais rápido e com poucas gerações.

## 5 Gerações
![5 gerações](https://raw.githubusercontent.com/ia-organization/AlgoritmoGenetico/master/AG_Real_5Geracoes.JPG)

## 10 Gerações
![10 gerações](https://raw.githubusercontent.com/ia-organization/AlgoritmoGenetico/master/AG_Real_10Geracoes.JPG)

## 100 Gerações
![100 gerações](https://raw.githubusercontent.com/ia-organization/AlgoritmoGenetico/master/AG_Real_100Geracoes.JPG)
