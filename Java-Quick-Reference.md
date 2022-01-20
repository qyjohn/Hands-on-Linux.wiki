### Traditional File I/O

~~~~
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.BufferedReader;
import java.io.PrintWriter;
import java.io.IOException;
import java.util.Scanner;

// Read and write a byte
FileInputStream  in  = new FileInputStream("in.txt");
FileOutputStream out = new FileOutputStream("out.txt");
int c;
while ((c = in.read()) != -1) 
{
    out.write(c);
}
in.close();
out.close();

// Read and write a char
FileReader in  = new FileReader("in.txt");;
FileWriter out = new FileWriter("out.txt");
int c;
while ((c = in.read()) != -1) 
{
    out.write(c);
}
in.close();
out.close();

// Read and write a line
BufferedReader in  = new BufferedReader(new FileReader("in.txt"));
PrintWriter out    = new PrintWriter(new FileWriter("out.txt"));
String l;
while ((l = inputStream.readLine()) != null) 
{
    out.println(l);
}
in.close();
out.close();

// Scanner creates tokens from text
Scanner s = new Scanner(new BufferedReader(new FileReader("in.txt")));
while (s.hasNext()) 
{
    System.out.println(s.next());
}
s.close();
~~~~