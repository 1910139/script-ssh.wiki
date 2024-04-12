import random
import os
import time

inputuser = None
while inputuser != "y" and inputuser != "n":
    inputuser = input("Quieres ejecutar el script y/n: ")

    if inputuser == y:

        Name = input("Cual es el nombre de usuario")
        IP = input("Cual es la IP a la que quieres ataacar")
        PW = input("Cual es la contraseña")

        print("El script esta en ejecucion que quieres hacer")
        print("1-Cerrar sesion")
        print("2-Cerrar sesion cada X tiempo")
        print("3-Mensaje en pantalla")
        print("4-Crear carpetas")
        print("-Cerrar sesion")

        accion = None
        while accion != "1" and accion != "2" and accion != "3":
            accion = input("Que quieres hacer")
            if accion == "1":
                os.system("ssh {}@{}".format(Name, IP) if os.name == "nt" else print("Usuario o IP"))
                time.sleep(10)
                os.system("{}".format(PW))
                time.sleep(10)


    else:
        break


