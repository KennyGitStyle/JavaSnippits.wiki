import java.text.NumberFormat;
import java.util.Scanner;

public class NumberFormat {

    public static void main(String[] args){

        
        //Format double type into decimal using NumberFormat class

        double myFinance = 1_234_567.89;

        NumberFormat numberFormat = NumberFormat.getNumberInstance();

        System.out.println("£" + numberFormat.format(myFinance));




            }
}