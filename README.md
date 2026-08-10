package lab1;
import java.util.Scanner;
import java.util.Arrays;
public class Assign1
{
    private static Scanner sc=null;
    private static int[] arr;



    public static int[] constructarr(){
            System.out.println("enter the number of elements");
            int size=sc.nextInt();
            int arr[]=new int[size];
            for(int i=0;i<size;i++)
            {
                arr[i]=sc.nextInt();
            }
            return arr;
    }
    public static void duplicate(int[] args){

            int var=args[0];
            for(int i=0;i<args.length;i++){
                for(int j=0;j<args.length;j++)
                {
                    if(args[i]==args[j]){
                        System.out.println(args[i]);
                    }
                }
                break;
            }
    }

    public static void SmallestandLargest(int[] args){
            System.out.println("enter the kth element");
            int k=sc.nextInt();
            Arrays.sort(args);

        System.out.println("the kth smallest element is:"+ (k-1));
        System.out.println("the kth largest element is:"+ (args.length-k));

    public static void MoveElements(int[] args){
        int temp=0;
        int j=0;
              for(int i=0;i<args.length;i++)

              {
                  if(args[i]<0){
                      temp=args[i];
                      args[i]= args[j];
                      args[j]=temp;
                      j++;
                  }
              }
              System.out.println("the updated array is:"+ args[j]);
        }

        public static void
        public static void mainapp(int[] args)
        {
        int choice=0;
        do {
            System.out.println("****** Main app*******");
            System.out.println("1, Q1");
            System.out.println("Q2, 2");
            System.out.println("Q3 , 3");
            System.out.println("Q4, 4");
            System.out.println("Q5, 5");
            System.out.println("Q6, 6");

        }while(choice>0);



    }

    }
    public static  void main(String[] args)
    {
        
    }

}
