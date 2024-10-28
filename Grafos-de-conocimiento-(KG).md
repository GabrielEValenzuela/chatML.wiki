### 1. ¿Qué es un grafo de conocimiento?

Un **grafo de conocimiento (KG)** es una representación estructurada del conocimiento. Está formado por **entidades** (como personas, lugares u objetos) y **relaciones** entre estas entidades. Es como una red o un grafo en el que cada **nodo** es una entidad y cada **borde** es una relación.

Por ejemplo:
- En un grafo de conocimiento sobre películas, los nodos podrían representar **actores**, **películas** y **directores**.
- Las aristas podrían representar relaciones como «actuó en», «dirigió» o «coprotagonizó con».

![image](https://github.com/user-attachments/assets/296d7a6e-c6d8-4133-9a29-bb0a151289aa)


Los grafos de conocimiento se utilizan para codificar relaciones complejas de forma que los ordenadores puedan entenderlas, consultarlas y analizarlas.

### 2. Componentes básicos de un grafo de conocimiento

Un grafo de conocimiento se compone típicamente de

- **Entidades (nodos)**: Los objetos o «cosas» del grafo, como personas, lugares, empresas o productos. Cada entidad suele tener un identificador único o una etiqueta (como «Jorgito» o «La Plata»).
  
- **Relaciones (aristas)**: Las conexiones entre entidades, que representan cómo están relacionadas. Por ejemplo, una arista puede representar «trabaja en», «situado en» o «amigo de».
  
- **Ternas**: La estructura de datos fundamental en un grafo de conocimiento, escrita como `(cabeza, relación, cola)` o `(entidad1, relación, entidad2)`. Por ejemplo, `(Jorgito, trabaja en, empresa de alfajores)` es una terna.
  
- **Atributos**: Información adicional sobre una entidad, como la edad de una persona o la población de una ciudad. No suelen ser nodos ni aristas, sino metadatos adjuntos a los nodos.


### 3. Cómo se construyen los grafos de conocimiento

Los grafos de conocimiento pueden crearse a partir de diversas fuentes de datos, como bases de datos, contenidos web o documentos de texto. A menudo se construyen mediante una combinación de **introducción manual de datos**, **extracción de datos** de fuentes estructuradas y **procesamiento del lenguaje natural (PLN)** para extraer información de texto no estructurado.

### 4. Usos clave de los gráficos de conocimiento

Los gráficos de conocimiento son muy versátiles y pueden utilizarse de varias maneras:

1. **Recuperación de información**: Los grafos de conocimiento mejoran los motores de búsqueda al comprender las relaciones entre términos. Por ejemplo, cuando se busca «libros de George Orwell», un grafo de conocimiento ayuda al motor a recuperar libros relacionados con ese autor.
  
2. **Sistemas de recomendación:** Los grafos de conocimiento ofrecen recomendaciones contextualizadas. Por ejemplo, un sistema de recomendación de películas podría sugerir películas con actores que le gustan al usuario o películas similares a las que ha disfrutado en el pasado.

3. **Comprensión del lenguaje natural (NLU)**: Los grafos de conocimiento mejoran las aplicaciones NLP proporcionando información de fondo. Por ejemplo, un chatbot podría utilizar un grafo de conocimiento para entender preguntas sobre productos o lugares concretos.

4. **Razonamiento e inferencia**: Los grafos de conocimiento permiten a los sistemas hacer inferencias encontrando caminos entre entidades. Por ejemplo, dado que «Alicia trabaja con Bob» y «Bob vive en París», un sistema podría inferir una conexión entre Alicia y París.

Los grafos de conocimiento (KG) han sido adoptados por diversos campos de investigación (por ejemplo, la web semántica o la bioinformática) para representar información factual. Ejemplos de KG son DBpedia, Wikidata y el repositorio Bio2RDF. Aunque los KG existentes pueden contener miles de millones de enlaces, suelen estar incompletos (es decir, faltan enlaces). Los grafos de conocimiento integrados (KGE), que aprenden representaciones de vectores latentes para entidades y relaciones en los grafos de conocimiento preservando al máximo sus características estructurales, ofrecen una vía para predecir estos enlaces que faltan.

### 5. Incrustación de grafos de conocimiento

Para utilizar eficazmente los grafos de conocimiento en modelos de aprendizaje automático, necesitamos convertir sus entidades y relaciones en un formato numérico, conocido como **embeddings**. Las incrustaciones son vectores que representan entidades y relaciones en un espacio continuo. Esto permite a los algoritmos analizar y hacer predicciones basándose en la estructura del grafo.

**Técnicas comunes de incrustación**:
- **TransE**: Representa las relaciones como traslaciones en el espacio vectorial. Por ejemplo, `(cabeza + relación ≈ cola)`.
- **DistMult**: Utiliza la multiplicación de matrices para capturar relaciones simétricas.
- **ComplEx**: Utiliza números complejos para manejar relaciones simétricas y asimétricas.

[PyKEEN (Python KnowlEdge EmbeddiNgs)](https://github.com/pykeen/pykeen) es una herramienta que ayuda a crear estas incrustaciones.

### 6. Ejemplo: Knowledge Graph in Action

Supongamos que queremos construir un KG para una pequeña base de datos de películas, el cual se puede modelar de la siguiente forma:

#### Ternas

| Cabeza  | Relación   | Cola         |
|---------|------------|--------------|
| Tomas   | actuo_en   | Alfajores asesinos     |
| Emma    | actuo_en   | Alfajores asesinos      |
| Alfajores asesinos | dirijida_por | Stallone   |
| Tomas     | amigo_de  | Emma         |

#### Representación visual

```
    Tomas -------actuo_en------> Alfajores asesinos <------actuo_en-------- Emma
      |                           |
  amigo_de                   dirijida_por
      |                           |
     Emma                      Stallone
```

#### Queries

Con este gráfico de conocimiento, se pueden hacer preguntas como:
- **"¿Quién actuó en la película "Alfajores asesinos"? »** → La respuesta es Tomas y Emma.
- **"¿Quién dirigió películas en las que actuó Tom? »** → La respuesta es el Stallone.
- **«¿Quiénes son amigos de los actores que trabajaron con Emma? “** → La respuesta es Tomas (ya que Tomas y Emma están conectados a través de ”amigo_de»).

### 7. Construir y consultar un grafo de conocimiento

Si quieres construir y consultar un grafo de conocimiento mediante programación, puedes usar **[SPARQL](https://www.w3.org/TR/rdf-sparql-query/)** (un lenguaje de consulta para datos RDF) o bases de datos de grafos como **[Neo4j](https://neo4j.com/)** que permiten consultas complejas.

#### Ejemplo de SPARQL Query
```sparql
SELECT ?actor
WHERE {
    ?actor <actuo_en> <Alfajores asesinos>.
}
```

Esta consulta devuelve todas las entidades que actuaron en la «Alfajores asesinos».

---