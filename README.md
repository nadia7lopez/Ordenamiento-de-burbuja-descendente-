# Ordenamiento-de-burbuja-descendente-
#Ordenamiento de burbuja descendente
def burbuja_descendente(lista):
    
    "Ordena una lista de números de forma descendente usando método burbuja."
    n = len(lista)
    for i in range(n - 1):
        for j in range(n - 1 - i):
    
            if lista[j] < lista[j + 1]:
                lista[j], lista[j + 1] = lista[j + 1], lista[j]
    return lista


if __name__ == "__main__":
    cantidad = int(input("Ingresa la cantidad de elementos: "))
    numeros = []

    for i in range(cantidad):
        num = int(input(f"Ingresa el número {i + 1}: "))
        numeros.append(num)

    lista_ordenada = burbuja_descendente(numeros)
    print("Lista ordenada de forma descendente:", lista_ordenada)
