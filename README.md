# U1-practicas
TEMA
1.5. Representación y trazo de líneas y polígonos.
Seleccionamos la seccion de scripting en la la pantilla principal de Blender
<img width="1920" height="1080" alt="Captura de pantalla 2026-02-24 221816" src="https://github.com/user-attachments/assets/d9e30dc6-2bb3-4ee7-bd6b-d5854b5306d1" />

A continuacion hace clic en ek licono de texto 
<img width="1920" height="1080" alt="Captura de pantalla 2026-02-24 221816" src="https://github.com/user-attachments/assets/d9e30dc6-2bb3-4ee7-bd6b-d5854b5306d1" />

Nos abrir un pestaña similar a esta procederemos aqui el codigo en lenguaje Pyhon

Codigo listo para copiar
    
    import bpy
    import math
    
    def crear_poligono_2d(nombre, lados, radio):
    # Crear una nueva malla y un nuevo objeto
    malla = bpy.data.meshes.new(nombre)
    objeto = bpy.data.objects.new(nombre, malla)
    
    # Vincular el objeto a la escena actual
    bpy.context.collection.objects.link(objeto)
    
    vertices = []
    aristas = []
    
    # Cálculo de vértices usando coordenadas polares a cartesianas
    for i in range(lados):
        angulo = 2 * math.pi * i / lados
        x = radio * math.cos(angulo)
        y = radio * math.sin(angulo)
        vertices.append((x, y, 0)) # Z = 0 para mantenerlo en 2D
        
    # Definir las conexiones (aristas) entre los vértices
    for i in range(lados):
        aristas.append((i, (i + 1) % lados))
        
    # Cargar los datos en la malla
    malla.from_pydata(vertices, aristas, [])
    malla.update()

    # Limpiar la escena antes de empezar
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    # Llamada a la función: Un hexágono de radio 5
    crear_poligono_2d("Poligono2D", lados=6, radio=5)
una vez que hay fin la redaccion del texto procedemos a hacer el icono de reproduccion o "run"
![WhatsApp Image 2026-02-12 at 5 53 15 PM](https://github.com/user-attachments/assets/b470e889-a19e-4baf-9206-5e3bb8325bfa)

Práctica 1: Geometría Generativa con Python en Blender

 La Base MatemáticaPara posicionar los círculos, no utilizamos coordenadas cartesianas 
 x, y directamente, sino coordenadas polares (sen,cos y angulo). Para que Blender pueda procesarlas, el script realiza la siguiente conversión: x = r * cos(angulo), y = r * sen(angulo).
 Donde r es el radio y lo de dentro de parentésis es el ángulo en radianes. Como el círculo completo tiene 360°, utilizamos math.radians() para convertir los grados a un formato que Python pueda interpretar.

El siguiente código

    import bpy
    import math

    # 1. Configuración del entorno: Limpiar la escena
    # Selecciona todos los objetos y los elimina para evitar encimarlos [cite: 18, 26, 28]
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    # 2. Definición de variables [cite: 19, 30]
    radio = 3  # Distancia desde el origen [cite: 31]
    angulo_actual = 0  # Punto de partida en grados [cite: 32]
    paso_angular = 60  # Paso de 60° para obtener 6 círculos uniformes [cite: 15, 33]

    # 3. Trazado del origen: Círculo Central
    # Se crea la primitiva en el centro exacto de la escena (0,0,0) [cite: 20, 35, 36]
    bpy.ops.mesh.primitive_circle_add(radius=radio, location=(0, 0, 0), vertices=64)

    # 4. Ciclo WHILE para completar el patrón (El Reto)
    # Se ejecuta mientras el ángulo actual sea menor a 360 grados [cite: 94, 95]
    while angulo_actual < 360:
    # Calcular la nueva posición (x, y) usando el ángulo actual [cite: 96]
    x = radio * math.cos(math.radians(angulo_actual))
    y = radio * math.sin(math.radians(angulo_actual))
    
    # Llamar a la función de Blender para añadir el círculo en la nueva ubicación [cite: 97]
    bpy.ops.mesh.primitive_circle_add(radius=radio, location=(x, y, 0), vertices=64)
    
    # Actualización de estado: Incrementar el ángulo actual [cite: 99]
    # Sumamos el paso (60°) en cada vuelta para evitar un bucle infinito [cite: 99, 100]
    angulo_actual += paso_angular
    print("Patrón generado exitosamente.")

    
otra codigo 

    import bpy
    import math

    # -----------------------------
    # Paso 1: Limpiar la escena
    # -----------------------------
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete(use_global=False)

    # -----------------------------
    # Paso 2: Definir variables
    # -----------------------------
    radio = 2
    angulo_actual = 0
    paso = 120  # grados

    # -----------------------------
    # Paso 3: Crear círculo base
    # -----------------------------
    bpy.ops.mesh.primitive_circle_add(
    radius=radio,
    location=(0, 0, 0)
    )

    # -----------------------------
    # Paso 4: Crear círculos periféricos con while
    # -----------------------------
    while angulo_actual < 360:
    
    # Convertir ángulo a radianes
    theta = math.radians(angulo_actual)
    
    # Convertir coordenadas polares a cartesianas
    x = radio * math.cos(theta)
    y = radio * math.sin(theta)
    
    # Crear nuevo círculo en la posición calculada
    bpy.ops.mesh.primitive_circle_add(
        radius=radio,
        location=(x, y, 0)
    )
    
    # Incrementar el ángulo
    angulo_actual += paso

Un codigo en blender pasamos a darle a run script, con esto nos generará la siguiente figura
("Flor de vida").


 <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/277e7d19-760d-478b-9463-8c147ae19199" />

La Flor de la Vida es una figura geométrica formada por varios círculos del mismo tamaño que se superponen de manera simétrica, creando un patrón armonioso.
Este símbolo ha sido encontrado en diferentes culturas antiguas y ha sido considerado una representación de la conexión entre todos los elementos del universo. 
Su diseño combina arte y matemáticas, mostrando cómo la geometría puede expresar orden, equilibrio y belleza. Por esta razón, la Flor de la Vida es estudiada tanto desde el punto de vista cultural como geométrico.
La Flor de la Vida es una figura geométrica formada por múltiples círculos del mismo tamaño que se superponen de manera simétrica. 
Este patrón crea una estructura visual armoniosa que ha sido considerada un símbolo importante en diferentes culturas.

La Flor de la Vida es una figura geométrica que representa la armonía, la conexión y el equilibrio presentes en el universo.
Su estructura basada en círculos iguales demuestra cómo las matemáticas y la simetría pueden generar patrones complejos y significativos. 
A lo largo de la historia, distintas culturas la han considerado un símbolo de creación y unidad.
Además, su relación con la geometría muestra cómo las formas matemáticas también están presentes en la naturaleza, reforzando la idea de que todo está interconectado.


Practica2: Construcción Procedural de un Escenario 3D

El objetivo es automatizar la creación de un pasillo arquitectónico con iluminación y materiales dinámicos. 
Se busca que el alumno comprenda la importancia de la automatización en la creación de activos 3D y la gestión eficiente de la memoria en entornos de ejecución.
Técnicos

bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()

Escalamiento: Se aplica de forma condicional para introducir variabilidad visual en el eje Z, alterando la altura de los polígonos según la lógica de control del script.

Con código (rápido y elegante)

    import bpy

    # Crear material rojo
    material_rojo = bpy.data.materials.new(name="Rojo")
    material_rojo.use_nodes = True

    bsdf = material_rojo.node_tree.nodes["Principled BSDF"]
    bsdf.inputs["Base Color"].default_value = (1, 0, 0, 1)

    # Aplicarlo a los objetos seleccionados
    for obj in bpy.context.selected_objects:
    if obj.type == 'MESH':
        obj.data.materials.clear()
        obj.data.materials.append(material_rojo)
    print("Color cambiado a rojo ")


<img width="1536" height="1024" alt="3 mar 2026, 21_23_41" src="https://github.com/user-attachments/assets/e3729fe5-1fa5-4878-90c2-6c9e4a346af5" />


