# desafio_3_java
 El programa debe mostrar cada entero en pantalla junto con un mensaje que diga si es par o no lo es. Además, el programa debe ir sumando todos los valores impares que se vayan generando. El procesamiento debe detenerse en el momento en que la suma supere el valor 25. Al finalizar, debe mostrar en pantalla la suma calculada.

import java.util.Random;

public class Desafio_3 {

public static void main(String[] args) {
        Random r = new Random();
        int sum = 0;
        while (sum < 25) {
            int n = r.nextInt(11);
            // con el if cheque si es par o imapr y de acuerdo a ello lo sumo en la variable sum
                if (n % 2 == 0){
                    System.out.println("El número " + n + " es PAR");
                } else{
                    System.out.println("El número " + n + " es IMPAR");
                    sum += n;
                    }
            }      
            System.out.println("Suma final: " + sum);
            }
}
