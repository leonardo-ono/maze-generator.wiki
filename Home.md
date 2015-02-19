```
package javaapplication191;

import java.awt.Point;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

/**
 *
 * @author leonardo
 */
public class Model {

    private int b[][];
    private Point exit;
    private int maxD;
    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Model model=new Model();
        model.generate(10, 10);
        model.print();
    }

    public int[][] getB() {
        return b;
    }

    public void generate(int cols, int rows) {
        cols=cols+(cols%2==0?1:0);
        rows=rows+(rows%2==0?1:0);
        b=new int[cols][rows];
        maxD=0;
        exit=new Point(1, 1);
        b[1][rows-2]=1;
        g(1, rows-2, 0); 
    }
    
    private void g(int x, int y, int p) {
        List<Integer> ds=new ArrayList<Integer>(Arrays.asList(new Integer[] {0, 1, 2, 3}));
        Collections.shuffle(ds);
        for (int d : ds) {
            int yd=(int) Math.sin(d*Math.toRadians(90));
            int xd=(int) Math.cos(d*Math.toRadians(90));
            //System.out.println(d);
            try {
                if (b[x+2*xd][y+2*yd]==0) {
                    b[x+2*xd][y+2*yd]=1;
                    b[x+1*xd][y+1*yd]=1;
                    //print();
                    g(x+2*xd, y+2*yd, p+1);
                }
            }
            catch (ArrayIndexOutOfBoundsException ex) { }
        }
        if (p==0) {
            b[exit.x][exit.y]=2;
        }
        else if (p>maxD) {
            maxD=p;
            exit.setLocation(x, y);
        }
    }
    
    private void print() {
        for (int y=0; y<b[0].length; y++) {
            for (int x=0; x<b.length; x++) {
                System.out.print(b[x][y]==0?"#":(b[x][y]==2?"x":" "));
            }
            System.out.println("");
        }
        System.out.println("");
        //try {
        //    Thread.sleep(100);
        //} catch (InterruptedException ex) {
        //    Logger.getLogger(Model.class.getName()).log(Level.SEVERE, null, ex);
        //}
    }
    
}
```
