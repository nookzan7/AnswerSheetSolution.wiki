using com.snowtide; 
using com.snowtide.pdf; 
using java.io; 
  
class ExtractTextAllPages 
{ 
  public static void Main(string[] args) 
  { 
    string pdfFilePath = args[0]; 
    StringWriter text = new StringWriter(1024); 
    using (Document doc = PDF.open(pdfFilePath)) 
    { 
      doc.pipe(new OutputTarget(text)); 
    } 
    System.Console.WriteLine("The text extracted from {0} is:", 
      pdfFilePath); 
    System.Console.WriteLine(text.toString()); 
  } 
}