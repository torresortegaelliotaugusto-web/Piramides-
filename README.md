# Piramides-
# Pirámide centrada
n = int(input("Estimado usuario, sería usted tan amable de escribir un número por favor: "))

i = 0
while i < n:
    i += 1

    for j in range(n - i):
        print(" ", end="")
    for k in range(2 * i - 1):
        print("*", end="")
    print()
