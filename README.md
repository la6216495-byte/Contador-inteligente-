# Contador-inteligente-
soma-de-1-ate-n
numero = int(input("Digite um número inteiro: "))

if numero < 1:
    print("O número deve ser maior ou igual a 1.")
else:
    soma = 0
    for i in range(1, numero + 1):
        soma += i

    print("A soma de 1 até", numero, "é:", soma)
