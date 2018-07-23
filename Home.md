# Xml to xsd to java

Índice
1. Periodos.xml
2. Converter XML to XSD
3. Converter XSD to JAVA
4. teste.java

## Periodos.xml
```xml
 <periodoXmls>
   <periodoXml>
     <inicio>2012-02-28T00:00:00-03:00</inicio>
     <fim>2012-07-08T00:00:00-03:00</fim>
     <sigla>2012s01</sigla>
   </periodoXml>
   <periodoXml>
     <inicio>2012-07-31T00:00:00-03:00</inicio>
     <fim>2012-12-10T00:00:00-02:00</fim>
     <sigla>2012s02</sigla>
   </periodoXml>
 </periodoXmls>
```
## Converter XML to XSD
```sh
$ java -jar trang.jar  Periodos.xml Periodos.xsd
```
## Converter XSD to JAVA
O xjc vem junto com o SDK
```sh
$ xjc Periodos.xsd
```
## teste.java
```java
import java.io.IOException;
import java.io.StringReader;
import javax.xml.bind.JAXBContext;
import javax.xml.bind.JAXBException;
import javax.xml.bind.Unmarshaller;
import javax.xml.parsers.ParserConfigurationException;
import org.xml.sax.SAXException;
import teste.generated.PeriodoXml;
import teste.generated.PeriodoXmls;
import teste.webSERvice.SolicitarListaPeriodosResponse;

public class Teste 
{

   public static void main(String[] args) throws ParserConfigurationException, SAXException, IOException, JAXBException 
   {
       System.out.println(unm2().getPeriodoXml().get(1).getSigla());
   }

   public static PeriodoXmls unm2() throws JAXBException 
   {
      JAXBContext jaxbContext = JAXBContext.newInstance(PeriodoXmls.class);
       Unmarshaller unmarshaller = jaxbContext.createUnmarshaller();

       StringReader reader = new StringReader("<?xml version=\"1.0\" encoding=\"UTF-8\"?>    <periodoXmls>        <periodoXml>            <inicio>2012-02-28T00:00:00-03:00</inicio>            <fim>2012-07-08T00:00:00-03:00</fim>            <sigla>2012s01</sigla>        </periodoXml>        <periodoXml>            <inicio>2012-07-31T00:00:00-03:00</inicio>            <fim>2012-12-10T00:00:00-02:00</fim>            <sigla>2012s02</sigla>        </periodoXml>    </periodoXmls> ");
       PeriodoXmls periodo = (PeriodoXmls) unmarshaller.unmarshal(reader);
       return periodo;
   }
}
```
