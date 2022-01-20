### Traditional byte stream, char stream, 

~~~~
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.BufferedReader;
import java.io.PrintWriter;
import java.io.IOException;

// Read and write a byte
FileInputStream  in  = new FileInputStream("in.txt");
FileOutputStream out = new FileOutputStream("out.txt");
int c;
while ((c = in.read()) != -1) 
{
    out.write(c);
}

// Read and write a char
FileReader in  = new FileReader("in.txt");;
FileWriter out = new FileWriter("out.txt");
int c;
while ((c = in.read()) != -1) 
{
    out.write(c);
}

// Read and write a line
BufferedReader in  = new BufferedReader(new FileReader("in.txt"));
PrintWriter out    = new PrintWriter(new FileWriter("out.txt"));
String l;
while ((l = inputStream.readLine()) != null) 
{
    out.println(l);
}
~~~~