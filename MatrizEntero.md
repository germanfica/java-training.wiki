# MatrizEntero.trasponer
public static int[][] trasponer​(int[][] matriz)
## Descripción
Traspone una matriz de enteros.
```java
import xyz.germanfica.util.MatrizEntero;

public class Ejemplo {
    public static void main(String[] args) {
        // Declaración de variables
        int[][] matrizTraspuesta;

        // Inicialización de variables
        int[][] matriz = {{-1,2,5},{-2,3,7}};

        // Transponemos la matriz
        matrizTraspuesta = MatrizEntero.trasponer(matriz);

        // Mostramos la matriz transpuesta
        MatrizEntero.mostrar(matrizTraspuesta);
    }
}
```
## Parámetros
`matriz` - es la matriz de enteros que se quiere trasponer.
## Retorna
Devuelve la matriz traspuesta.