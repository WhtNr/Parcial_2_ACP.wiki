# Integrantes
- David Galeano Mendez - 0000243193
- Nicolás David Rincón Cañón - 0000167377
- Jose Luis Tovar Mosquera - 0000234059

## Aportes

David Galeano Méndez
Circuito físico / Desarrollo de maqueta / Video demostrativo

Nicolás David Rincón Cañón
Desarrollo de simulación física y maqueta / Elaboración de wiki 

José Luis Tovar Mosquera
CODESYS y PLC / Desarrollo de maqueta / Video demostrativo

# Índice

1. Introducción
2. Procedimiento
3. Análisis
4. Conclusiones 

# Introducción
## Resumen

El proyecto tiene como objetivo la automatización del proceso de preparación de café en la empresa "Café & Máquinas S.A.", especializada en la fabricación y comercialización de máquinas industriales de café. Actualmente, la preparación de café en estas máquinas es un proceso manual que requiere la intervención de un operario para dosificar el café molido y el agua caliente, accionar el agitador y dispensar la bebida en un vaso. Con el fin de optimizar la producción y mejorar la eficiencia operativa, se propone un sistema automatizado que incorpore un dispensador automático de vasos y un mecanismo de registro para contabilizar la cantidad de vasos servidos diariamente.

El plan de automatización contempla el diseño e implementación de un sistema basado en un PLC (Controlador Lógico Programable) que gestione de manera eficiente el flujo de café y agua, la activación del agitador y el dispensado automático de vasos. Para la supervisión y control del proceso, se desarrollará una interfaz Hombre-Máquina (HMI) en CODESYS, que permitirá al operador monitorear en tiempo real el estado de los sensores y actuadores, así como intervenir en caso de emergencia. Además, se diseñará un prototipo funcional que utilizará OpenPLC para validar la lógica de control en un entorno físico real.

El informe final documentará detalladamente el diseño del sistema, incluyendo diagramas eléctricos, diagramas Ladder, definición de variables y pruebas realizadas. Asimismo, se presentará un video demostrativo que evidencie el funcionamiento del sistema automatizado tanto en simulación como en su implementación física.

## Objetivos

Desarrollar una interfaz Hombre-Máquina (HMI) en CODESYS que simule y supervise en tiempo real el proceso automatizado de preparación de café, indicando los estados de sensores y actuadores mediante animaciones e indicadores luminosos.

Implementar un sistema de automatización basado en PLC para gestionar el proceso de dosificación de café y agua, activación del agitador y dispensado automático de vasos.

Conectar la simulación en CODESYS con un entorno físico real mediante OpenPLC, asegurando la correcta ejecución de la lógica de control en un sistema con sensores y actuadores reales.

Construir un prototipo funcional que valide la solución automatizada mediante hardware real, demostrando su correcto desempeño ante el gerente de la empresa.

Elaborar una documentación en formato Wiki que describa las etapas de diseño, desarrollo, implementación y validación del proceso automatizado, incluyendo diagramas eléctricos, programación Ladder y esquemas de hardware.

Grabar un video demostrativo de aproximadamente 10 minutos en el que se muestre el funcionamiento del sistema en simulación y en su implementación física, explicando las soluciones adoptadas.

## Requisitos

Implementación de una interfaz Hombre-Máquina (HMI) en CODESYS.

Automatización del proceso mediante PLC, sensores y actuadores.

Validación del sistema utilizando OpenPLC.

Creación de un prototipo funcional para demostrar la automatización.

Generación de documentación detallada en formato Wiki.

Producción de un video explicativo del sistema automatizado.

# Procedimiento

## Diagrama Ladder
![image](https://github.com/user-attachments/assets/a6174cfb-bd03-4dbd-a4e7-dadc86168aa7)


## Variables
![image](https://github.com/user-attachments/assets/cb5d900c-2f1a-436f-ae7a-611743ddf01a)

## HMI
![image](https://github.com/user-attachments/assets/a03f0777-6ba9-4d39-821e-8c55e918ad56)

## Explicación
Este sistema controla el nivel de café y agua en la máquina en función de la demanda y disponibilidad utilizando sensores de nivel y caudal.

## Componentes

- Sensores de nivel y caudal: Se utilizan para medir la cantidad de café molido disponible, el volumen de agua caliente en el depósito y la cantidad de café dispensado.

- Actuadores: Incluyen válvulas solenoides para el control del flujo de agua y café, motores para el agitador y un sistema de dispensado de vasos.

- PLC: Controla el proceso basado en la información recibida de los sensores, ejecutando la lógica de control definida en Ladder para garantizar una operación eficiente.

- Interfaz HMI: Permite a los operadores visualizar en tiempo real el estado del sistema, recibir alertas en caso de fallas y realizar ajustes manuales si es necesario.

- Sistema de registro: Cuenta los vasos servidos para llevar un control de la producción y detectar posibles fallas en el proceso.

## Funcionamiento

1. Al iniciar, el PLC verifica los niveles de café y agua. Si están dentro de los parámetros establecidos, activa el proceso.

2. La válvula de agua se abre y permite el llenado del compartimiento de preparación, mientras que la dosificadora agrega la cantidad exacta de café molido.

3. Una vez alcanzado el volumen adecuado, se activa el agitador para mezclar los ingredientes correctamente.

4. Después del tiempo preestablecido, la mezcla se vierte en un vaso previamente dispensado automáticamente.

5. Se registra el número de vasos servidos y se actualiza el estado del sistema en la HMI.

6. En caso de niveles bajos de café o agua, el sistema genera una alerta y detiene el proceso hasta que se recarguen los insumos.

# OpenPLC

## Variables 
![image](https://github.com/user-attachments/assets/012de201-a015-4ef6-9b74-781b8d28b2e0)

# Prototipado
El montaje de la maqueta representa físicamente el sistema automatizado de preparación de café, integrando los principales componentes eléctricos y mecánicos utilizados en la implementación real. En la maqueta se pueden observar los sensores de nivel y caudal, los actuadores como válvulas solenoides y motores, así como el PLC encargado de la automatización del proceso.

![image](https://github.com/user-attachments/assets/385d3bc4-3366-4f66-9961-91920ca5cee1)
![image](https://github.com/user-attachments/assets/1ff6a180-5d2a-4f2b-87db-ae718ca85143)
![image](https://github.com/user-attachments/assets/9d16c14a-8038-4024-b3e9-74ec4551015f)
![image](https://github.com/user-attachments/assets/c135317a-744f-4af2-9d7c-7489c3f9767f)
![image](https://github.com/user-attachments/assets/49724361-06d9-48fb-b08a-2f66b0afcc77)
![image](https://github.com/user-attachments/assets/9e3194eb-744a-466d-9111-518ee680a1a6)

# Análisis General
La automatización del proceso de preparación de café en Café & Máquinas S.A. representa un avance significativo en la optimización de la producción, reduciendo la intervención manual y mejorando la eficiencia operativa. A diferencia del sistema tradicional, que requiere que un operario dosifique manualmente los ingredientes y active cada etapa del proceso, la implementación de un PLC con sensores y actuadores permite un control preciso y estandarizado. A través de un HMI desarrollado en CODESYS, los operarios pueden monitorear en tiempo real el estado del sistema, garantizando un flujo continuo y supervisado del proceso. Esta transición no solo mejora la consistencia del producto final, sino que también reduce los errores humanos y optimiza el uso de los insumos.

Uno de los mayores desafíos del proyecto fue la integración del hardware con la lógica de control implementada en Ladder. Aunque la configuración inicial de la automatización no presentó problemas conceptuales, la elección de los actuadores nos llevó a enfrentarnos a un inconveniente técnico: utilizamos un servomotor para el dispensado de café, pero no consideramos que requería una señal analógica en lugar de una digital. Dado que OpenPLC no cuenta con una salida analógica nativa compatible con nuestro hardware, tuvimos que desarrollar una solución alternativa. Implementamos un Arduino adicional que actúa como convertidor de señales, recibiendo la señal digital del PLC y generando una señal analógica para el servomotor, permitiéndole funcionar correctamente dentro del sistema.

Este parcial, en el que tuvimos que diseñar y automatizar un proceso industrial, representó un desafío complejo pero enriquecedor. Aunque enfrentamos dificultades en la simulación, la integración del hardware y el desarrollo de la maqueta, logramos encontrar soluciones mediante el trabajo en equipo y la exploración de alternativas tecnológicas. Esta experiencia nos permitió reforzar nuestras habilidades en automatización y control, demostrando que con colaboración y creatividad es posible superar los obstáculos y alcanzar los objetivos planteados.

# Conclusiones
## Generales
La automatización del proceso de preparación de café en Café & Máquinas S.A. ha demostrado ser una solución efectiva para mejorar la eficiencia y estandarización del producto final. La implementación de un sistema basado en PLC, junto con una interfaz Hombre-Máquina (HMI), permite un control más preciso de cada etapa del proceso, reduciendo la intervención manual y minimizando los errores operativos. Además, el uso de sensores y actuadores optimiza el consumo de insumos, garantizando una producción más eficiente y reduciendo desperdicios.

Uno de los aprendizajes más importantes de este proyecto fue la integración de hardware y software en un entorno industrial. Enfrentamos desafíos relacionados con la compatibilidad de componentes y la necesidad de adaptar soluciones tecnológicas a las limitaciones del sistema. La solución implementada, utilizando un Arduino adicional para convertir señales digitales en analógicas, demostró la importancia de la flexibilidad y la capacidad de resolución de problemas en proyectos de automatización.

## Específicas
1. Estandarización del proceso: La automatización permitió eliminar la variabilidad en la preparación del café, asegurando que cada dosis de café y agua sea precisa y constante.

2. Optimización de recursos: La implementación del sistema redujo el desperdicio de insumos al utilizar solo la cantidad necesaria en cada preparación, aumentando la eficiencia del proceso.

3. Mejora en la supervisión: La integración de la HMI en CODESYS facilitó la supervisión del sistema en tiempo real, permitiendo a los operarios tomar decisiones informadas y reaccionar ante posibles fallos.

4. Desafíos técnicos y soluciones: La necesidad de generar una señal analógica para el servomotor fue un reto técnico que se resolvió mediante la implementación de un Arduino intermedio, demostrando la importancia de la adaptabilidad en la automatización industrial.

5. Trabajo en equipo: La colaboración entre los integrantes del grupo fue clave para la identificación de problemas y la implementación de soluciones efectivas, lo que permitió cumplir con los objetivos del proyecto a pesar de los desafíos encontrados.

La automatización del proceso de preparación de café ha sido una experiencia de aprendizaje valiosa que nos permitió aplicar conocimientos teóricos en un entorno práctico. A lo largo del desarrollo del proyecto, enfrentamos dificultades que requirieron soluciones innovadoras, reforzando nuestras habilidades en diseño de sistemas de control, integración de hardware y software, y trabajo en equipo. Los resultados obtenidos demuestran que la automatización es una herramienta clave para mejorar la eficiencia y la calidad en los procesos industriales, y que con creatividad y perseverancia, es posible superar cualquier obstáculo técnico.





