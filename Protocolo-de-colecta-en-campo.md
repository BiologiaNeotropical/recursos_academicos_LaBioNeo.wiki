## Protocolo de colecta

### Antes de salir a campo

1. Imprimir formatos de colecta suficientes (se va a tener que entregar al menos 1 por cada localidad en la que se hayan colectado ejemplares)
  - Revisa el número de individuo y de ejemplar desde el que hay que empezar a contar.
2. Llevar GPS, tabla y lápices para poder anotar en campo

### En campo

**GPS**

3. Temporalmente escoger un prefijo inicial y llevar un registro adecuado de qué coordenadas corresponden a cada ejemplar. En lo posible marcar una coordenada por árbol. (*Al final de la salida se debe entregar la tabla con las coordenadas asociadas a cada individuo, los codigos del gps son temporales*)
  - De preferencia no tomar coordenadas con celular (especialmente dentro del bosque). En caso de que si conseguir altitud y precisión con el gps.

4. Tomar medidas de precisión horizontal y vertical en el GPS.

**Metadatos**
*El formato sugerido para cada localidad lo pueden encontrar en la carpeta de formatos*

![ejemplo_llenado_formato](https://github.com/BiologiaNeotropical/recursos_academicos_LaBioNeo/assets/60861846/9b1080aa-5fc4-47f1-964e-1e70a27fe2d4)

5. Registrar tipo de vegetación de cada individuo

6. Registrar otras observaciones importantes como datos fenológicos, uso del terreno (potrero, cafetal, etc.), otras plantas cercanas que pudieran ser de interés posterior (especies trabajadas por colaboradores).

7. Registrar si se llevó muestra de genética.

8. Hacer una descripción adecuada de la localidad

9. Registrar fecha de colecta y colectores.

10. Al final del día revisar que se tengan completos los datos de campo y las coordenadas.

**Tip:** En el GPS se puede asignar un símbolo diferente a los waypoints. Ese símbolo aparece por default una vez que es elegido. Es útil porque a través de los símbolos se pueden seleccionar conjuntos particulares de waypoints. Otra forma de seleccionar subconjuntos es por texto (usando el prefijo elegido).

**Genetica**

11. El código en la bolsa de la muestra de genética debe coincidir con el código del individuo.

12. En caso de que se vayan a almacenar con sílica, limpiar las hojas con alcohol antes de ponerlas en la sílica. Esto es para evitar contaminación en las hojas que una vez que están secas es difícil de remover. (*las hojas que se mantienen frescas se pueden limpiar en el laboratorio, antes de moler*)

13. Después de terminar de prensar, revisar que se hayan tomado todas las muestras de genética.

### Después de campo

14. Revisar que todo el material que se llevaron haya regresado. **Entregar una lista de material que haya que reponer.**

15. Antes de meter las bolsas de genética al congelador, revisa que tengas los codigos apropiados.
  - Etiqueta la bolsa que contiene las muestras de acuerdo a la repisa en donde se van a guardar y con el número consecutivo que le corresponde (dentro de esa repisa).
  - Anota el código que asignaste a la bolsa en tus hojas con datos de campo.


16. Lo más pronto que puedas, digitaliza la información que recolectaste en campo y ponla a disposición de todos.
  - Revisa que tus coordenadas correspondan a los lugares que visitaste
  - ¡Actualiza la base de datos de ejemplares! (en caso de que se te dificulte genera las tablas correspondientes a tus datos y pide ayuda)
  - Actualiza las tablas de gastos una vez que hayas hecho cuentas y juntado las facturas del viaje, para que se pueda hacer un buen presupuesto el año que viene.


17. Guarda tus formatos de colecta de datos botanicos en la carpeta del laboratorio. (Respaldo en físico de la información).

18. Genera las etiquetas de tus ejemplares (utiliza el template de etiquetas de word que está guardado en la carpeta de etiquetas y una tabla de excel) y añádela al periódico de cada ejemplar

19. Fotografía los ejemplares que se colectaron en la salida (2 fotos por ejemplar, haz y envés). El codigo de la foto se construye de la siguiente manera:
  - 2 letras del pais, 3 letras del estado, id_ejemplar, guion bajo, 1 ó 2 dependiendo si es haz o reves
  > Ejemplo: MXJAL1162_1.jpeg

  **Tip:** Si lo quieres intentar de forma automática, los nombres de los archivos se pueden cambiar en R con la función `file.rename()`

  **Sugerencia:** *haz un respaldo de las fotos y algunas pruebas antes de hacerlo con todas*
  ```
  Genera una tabla con la siguiente información

      id_ejemplar   nombre_foto     nuevo_nombre
      1162          IMG_0799.jpeg   MXJAL1162_1.jpeg
      1162          IMG_0800.jpeg   MXJAL1162_2.jpeg

  La puedes meter a la siguiente función

  file.rename(from = tabla$nombre_foto, to = tabla$nuevo_nombre)
```

20. Termina de actualizar la base de datos con la información de las fotos. Sube tus fotos a la carpeta compartida de [drive](https://drive.google.com/drive/folders/1yIp6QcDyybJY77OXs0-89Clibz99G2o8?usp=sharing)