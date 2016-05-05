## Sugerencia
* 3 .jar (srv, cli, engine)
* agregar otro .jar para cada juego

## Enunciado TP2

(https://github.com/7510-tecnicas-de-disenio/template-tp-grupal/tree/entrega2)
Se agrego codigo: 
*	interface GameBuilder {
		Game gameBuild();
	}
	GameBuilder esta en el engine
	

*	class GameLoader{
		GameBuilder loadGame(String path);
	}
	GameLoader esta en el srv
	el path es el path al .jar del juego

	
*	interface GameDriver {
		initGame(String path);
		String sendComand(String cmd);
	}
	initGame levanta el .jar y crea un juego
	sendCommand le manda el comando al juego y devuelve la respuesta
	