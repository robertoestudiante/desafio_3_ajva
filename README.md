# desafio_3_ajva
 El programa debe mostrar cada entero en pantalla junto con un mensaje que diga si es par o no lo es. Además, el programa debe ir sumando todos los valores impares que se vayan generando. El procesamiento debe detenerse en el momento en que la suma supere el valor 25. Al finalizar, debe mostrar en pantalla la suma calculada.
import java.util.Random;

public class SumaImpares {
    public static void main(String[] args) {
        Random random = new Random();
        int sumaImpares = 0;

        while (sumaImpares <= 25) {
            int numero = random.nextInt(11); // Genera un número entre 0 y 10
            if (numero % 2 == 0) {
                System.out.println(numero + " es par.");
            } else {
                System.out.println(numero + " es impar.");
                sumaImpares += numero;
            }
        }

        System.out.println("La suma de los números impares generados es: " + sumaImpares);
    }
}
