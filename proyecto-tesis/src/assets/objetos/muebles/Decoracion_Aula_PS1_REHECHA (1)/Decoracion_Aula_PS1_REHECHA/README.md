# Decoración del aula — versión rehecha (PS1)

Paquete de 9 modelos 3D independientes, revisados para corregir los defectos señalados en Godot: texto visible en el pizarrón, bandera continua con Sol de Mayo, mapa con contorno geográfico de Argentina y libros físicamente apilados sin huecos.

## Modelos

- **Pizarron_Simulacro**: pizarrón mural con texto manuscrito blanco tipo tiza: “¿POR QUÉ ES IMPORTANTE EL SIMULACRO?” y explicación breve sobre actuar con calma, reconocer salidas, seguir indicaciones y cuidarnos entre todos. Tiene una ilustración de salida y una bandeja con tiza y borrador.
- **Bandera_Argentina_Mural**: solamente la tela de la bandera argentina, plana y de doble cara; franjas celeste-blanco-celeste, Sol de Mayo centrado, sin mástil ni soportes.
- **Reloj_Pared**: esfera con números 1–12 y 60 marcas. Las agujas son geometría 3D separada e indican las 14:00 (minutero en 12, horario en 2).
- **Mapa_Argentina_Mural**: mapa mural de Argentina con marcador de Buenos Aires, las Islas Malvinas señaladas en su ubicación geográfica y un recuadro inferior con el detalle de Gran Malvina y Soledad. Sin límites provinciales.
- **Cartelera_Aula**: corcho con avisos de simulacro, horarios y recordatorios, impresos y con chinchetas.
- **Pila_Libros_Escritorio**: Matemática, Física y cuaderno verde. Cada libro es un bloque de páginas cerrado por tapas en contacto; los tres quedan apoyados uno sobre otro sin espacios flotantes.
- **Portalapices_Escritorio**: portalápices metálico, cinco lápices afilados, goma y sacapuntas.
- **Papelera_Aula**: papelera verde azulado con nervaduras, borde y papel visible.
- **Maceta_Aula**: maceta con tierra y hojas low-poly.

## Godot 4.8

1. Descomprimí la carpeta `Decoracion_Aula_PS1_REHECHA` dentro de tu proyecto (por ejemplo, `res://src/assets/objetos/`).
2. Esperá la importación.
3. Arrastrá el archivo `.glb` del objeto desde el panel Sistema de archivos al visor 3D.
4. Para editar una pieza, desplegá el nodo importado en el árbol. Para cambios de geometría más profundos, abrí el GLB en Blender o guardá una copia como escena local.
5. Por objeto, usá GLB **o** OBJ/MTL, no ambos a la vez.

Los GLB incluyen materiales y texturas incrustadas. Los OBJ usan `Materiales.mtl` y rutas relativas a `Texturas/`.

## Fuentes cartográficas

- Contorno general de Argentina y ubicación geográfica de las Islas Malvinas: Natural Earth, datos vectoriales de uso público (https://www.naturalearthdata.com/).
- Referencia visual del detalle insular: GinkgoMaps, *Falkland Islands (Islas Malvinas): Outline Map*, licencia CC BY 3.0 (https://www.ginkgomaps.com/en/rl3c_fk_falkland-islands_map_plaindcw_ja_a4.pdf). El contorno del recuadro se redibujó para este material escolar.

## Medidas

Todas las medidas están expresadas en metros. Los modelos murales quedan centrados en su origen local; orientá la cara frontal hacia el interior del aula.

## Alcance de la comprobación

Los GLB se abrieron con trimesh y se renderizaron mediante VTK para revisar las caras frontales y la legibilidad de las texturas. El ZIP se comprobó por integridad. No se probó la importación dentro de tu proyecto Godot, por lo que puede hacer falta ajustar escala, altura y rotación al colocarlos.
