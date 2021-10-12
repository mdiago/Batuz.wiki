

```C#
          
// Creamos y preparamos un documento de ejemplo
Documento documento = CrearDocumentoEjemplo();
documento.CalcularImpuestos();            

// Texto html de plantilla de factura
var plantillaFacturaHtml = Resources.factura;            
RenderizadorHtml renderizadorHtml = new RenderizadorHtml(documento, 
    plantillaFacturaHtml);
// Texto html completado con los datos del documento
var facturaHtml = renderizadorHtml.Renderiza();

// Mediante el texto html obtenemos el pdf de factura
var pdfManager = new PdfManager();
var facturaPdf = pdfManager.GetPdfFormHtml(facturaHtml, "", 
    (byte[])Resources.seguiemj);

// Guardamos el pdf
var pdfPath = $"{Parametros.Actual.ParametrosAlmacen.RutaArchivosTemporales}TicketBai.pdf";
File.WriteAllBytes(pdfPath, facturaPdf);


```