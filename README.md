# ==========================================
#  Titulo: import nostalgia: ¿Falta mucho para llegar a casa? 
#  Integrantes: Ronald Medina y Christian Mendoza
# ==========================================

# Descripcion del funcionamiento del programa: 
Es un proyecto desarrollado en python que permite comparar distancia entre dos lugares significativas para el usuario. El programa buscara las coordenadas usando los datos geograficos reales desde una API para despues hacer los calculos necesarios. El usuario podra elegir si lo quiere en kilometros o millas, y por el momento el usuario podra ver la diferencia horaria y escoger destinos multiples. 

# Ejemplo de salida:
- Mensaje de bienvenida.
- Desarrollo
- Menu de opciones
1. El usuario quiere calcular la distancia y tiempo entre dos ciudades.
					========== RESUMEN DEL VIAJE ==========
			Origen:   Magna, Estados Unidos (40.7091, -112.1016)
			Destino:  Guadalajara, México (20.6774, -103.3475)

			Distancia en línea recta: 2,376.33 km  (1,476.58 millas)

			Tiempo estimado en avión (950 km/h):  2 h 30 min
			Tiempo estimado en auto  (100 km/h):   23 h 46 min

			*** La distancia es una aproximación en línea recta. ***
			=======================================

2. El usuario quiere calcular diferencia horaria entre dos ciudades.
		Hora local en Magna:  22:58 (America/Denver)
		Hora local en Guadalajara: 23:58 (America/Mexico_City)
		Diferencia horaria: Guadalajara está 1 hora por delante de Magna.

3. El usuario quiere calcular múltiples destinos desde un origen.
		=== DESTINOS DESDE MAGNA (MÁS CERCANO A MÁS LEJANO) ===
		1. Guadalajara, México -> 2376.33 km | Avión: 2 h 30 min | Auto: 23 h 46 min
		2. Barquisimeto, Venezuela -> 5397.35 km | Avión: 5 h 41 min | Auto: 53 h 58 min

4. El usuario quiere cambiar la unidad preferida (actual/default: km)
5. El usuario desea salir del programa.

# Como instalar y ejecutar:
- Clonar el repositorio en VSC:https://github.com/Ronald55663/Proyecto_final.git
o en la terminal con: git clone [https://github.com/Ronald55663/Proyecto_final.git](https://github.com/Ronald55663/Proyecto_final.git)
- Instalar las dependencias necesarias desde la terminal: py -m pip install -r requirements.txt
- Correr el programa “main.py” o desde la terminal usando: py main.py

# Funcionamiento de la API:
- El proyecto utiliza Open-Meteo Geocoding API para buscar informacion geografica de las ciudades ingresadas por el usuario

La API permite obtener:
- Latitud.
- Longitud.
- Zona horaria (cuando aplica para el cálculo de hora local)

# Creacion de funciones: 
El programa esta dicidido en modulos para mantenerlo ordenado y que sea mas facil de entender, las consultas a la API, la clase Ciudad, funciones auxiliares para
hacer los calculos necesarios asi como darles formato visual y el flujo principal del menu.

# Extensiones
Agregamos dos funciones al programa: Diferencia horaria y Destinos multiples por que su grado de dificultad no era tan alto y
lo quisimos hacer simple pero que funcionara correcto y lo entendieramos por completo.

1. Diferencia horaria:
	- Compara la hora actual entre ciudades usando la zona horaria con el modulo zoneinfo.
	- Se puede utilizar desde el menu principal, escogiendo la opcion indicada.
	- Ejemplo de salida: 
	Hora local en Guadalajara : 20:00 (America/Mexico)
	Hora local en Barquisimeto : 22:00 (America/Venezuela) 
	Diferencia horaria: Barquisimeto está 2 hora por delante de Guadalajara.

2. Destinos multiples:
	- Permite ingresar varios destinos desde una misma ciudad de origen.
	- Se puede utilizar desde el menu principal, escogiendo la opcion indicada.
	- Ejemplo de salida:
	***Destinos desde (Ciudad origen) del mas cercano al mas lejano:
		- Guadalajara = 500 km. Viaje en avion: 3 h 0 m y viaje en carro 24 h 0 m
		- 0Barquisimeto = 1000 km. Viaje en avion: 6 h 0 m y viaje en carro 48 h 0 m


# Limitaciones conocidas
- Requiere conexión a internet para consultar la API de Open-Meteo.
- Si se ingresa el nombre de una ciudad ambiguo o mal escrito, la búsqueda puede requerir especificar país o región.
- Los tiempos de viaje son estimaciones teóricas basadas en velocidades promedio y distancia en línea recta / fórmula de distancia geográfica, no rutas reales de carretera o vuelos comerciales.
