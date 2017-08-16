Welcome to the Tarea_1 wiki!
from perceptron import Perceptron


status = 1
while(status !=0):
## Datos sensor izquierdo, derecho ,camara y salida esperada
    input_data = [[40,60,60,0],
              [0,0,0,0],
              [55,70,128,1],
              [38,15,44,1], 
              [62,25,95,1], 
              [15,50,36,1],
              [27,43,121,1],
              [18,23,48,1],
              [25,10,100,1]]


## Creamos el perceptron
    pr = Perceptron(4) # Perceptron con 4 entradas

    weights = [] # Lista con los pesos
    errors = []  # Lista con los errores

## Fase de entrenamiento
    for _ in range(10000):
    # Vamos a entrenarlo varias veces sobre los mismos datos
    # para que los 'pesos' converjan
        for person in input_data:
            output = person[-1]
            inp = [1] + person[0:-1] # Agregamos un uno por default
            weights.append(pr._w)
            err = pr.train(inp,output)
            errors.append(err)

    h = float(input("Introduce valor Sensor izquierdo: "))

    w = float(input("Introduce valor Sensor derecho: "))
    
    d = float(input("Introduce valor de Camara: "))
    
    if pr.predict([1,h,w,d]) == 1:
        #print(pr.predict([1,h,w,d]))
        print ("NAO esquiva obstaculo")
    else:
        print ("NAO camina")
    status = int(input("Desea continuar? "))

    import imp

    can_plot = True
    try:
        imp.find_module('matplotlib')
    except:
        can_plot = False
    
    if not can_plot:
        print ("No es posible graficar los resultados porque no tienes matplotlib")
        sys.exit(0)
        pass

    import matplotlib.pyplot as plt

    plt.plot(errors)
    plt.show()

########################################################

import random

class Perceptron:
    def __init__(self,input_number,step_size=0.1):
        self._ins = input_number # Número de parámetros de entrada
        print(input_number)

    # Seleccionamos pesos aleatorios
        self._w = [random.random() for _ in range(input_number)]
        self._eta = step_size # La tasa de convergencia

    def predict(self,inputs):
        # Producto punto de entrada y pesos
        weighted_average = sum(w*elm for w,elm in zip(self._w,inputs))
        #print(weighted_average)
        if weighted_average > 0:
            return 1
        return 0

    def train(self,inputs,ex_output):
        output = self.predict(inputs)
        error = ex_output - output
        # El error es la diferencia entre la salida correcta y la esperada
        if error != 0:
            self._w = [w+self._eta*error*x for w,x in
            zip(self._w,inputs)]
        return error