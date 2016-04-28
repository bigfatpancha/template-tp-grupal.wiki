# Trabajo Práctico Grupal - Entrega 1

## Integrantes

* Samanta Loiza
* Lucía Juliá
* Nahuel Martín Sosa
* María Agustina Markosich
* Pablo Ivancich

## Workflow

* Branch _master_: Branch principal para entregas.

* Branch _develop_: Branch para desarrollo general.

* Branch _game_rules_reader_: Branch destinado para el desarrollo del parseo de Json.

## Planteo del Problema

Se analizó el problema, buscando determinados comportamientos en común a todos los juegos, para poder generar una solución que abarque la ejecución de los mismos. Se llegó a la conclusión de que se puede dividir el problema, en objetos y contenedores, que tienen comportamientos parecidos. 


## Patrones empleados en la Solución

* Factory Method (Para crear la familia de juegos, ya que todos tienen cosas en comun)
* Singleton (La interaccion entre el usuario y el server se maneja por clases de instancia unica)
* Builder (La creacion de un engine se realiza por pasos)
