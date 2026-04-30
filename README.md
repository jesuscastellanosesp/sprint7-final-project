		objetivo del proyecto: 
  relacionar 3 dataset de una compañia de telefonia en latinoamerica, para identificar patrones de comportamientoacerca de las edades y el consumo de los usuarios.
	
		Los datasets utilizados: 

  plans.csv → información de los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra)
	
  users.csv → información de los clientes (edad, ciudad, fecha de registro, plan, churn)
	
  usage.csv → detalle del uso real de los servicios (llamadas y mensajes)

		Las etapas del análisis realizadas:

  carga y exploracion de las caracteristicas de los dataset
	
  identificacion de datos problematicos (ausentes, invalidos y sentinels), estandarizacion de fechas
	
  limpieza de datos
	
  union de datasets users y usages
	
  validacion de datos
	
  segmentacion de clientes por edades, planes y consumo

		Cómo ejecutar el notebook:
   clic en "Code" → "Codespaces"
  nuevo Codespace
  Instala Jupyter: pip install jupyter pandas numpy seaborn matplotlib
  Ejecuta: jupyter notebook

		Guía de reproducción:
		
	Ejecutar el codigo en el orden que esta escrito
