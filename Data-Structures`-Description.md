### For the Image Recovery Proyect:
We used the Qt library called QColor to create some bidimentional arrays to store the pixels' information in order to have  matrix with the same amount of pixels than the erased part. It is posible to see it`s implementation for generating the initial population in the Genetic class code represented as next:
```cpp
for (int i=0; i<h; i++){
    for (int j=0; j<w; j++){
        int rand1 = randomNumber();
        int rand2 = randomNumber();
        int rand3 = randomNumber();
        colorArray[i][j]= QColor(rand1,rand2,rand3);
    }
}
```
### For the Rent a Car Proyect:
Para este proyecto fue utilizada la clase grafo, la cual posee las funciones de crear los "nodos", así como el método createEdges() el cual se encarga de la creación de las aristas (clase edges), las cuales cuentan un peso generado de forma aleatoria, que conectaran a dichos nodos; todo esto es realizado por medio de una lista de nodos. 