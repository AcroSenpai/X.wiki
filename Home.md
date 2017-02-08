En la clase Model hemos creado varias funciones que encapsulan las partes de una conexión PDO.
Para poder utilizarlas debemos ir al modelo y crear una función.
Por ejemplo:

´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´

function get_stories()

{

	$this->query('Select * From stories');

        $this->execute();

	$res=$this->execute();

	if($res)

        {

		$result=$this->resultset();	
						
	}

        else 

        {

                $result=null;

        }

	return $result;

		}

´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´´

En esta función, llamamos a la función query, donde le pasamos la consulta. Luego llamamos a la función execute, que ejecuta la consulta. Después, preguntamos si la ejecución ha fallado y dependiendo de la respuesta, retornamos usando la función resultset, que devuelve los valores de la consulta, o null.

Este es un ejemplo simple de funcionamiento.