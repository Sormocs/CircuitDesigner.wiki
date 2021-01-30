## **Algoritmo Dijkstra´s**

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

## **Algoritmos de ordenamiento QuickSort**

Método de ordenación interna basado en la partición que ordenar n elementos en un tiempo proporcional a n log n, mediante el uso de un pivote y sublistas por lo que la eficiencia y velocidad de ordenamiento que presenta es alta.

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

```
## **Algoritmos de ordenamiento ShellSort**

Método de ordenación interna basado en comparaciones e intercambios, el cual divide la lista original en varias sublistas pequeñas que son elegidas por un incremento i, lo que significa que la sublista está creada por los items que están separados por i items, estas sublistas son ordenadas por medio de inserción.
```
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

## **Write**
Write es la funcion encargada de escribir el grafo en un archivo .json para asi poder realizar las funcionalidades tanto de importar como de exportar, recibe el grafo, la posición de los nodos, la lista de las aristas, los nombres y valores de cada componente y el nombre con el que se desea guardar el circuito.
```
def Write(graph, nodes, s_edges,c_names,c_values,name):
    vertexes = graph.GetVertices()
    edges = graph.GetAristas()
    data = {}
    data['vertices'] = []
    data['edges'] = []
    data['nodes'] = []
    data['s_edges'] = []
    data['c_names'] = []
    data['c_values'] = []
    #data['p_names'] = []
    #data['p_values'] = []
    data['c_type'] = []

    i = 1
    for v in vertexes:
        data['vertices'].append({
            'name': vertexes[i].GetName(),
            'v': str(vertexes[i].GetV()),
            't':str(vertexes[i].GetT()),
            'a':str(vertexes[i].GetA()),
            'posx':str(vertexes[i].GetPos()[0]),
            'posy':str(vertexes[i].GetPos()[1])
        })
        i += 1
    for e in edges:
        data['edges'].append({
            'inicio':e[0],
            'fin':e[1],
            'valor':e[2]
        })
    if nodes != []:
        for n in nodes:
            data['nodes'].append({
                'posx':n[0],
                'posy':n[1]
            })

    if s_edges != []:
        for e in s_edges:
            data['s_edges'].append({
                'start':e[0],
                'end':e[1]
            })

    if c_names != []:
        for cn in c_names:
            data['c_names'].append({
                'c_name':cn
            })
            if cn == c_names[0]:
                data['c_type'].append({
                    'node': 'power'
                })
            else:
                data['c_type'].append({
                    'node': 'res'
                })

    if c_values != []:
        for cv in c_values:
            data['c_values'].append({
                'c_value':cv
            })

    with open(name+'.json','w') as file:
        json.dump(data,file)

```
## **Read**

Read es la función que se encarga de hacer posible el proceso de importar el circuito nuevamente. Primero tima como parámetro el nombre del archivo que busca, para así comenzar a interpretar y formar todas las listas necesarias para que la parte gráfica pueda mostrar el circuito y se vuelva a formar el grafo. Retorna todas las listas que forma con los componentes dentro de una matriz, la cual es enviada a las interfaces para que asignen los valores respectivos del grafo, la lista de nodos, de componentes, de nombre y valores de los componentes
```
def Read(name):
    with open(name+'.json') as json_file:
        graph = json.load(json_file)
        new_graph = Grafo()
        nodes = []
        s_edges = []
        c_names = []
        c_values = []
        c_type = []
        for v in graph['vertices']:
            if v['t'] == "True":
                new_graph.AgregarVertice(v['name'],int(v['v']),int(v['a']),True,[int(v['posx']),int(v['posy'])])
            else:
                new_graph.AgregarVertice(v['name'], int(v['v']), int(v['a']), False, [int(v['posx']),int(v['posy'])])

        for a in graph['edges']:
            new_graph.AgregarArista(a['inicio'],a['fin'],a['valor'])

        for n in graph['nodes']:
            nodes.append((n['posx'],n['posy']))

        for e in graph['s_edges']:
            s_edges.append((e['start'],e['end']))

        for n in graph['c_names']:
            c_names.append(n['c_name'])

        for v in graph['c_values']:
            c_values.append(v['c_value'])


        for c in graph['c_type']:
            c_type.append(c['node'])

        comps = [new_graph,nodes,s_edges,c_names,c_values,c_type]
        return comps
```