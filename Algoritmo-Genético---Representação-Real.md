# Análise da Otimização usando Algoritmo Genético
Um algoritmo genético (AG) é uma técnica de busca utilizada na ciência da computação para achar soluções aproximadas em problemas de otimização e busca, fundamentado principalmente pelo americano John Henry Holland. Algoritmos genéticos são uma classe particular de algoritmos evolutivos que usam técnicas inspiradas pela biologia evolutiva como hereditariedade, mutação, seleção natural e recombinação (ou crossing over).
Na representação real, os genes são representados por números reais, o que torna o algoritmo um pouco mais simples de ser implementado. Para utilizar esta representação, basicamente foram feitas alterações no código para que os genes fossem números reais, e utilizasse a mutação não uniforme.

   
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


