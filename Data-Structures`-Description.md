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
La creación de la matriz se presenta a continuación:
```cpp
void graph::createEdgesAndMatriz(int n){
    this->Matriz  = vector<vector<int>>( n , vector<int> (n, 0));
    char node = 'a';
    int r1;
    int r2;
    int v;
    srand (time(NULL));
    for(int i = 0; i<(3*n+3) ; i++){

        r1 = (rand() % ( n ));
        r2 = (rand() % ( n ));
        v = (rand()%(9)) +1 ;
        if(relationNotExist( r1,  r2 )){
            cout<<r1;
            cout<<r2;
            cout<<v;
            cout<<endl;
            Matriz[r1][r2] = v;
            Matriz[r2][r1] = v;
            edges.push_back(edge (node+r1,  node+r2  , v));
        }
    }