Lo primero que hacemos es descargar Ollama que se hace con un script oficial, que es:

	curl -fsSL https://ollama.com/install.sh | sh


![[Pasted image 20260109085535.png]]

Ahora comprobamos que este activo una vez lo hayamos instalado:

	systemctl status ollama

![[Pasted image 20260109090633.png]]

Ahora vamos a empzar a usarla, en este caso con el modelo ligero:

	ollama run phi

![[Pasted image 20260109091115.png]]

Ahora vamos a ver los modelos instalados:

	ollama list
	
![[Pasted image 20260109091548.png]]

Ahora vamos a instalar modelos sin necesidad de ejecutarlos

	ollama pull mistral
	ollama pull llama3:8b

![[Pasted image 20260109092439.png]]

Ahora vemos que en local esta levantado:

![[Pasted image 20260109092530.png]]

Ahora vamos a instalar un modelo en Ollama:

	ollama pull codellama

![[Pasted image 20260118174952.png]]

Ahora verificamos con "ollama list" que tengamos los modelos bien instalados:

![[Pasted image 20260118184216.png]]

Ahora vamos a usar uno de ellos. En este caso lo hacemos con:

	 ollama run codellama

Y ahora le pedimos que haga un script bash:

![[Pasted image 20260118184512.png]]

Ahora vemos como puede generar contenido:

![[Pasted image 20260120082813.png]]
Aqui la comprobación haciendo un "cat":

![[Pasted image 20260120082859.png]]

Ahora vamos a hacer un script y le damos permisos:

![[Pasted image 20260120083335.png]]

Ahora vamos a hacer otro más avanzado, lo llamaré ollama-avanzado

![[Pasted image 20260120083720.png]]

Ahora vamos a ver los logins fallidos:

![[Pasted image 20260120083835.png]]

Vemos que si funciona pero nos dice que deberiamos de poner.