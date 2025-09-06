cursos = [] 

def registrar_curso_y_nota():
    while True:
        curso = input("Ingrese el curso: ").strip()
        if not curso:
            print("El curso no puede estar vacío.\n")
            continue
        
        try:
            nota = float(input("Ingrese la nota del curso (0 a 100): "))
            if 0 <= nota <= 100:
                cursos.append({"curso": curso, "nota": nota})
                print(f" Curso '{curso}' registrado con nota {nota}.\n")
            else:
                print(" Error: la nota debe estar entre 0 y 100.\n")
        except ValueError:
            print(" Error: debes ingresar un número válido.\n")
        
        opcion = input("¿Registrar otro curso? (S/N): ")
        if opcion.lower() != "s":
            break

def mostrar_todas_las_notas():
    if cursos:
        print("\n Registro de notas por curso:")
        for i, c in enumerate(cursos, start=1):
            print(f"{i}. {c['curso']}: {c['nota']}")
        print()
    else:
        print(" No se han registrado cursos.\n")

def calcular_promedio_general():
    if cursos:
        promedio = sum(c["nota"] for c in cursos) / len(cursos)
        print(f" El promedio general es: {promedio:.2f}\n")
    else:
        print(" No es posible calcular el promedio (no hay cursos registrados).\n")

def buscar_nota_por_curso():
    if not cursos:
        print(" No has registrado cursos.\n")
        return
    curso_buscar = input("Ingrese el curso a buscar: ")
    for c in cursos:  # Búsqueda lineal
        if c["curso"].lower() == curso_buscar.lower():
            print(f" Registro encontrado: {c['curso']}, Nota: {c['nota']}\n")
            return
    print(" Curso no encontrado.\n")

# Menú principal
while True:
    print("======== MENÚ PRINCIPAL ========")
    print("1. Registrar curso nuevo y nota")
    print("2. Mostrar todas las notas")
    print("3. Calcular promedio general")
    print("4. Buscar nota por curso")
    print("5. Salir")
    opcion = input("Elige una opción: ")

    if opcion == "1":
        registrar_curso_y_nota()
    elif opcion == "2":
        mostrar_todas_las_notas()
    elif opcion == "3":
        calcular_promedio_general()
    elif opcion == "4":
        buscar_nota_por_curso()
    elif opcion == "5":
        print(" Saliendo...")
        break
    else:
        print(" Opción no válida.\n")
