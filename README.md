Atividade 01 – Simulando um sistema escalar, crie um algoritmo em Java que receba do aluno as 8 notas anuais. O algoritmo deve calcular as médias bimestrais, as médias semestrais, e a média final.

import java.util.Scanner;

public class SistemaEscolar {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        double[] notas = new double[8]; // Array para armazenar as 8 notas

        // Recebendo as 8 notas do aluno
        for (int i = 0; i < 8; i++) {
            System.out.print("Digite a nota " + (i + 1) + ": ");
            notas[i] = scanner.nextDouble();
        }

        // Calculando médias bimestrais (cada nota representa um bimestre)
        System.out.println("\nMédias bimestrais:");
        for (int i = 0; i < 8; i++) {
            System.out.println("Bimestre " + (i + 1) + ": " + notas[i]);
        }

        // Calculando médias semestrais
        double mediaSemestre1 = (notas[0] + notas[1] + notas[2] + notas[3]) / 4;
        double mediaSemestre2 = (notas[4] + notas[5] + notas[6] + notas[7]) / 4;
        System.out.println("\nMédias semestrais:");
        System.out.println("1º Semestre: " + mediaSemestre1);
        System.out.println("2º Semestre: " + mediaSemestre2);

        // Calculando média final anual
        double mediaFinal = (mediaSemestre1 + mediaSemestre2) / 2;
        System.out.println("\nMédia final anual: " + mediaFinal);

        scanner.close();
    }
}
Atividade 02 – Desenvolva um algoritmo em Java que receba como entrada uma temperatura em graus Celsius (°C) digitado pelo usuário. O programa deverá realizar a conversão dessa temperatura para as escalas (°F) e kelvin (K), utilizando as seguintes formulas de conversão.

 Fahrenheit (°F) = (Celsius (°C) x 9/5) + 32
Kelvin (K) = Celsius (°C) + 273.15  
import java.util.Scanner;

public class ConversaoTemperatura {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Recebendo a temperatura em Celsius
        System.out.print("Digite a temperatura em °C: ");
        double celsius = scanner.nextDouble();

        // Convertendo para Fahrenheit
        double fahrenheit = (celsius * 9 / 5) + 32;

        // Convertendo para Kelvin
        double kelvin = celsius + 273.15;

        // Exibindo os resultados
        System.out.println("\nTemperatura convertida:");
        System.out.printf("Fahrenheit: %.2f °F\n", fahrenheit);
        System.out.printf("Kelvin: %.2f K\n", kelvin);

        scanner.close();
    }
}
