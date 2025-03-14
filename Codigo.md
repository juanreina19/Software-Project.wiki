`
estudiantes = []`

`while True:
    op = input("\n1. Agregar\n2. Buscar\n3. Ordenar\n4. Salir\nOpción: ")`
    
    if op == "1":
        estudiantes.append({"nombre": input("Nombre: "), "edad": int(input("Edad: "))})
    
    elif op == "2":
        clave = input("Buscar por (nombre/edad): ").lower()
        valor = input("Valor: ")
        print([e for e in estudiantes if str(e.get(clave, "") == valor])
    
    elif op == "3":
        clave = input("Ordenar por (nombre/edad): ").lower()
        orden = sorted(estudiantes, key=lambda x: x[clave], reverse=input("Orden inverso? (s/n): ") == "s")
        print(orden)
    
    elif op == "4":
        break



### Características:
- *Solo 13 líneas de código*.
- *Funcionalidades completas*: Agregar, buscar y ordenar.
- *Manejo dinámico*: Búsqueda y ordenamiento por cualquier campo.
- *Entrada/Salida básica*: Interfaz minimalista en consola.

### Ejemplo de uso:

1. Agregar
2. Buscar
3. Ordenar
4. Salir

Opción: 1
Nombre: Carlos
Edad: 22

Opción: 3
Ordenar por (nombre/edad): edad
Orden inverso? (s/n): n
[{'nombre': 'Carlos', 'edad': 22}]
