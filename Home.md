Welcome to the stackaInJava wiki!

package stackinjava;
import java.util.Scanner;
public class stackClass
{
    protected int [] arry;
    protected int top;
    protected int maxsize;
    stackClass(int n)
    {
        this.maxsize=n;
        this.arry=new int[maxsize];
        this.top=-1;
    }
    public boolean isEmpty()
    {
        if(this.top==-1)
            return  true;
        else
            return false; 
    }
    public boolean isFull()
    {
        if(this.top==(this.maxsize-1))
            return  true;
        else
            return false; 
    }
    
    public void push(int n)
    {
        if(isFull()==true)
            System.out.println("Stack is full");
        else
        {
           this.top=this.top+1;
          this.arry[this.top]=n;
        }  
    }
    public int pop()
    {
        int n=0;
    if(isEmpty()==true)
        {
            System.out.println("Stack is empty");
        }
    else
        {   
             n=this.top; 
             this.top=this.top-1;
        }
        return arry[n];
    }    
   void disply()
   {
       for(int i=top; i>=0; i--)
               System.out.println("the value is = :" + arry[i]);
   }
}
