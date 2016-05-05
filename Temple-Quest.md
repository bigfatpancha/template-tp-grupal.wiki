Para este nuevo game pudimos notar que tenemos cierto comportamiento en común con lo previamente desarrollado. Para implementarlo deberiamos:
1) Implementar una clase Temple Quest que extienda la clase Game, que se encargue de recibir los mensajes que manda el cliente y hacerlos interactuar con ellos.
2) Configurar el json con el estado inicial del juego: temple_quest.json
3) Faltaria implementar una lógica de morir o ganar (hasta ahora hay solo un game over que es cuando ganas). Esto podría hacerse implementando una clase Game Over que se de cuenta si ganaste o perdiste.
4) Las Actions pueden llegar a tener una consecuencia que puede ser envenenar, eso también habría que sumarlo al inventario del usuario.
5) Una clase CharacterMono, que extienda a Character y que tenga esa funcionalidad de copiar todo lo que hace el jugador.