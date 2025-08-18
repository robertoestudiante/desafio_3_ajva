# desafio_3_ajva
 El programa debe mostrar cada entero en pantalla junto con un mensaje que diga si es par o no lo es. Además, el programa debe ir sumando todos los valores impares que se vayan generando. El procesamiento debe detenerse en el momento en que la suma supere el valor 25. Al finalizar, debe mostrar en pantalla la suma calculada.

import java.util.Random;

public class Desafio_3 {

public static void main(String[] args) {
        Random r = new Random();
        int sum = 0;
        while (sum <= 25) {
            int n = r.nextInt(11);
                if (n % 2 == 0){
                    System.out.println("El npumero es PAR");
                    sum += n;
                } else{
                    System.out.println("El número IMPAR");
                    sum += n;
                    }
            }      
            System.out.println("Suma final: " + sum);
            }
}  
