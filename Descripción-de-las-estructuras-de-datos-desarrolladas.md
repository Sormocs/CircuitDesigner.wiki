## **Grafo**
Se utilizo para almacenar los vértices y sus conexiones para poder aplicar algoritmos que indiquen el camino más corto entre nodos.

```
class Grafo:

    """Clase del grafo, donde se almacenaran los nodos donde estaran los componentes."""

    def __init__(self):
        self.vertices = {}
        self.aristas = []
        self.id = 1

    def GetVertices(self):

        """retona los vertices"""
        return self.vertices

    def GetAristas(self):
        """retona las aristas"""
        return self.aristas

    def AgregarVertice(self,n,v,a,t,c):

        """Agrega un nodo además de aunmentar las id en 1"""

        self.vertices[self.id] = Vertice.Vertice(self.id,n,v,a,t,c)
        self.id+=1

    def AgregarArista(self, inicio, fin, valor):

        """Agrega una aritas que conecta 2 nodos"""

        if inicio in self.vertices and fin in self.vertices:
            self.aristas.append([inicio,fin,valor])
            self.vertices[inicio].AgregarVecino(fin, valor)
```
Clase Vertice utilizada para el grafo
```
class Vertice:

    """Clase que crea los nodos que iran almacenos en el grafo
    """

    def __init__(self, i,n,v,a,t,pos):

        self.id = i
        self.vecinos = []
        self.visitado = False
        self.padre = None
        self.name = n
        self.v = v
        self.a = a
        self.t = t
        self.distancia = float('inf')
        self.pos = pos

    def AgregarVecino(self, vertice, valor):

        """agrega una arista que conecta 2 nodos, recibe el nodo al cual se quiere conectar y el valor de dicha arista"""

        if id not in self.vecinos:
            self.vecinos.append([vertice, valor])
```