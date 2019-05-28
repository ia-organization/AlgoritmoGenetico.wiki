# Análise da Otimização usando Algoritmo Genético
Um algoritmo genético (AG) é uma técnica de busca utilizada na ciência da computação para achar soluções aproximadas em problemas de otimização e busca, fundamentado principalmente pelo americano John Henry Holland. Algoritmos genéticos são uma classe particular de algoritmos evolutivos que usam técnicas inspiradas pela biologia evolutiva como hereditariedade, mutação, seleção natural e recombinação (ou crossing over).
# Explanação
A seguir, uma breve explicação de como funciona o algoritmo.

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

Função de fitness responsável por calcular a fitnesse com base na função objetivo.

    #fitness
    def fitness(self):
        #Decodificação do cromossomo
        #Função objetivo
        x = self.x
        y = x**2 - 3*x + 4
        #fitness score
        self.score = y

Função de crossover de um ponto é a responsável por fazer o crossover dos individuos da população com uma dada probabilidade denominada taxa de crossover 60%.

    #crossover
    def crossover_1ponto(self,other):
        #60% de cross
        ponto = random.randint(1, tam_cromossomo - 1)
        
        def mate(p0,p1):
            #Cria uma copia de p0 
            chromosome = p0.cromossomo[:]
            
            chromosome[:ponto] = p1.cromossomo[:ponto]
            child = p0.__class__(chromosome)
            return child
        return mate(self,other), mate(other,self)

A função mutação inverte os valores dos bits, e é aplicada com taxa de mutação (~1%), em cada um dos bits do cromossomo.
    #mutação
    def mutacao(self,gene):
       	self.cromossomo[gene] = int(not self.cromossomo[gene])

    #Função auxiliar para copiar o individuo
    def copy(self):
        clone = self.__class__(self.cromossomo[:])
        clone.score = self.score
        clone.x = self.x
        return clone