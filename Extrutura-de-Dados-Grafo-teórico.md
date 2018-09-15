
Extrutura de Dados Grafo teórico é formada por um map que é análogo a um vetor, porém com indices desordenados.

``var GrafoTeorico = {
      vetor: {},
    }
   ``

O nó teórico é formado por um nome e uma lista de arestas(Adj)
``  var noTeorico = {
        Adj: {},
        nome: -1
      }
``
Uma aresta teórica é formada por um peso e no nó teórico é indexada pelo nó de fim da aresta.
``
var arestaTeorica = {
        peso: -1,
      }
``

   