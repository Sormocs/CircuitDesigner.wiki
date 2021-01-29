Algoritmo Dijkstra´s

Se le pasa el vértice desde el cual queremos que sea nuestro vértice inicial y al cual genera el camino más corto, también usaremos un algoritmo que se genere el mínimo de la lista no visitamos y el método Camino donde se genera la lista con los nodos visitados en el camino más corto además de su valor.


```
    def DikjstraMinimo(self, vertice):

        """Calcula el camino más corto de x a y nodo"""

        self.ResetearVisitado()

        if vertice in self.vertices:
            self.vertices[vertice].distancia = 0
            actual = vertice
            noVisitados = []

            for i in self.vertices:
                if i != vertice:
                    self.vertices[i].distancia = float('inf')

                self.vertices[i].padre = None
                noVisitados.append(i)

            while len(noVisitados) > 0:

                for vecino in self.vertices[actual].vecinos:
                    if self.vertices[vecino[0]].visitado == False:
                        if self.vertices[actual].distancia + vecino[1] < self.vertices[vecino[0]].distancia:
                            self.vertices[vecino[0]].distancia = self.vertices[actual].distancia + vecino[1]
                            self.vertices[vecino[0]].padre = actual

                self.vertices[actual].visitado = True
                noVisitados.remove(actual)

                actual = self.Minimo(noVisitados)

        else:
            return False

    def Camino(self, a, b):

        """Genera una listas con el camino más alto y menor de un nodo a otro usando las variables generadas por diksjtra"""

        camino = []
        actual = b

        while actual != None:
            camino.insert(0, actual)
            actual = self.vertices[actual].padre

        return [camino, self.vertices[b].distancia]

    def Minimo(self, lista):

        """Calcula el valor minimo de la lista noVisitados"""

        if len(lista) > 0:
            m = self.vertices[lista[0]].distancia
            v = lista[0]

            for i in lista:
                if m > self.vertices[i].distancia:
                    m = self.vertices[i].distancia
                    v = i

            return v

```

Algoritmos de ordenamiento QuickSort y ShellSort para ordenar los nodos de forma ascendente y descendente.

```
    def QuickSort(self,lista, start, end):

        """Algoritmo de ordenamiento QuickSort"""

        if end - start > 1:

            p = self.Partition(lista,start,end)
            self.QuickSort(lista, start,p)
            self.QuickSort(lista, p+1, end)

    def Partition(self,lista, start, end):

        pivot = lista[start]
        i = start+1
        j = end - 1

        while True:

            while(i <= j and lista[i] <= pivot):
                i = i+1

            while(1<=j and lista[1] >= pivot):
                j = j+1

            if i <= j:
                lista[i],lista[j] = lista[i],lista[j]

            else:

                return j

    def ShellSort(self,lista, n):

        """Algortimos de ordenamiento de shellsort"""

        interval = n//2

        while interval > 0:
            for i in range(interval, n):
                temp = lista[i]
                j = i
                while j >= interval and lista[j - interval] > temp:
                    lista[j] = lista[j - interval]
                    j -= interval
                lista[j] = temp
            interval // 2
```

Write
```
```
Read
```
```