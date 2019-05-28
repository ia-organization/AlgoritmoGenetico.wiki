# Análise da Otimização usando Algoritmo Genético
Um algoritmo genético (AG) é uma técnica de busca utilizada na ciência da computação para achar soluções aproximadas em problemas de otimização e busca, fundamentado principalmente pelo americano John Henry Holland. Algoritmos genéticos são uma classe particular de algoritmos evolutivos que usam técnicas inspiradas pela biologia evolutiva como hereditariedade, mutação, seleção natural e recombinação (ou crossing over).
# Explanação
A seguir, uma breve explicação de como funciona o algoritmo.

Primeiramente é inicializada as variáveis.
    
    TAM_POPULACAO = int(sys.argv[1])
    NR_GERACOES = int(sys.argv[2])
    TX_CROSSOVER = 0.6
    PROB_MUTACAO = 0.01
    bin_values = (0,1)
    limites = (-10.0,10.0)

Aqui é criada a Classe Individual que representa o indivíduo da população. Que possue as variaveis score, que representa a fitnesse, o x que é a posição e o cromossomo.

    class Individual(object):

        def __init__(self, cromossomo = None, x= None):
            self.score = None
            self.x = x or self._criaNumAleatorio()
            self.cromossomo = cromossomo or self._criaCromossomo()

Cria número é uma função que gera um X aleatório entre os limites estabelecidos.

    def _criaNumAleatorio(self):
        numero = random.uniform(limites[0],limites[1])
        return numero

Cromossomo é a função responsável por criar o cromossomo do indivíduo.

    #Cria um novo cromossomo do tamanho máximo definido anteriormente.
    def _criaCromossomo(self):

        parteInteira = int(self.x)
        strParteDecimal = str(self.x-parteInteira)
        strParteDecimal = strParteDecimal.replace("0.", "")
        parteDecimal = int(strParteDecimal)

        #tratativa para números negativos
        strbinParteInteira = bin(parteInteira if parteInteira>0 else parteInteira+(1<32))[2:]
        strbinParteDecimal = bin(parteDecimal if parteDecimal>0 else parteDecimal+(1<32))[2:]
        strbinParteInteira = strbinParteInteira.zfill(5)
        strbinParteDecimal = strbinParteDecimal.zfill(5)
        strbin = strbinParteInteira+strbinParteDecimal
        listabin = []

        for numero in strbin:
            listabin.append(numero)
        return listabin

Função de fitness responsável por calcular a fitness com base na função objetivo definida no trabalho.

    #fitness
    def fitness(self):
        #Decodificação do cromossomo
        #Função objetivo
        x = self.x
        y = x**2 - 3*x + 4
        #fitness score
        self.score = y

Função de crossover de um ponto é a responsável por fazer o crossover dos individuos da população com uma dada probabilidade denominada taxa de crossover 60%.

    def crossover_1ponto(self,other):
        ponto = random.randint(1, tam_cromossomo - 1)
        
        def mate(p0,p1):
            #Cria uma copia de p0 
            chromosome = p0.cromossomo[:]
            
            chromosome[:ponto] = p1.cromossomo[:ponto]
            child = p0.__class__(chromosome)
            return child
        return mate(self,other), mate(other,self)

A função mutação inverte os valores dos bits, e é aplicada com taxa de mutação (~1%), em cada um dos bits do cromossomo.

    def mutacao(self,gene):
       	self.cromossomo[gene] = int(not self.cromossomo[gene])

Aqui é criada a classe responsável por representar a lógica do algoritmo. Inicialmente para cria-la é necessário passar p tamanho da população, a quantidade de gerações, a taxa de crossover e a taxa de mutação.

    class AlgoritmoGenetico(object):

        result = {}

        def __init__(self, tam_populacao, max_geracoes, tx_crossover, tx_mutacao):
            self.tam_populacao = tam_populacao
            self.max_geracoes = max_geracoes
            self.tx_crossover = tx_crossover
            self.tx_mutacao = tx_mutacao
            self.populacao = self._criaPopulacao()

            #inicia o cálculo de fitness 
            for individual in self.populacao:
                individual.fitness()

            #Inicialização da geração
            self.geracao = 0

Aqui é criada a função step que executa o passo a passo do algoritmo.

    def step(self):
        #Ordenação dos individuos segundo o score
        self.auxSort()
        self._crossover()
        self.geracao += 1
        #self.report()
        self.report2()

Aqui é criada a função que faz o crossover na população toda.

    def _crossover(self):
        #Elistismo
        next_population = [self.best.copy()]
        while len(next_population) < self.tam_populacao:
            mate1 = self._select()
            if random.random() < self.tx_crossover:
                mate2 = self._select()
                offspring = mate1.crossover_1ponto(mate2)
            else:
                #copia o individuo
                offspring = [mate1.copy()]
            for individual in offspring:
                self._mutate(individual)
                individual.fitness()
                next_population.append(individual)
        self.populacao = next_population[:self.tam_populacao]

Aqui é definida a função seleção por Torneio, onde um número n de indivíduos da população é escolhido aleatoriamente para formar uma sub-população temporária. Deste grupo, o indivíduo selecionado dependerá de uma probabilidade k definida previamente. 

    def torneio(self):
        k=0.75
        for index in range(self.tam_populacao):
            individuo1 = self.populacao[random.randint(0,self.tam_populacao-1)]
            individuo2 = self.populacao[random.randint(0,self.tam_populacao-1)]
            
            if individuo1.score < individuo2.score:
                melhor = individuo1
                pior = individuo2
            else:
                pior = individuo1
                melhor = individuo2

            r = random.choice(bin_values)    
            if r < k :
                return melhor
            else:
                return pior

Função responsável por aplicar a mutação na população.

    def _mutate(self,individual):
        for gene in range(tam_cromossomo):
            if random.random() < self.tx_mutacao:
                individual.mutacao(gene)

Função responsável por capturar a melhor fitness da população.

    def best():
        def fget(self):
            return self.populacao[0]
        return locals()
    best = property(**best())

# Resultados

Estes resultados foram obtidos após a execução do algoritmo seguindo o que foi pedido no trabalho. Tamanho da população 4 e variar na quantidade de gerações, 5 e 10.

## 5 gerações

![5 gerações](https://github.com/ia-organization/AlgoritmoGenetico/blob/master/5Geracoes.JPG)

MELHOR X = 0,009038

MELHOR FITNESS = 3,972969


## 10 gerações

![10 gerações](https://github.com/ia-organization/AlgoritmoGenetico/blob/master/10Geracoes.JPG)

MELHOR X = 2,741632

MELHOR FITNESS = 3,291651

## 100 gerações

![100 gerações](https://github.com/ia-organization/AlgoritmoGenetico/blob/master/100Geracoes.JPG)

MELHOR X = 1,433113

MELHOR FITNESS = 1,754474
