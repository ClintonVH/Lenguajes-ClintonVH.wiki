E.T.E. 1

public class Test1{
    public Test1(){    }
    public void Test1(){    } ----> No es constructor, Es un metodo ya que tiene valor de retorno, No hay error
   }

E.T.E. 2

public class Test1{
   int x;
   float y; 
 public Test1(int x, float y){  }
 public Test1(float x, int y){  }
 public Test1(int y, float x){  } ------> Error se duplica el constructor
}