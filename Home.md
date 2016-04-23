ackage pkg4th.lecture;


public  abstract class Lecture 

{  

    public abstract int sum(int a,int b);

    public abstract int mul(int a ,int b);

    public abstract int dive(int a ,int b);

    public abstract int subt(int a ,int b); 
   
}


package pkg4th.lecture;


public class B extends  Lecture 

{

    public int sum(int a, int b)

    {

        return a+b;

    }

    public int mul(int a, int b)

    {

        return a*b;

    }

    public int dive(int a, int b)

    {

        return a/b;

    }

    public int subt(int a, int b)

    {

        return a-b;

    }

}


package pkg4th.lecture;


  public class mainclass {
   
 public static void main(String []args){

         B obj=new B();

       System.out.println("Sum of two variables:="+" "+obj.sum(10,86));

       System.out.println("Multipalation of two variables:="+" "+obj.mul(10,5));

       System.out.println("Divition of two variables:="+" "+obj.dive(10,5));

       System.out.println("Subtraction of two variables:="+" "+obj.subt(20,10));

    }

}