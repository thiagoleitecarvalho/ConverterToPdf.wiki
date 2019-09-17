# Examples of Use

The Example class provides complete code to make conversions available today. This provides examples that show how to do type-specific conversions or generic conversions.

## Generic Conversions

Generic conversions are useful when you need to convert a heterogeneous list (different types) of files. In this type of conversion, the settings are not applicable. Another feature is that this conversion is slower than Specific Conversions, especially if we have Office files in the list. To see the example, go to the `convertByGenericConverter ()` method.

## Specific Conversions

Specific conversions are another way to work with ConverterToPdf. In this type of conversion, we can pass only one file, a list of files(see HTML conversion), or the bytes representing a specific file. This conversion is faster than generic conversions because there are no changes between converters. To see the examples, go to the `convertByByte ()` and `convertByFile ()` methods. If you need to, type specific settings can be passed. 

## Codes

```java
package client.example;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.file.Files;

import org.convertertopdf.configuration.implementation.TxtImageConfiguration;
import org.convertertopdf.exception.FileFormatException;
import org.convertertopdf.exception.FileNotInformedException;
import org.convertertopdf.exception.FileValidationException;
import org.convertertopdf.exception.PdfConverterException;
import org.convertertopdf.management.ConverterManager;
import org.convertertopdf.util.EFormat;
import org.convertertopdf.util.EOrientation;
import org.convertertopdf.util.EPageSize;

/**
 * Examples of usage the ConverterToPdf.
 * @author Thiago Leite
 * e-mail: thiagoleiteecarvalho@gmail.com
 */
public class Example {

	public static void main(String[] args) throws IOException, PdfConverterException, FileValidationException, FileFormatException, FileNotInformedException, InstantiationException, IllegalAccessException {

		Example example = new Example();

		example.convertByGenericConverter();
    		example.convertByByte();
		example.convertByFile();
		
	}

	private void convertByGenericConverter() throws PdfConverterException, FileNotFoundException, FileNotInformedException {
		
		File fileTxt = new File("resources/file.txt");
		File fileTiff = new File("resources/file.tif");
		File fileHtml = new File("resources/file.html");
		File fileOdt = new File("resources/file.odt");
		File fileJpg = new File("resources/file.jpg");
		File filePdf = new File("resources/file.pdf");
		File filePdf2 = new File("resources/file2.pdf");
		
		FileOutputStream fileOut = new FileOutputStream(
				"converted/genericFileConverted.pdf");
		
		ConverterManager
			.createGenericConverter()
			.from(fileTxt, filePdf2, fileTiff, fileHtml, fileOdt, fileTxt, filePdf, fileJpg)
			.to(fileOut)
			.convert();
	}

	private void convertByByte() throws IOException, PdfConverterException, FileValidationException,
			FileFormatException, FileNotInformedException, FileNotFoundException {
		
		byte[] filePdf = Files.readAllBytes(new File("resources/file.pdf").toPath());
		FileOutputStream fileOutPdf = new FileOutputStream("converted/pdfConverted1.pdf");
	
		ConverterManager
			.createConverterFor(EFormat.PDF)
			.from(filePdf)
			.to(fileOutPdf)
			.validade()
			.convert();
		
		byte[] fileTxt = Files.readAllBytes(new File("resources/file.txt").toPath());
		FileOutputStream fileOutTxt = new FileOutputStream("converted/txtConverted1.pdf");
	
		TxtImageConfiguration configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A4);
		configurations.setOrientation(EOrientation.LANDSCAPE);
		
		ConverterManager
			.createConverterFor(EFormat.TXT)
			.from(fileTxt)
			.to(fileOutTxt)
			.setConfigurations(configurations)
			.validade()
			.convert();

		File fileGif = new File("resources/file.gif");
		byte[] bytesGif = Files.readAllBytes(fileGif.toPath());
		FileOutputStream fileOutGif = new FileOutputStream("converted/gifConverted1.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.GIF)
			.from(bytesGif)
			.to(fileOutGif)
			.validade()
			.convert();

		configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A4);
				
		File fileTiff = new File("resources/file.tif");
		byte[] bytesTiff = Files.readAllBytes(fileTiff.toPath());
		FileOutputStream fileOutTiff = new FileOutputStream(
				"converted/tiffConverted1.pdf");

		
		ConverterManager
			.createConverterFor(EFormat.TIFF)
			.from(bytesTiff)
			.to(fileOutTiff)
			.setConfigurations(configurations)
			.validade()
			.convert();

		File fileJpeg = new File("resources/file.jpg");
		byte[] bytesJpeg = Files.readAllBytes(fileJpeg.toPath());
		FileOutputStream fileOutJpeg = new FileOutputStream(
				"converted/jpgConverted1.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.JPEG)
			.from(bytesJpeg)
			.to(fileOutJpeg)
			.validade()
			.convert();

		File file1Png = new File("resources/file.png");
		byte[] bytesPng = Files.readAllBytes(file1Png.toPath());
		FileOutputStream fileOutPng = new FileOutputStream(
				"converted/pngConverted1.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.PNG)
			.from(bytesPng)
			.to(fileOutPng)
			.validade()
			.convert();

		File fileBmpA = new File("resources/file1.bmp");
		byte[] bytesBmpA = Files.readAllBytes(fileBmpA.toPath());
		FileOutputStream fileOutBmpA = new FileOutputStream(
				"converted/bmpConverted1.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.BMP)
			.from(bytesBmpA)
			.to(fileOutBmpA)
			.validade()
			.convert();

		File fileBmpTiger = new File("resources/file2.bmp");
		byte[] bytesBmpTiger = Files.readAllBytes(fileBmpTiger.toPath());
		FileOutputStream fileOutBmpTiger = new FileOutputStream(
				"converted/tigerBmpConverted1.pdf");

		configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A1);		

		ConverterManager
			.createConverterFor(EFormat.BMP)
			.from(bytesBmpTiger)
			.to(fileOutBmpTiger)
			.setConfigurations(configurations)
			.validade()
			.convert();


		File fileRtf = new File("resources/file.rtf");
		byte[] bytesRtf = Files.readAllBytes(fileRtf.toPath());
		FileOutputStream fileOutRtf = new FileOutputStream(
				"converted/rtfConverted1.pdf");
	
		ConverterManager
			.createConverterFor(EFormat.RTF)
			.from(bytesRtf)
			.to(fileOutRtf)
			.validade()
			.convert();

		File fileDoc = new File("resources/file.doc");
		byte[] fileContentDoc = Files.readAllBytes(fileDoc.toPath());
		FileOutputStream fileOutDoc = new FileOutputStream(
				"converted/docConverted1.pdf");

		ConverterManager
			.createConverterFor(EFormat.DOC)
			.from(fileContentDoc)
			.to(fileOutDoc)
			.validade()
			.convert();

		File fileDocx = new File("resources/file.docx");
		byte[] bytesDocx = Files.readAllBytes(fileDocx.toPath());
		FileOutputStream fileOutDcox = new FileOutputStream(
				"converted/docxConverted1.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.DOCX)
			.from(bytesDocx)
			.to(fileOutDcox)
			.validade()
			.convert();
		
		File fileOdt = new File("resources/file.odt");
		byte[] bytesOdt = Files.readAllBytes(fileOdt.toPath());
		FileOutputStream fileOutOdt = new FileOutputStream(
				"converted/odtConverted1.pdf");
	
		ConverterManager
			.createConverterFor(EFormat.ODT)
			.from(bytesOdt)
			.to(fileOutOdt)
			.validade()
			.convert();

		File fileHtml = new File("resources/file.html");
		byte[] bytesHtml = Files.readAllBytes(fileHtml.toPath());
		FileOutputStream fileOutHtml = new FileOutputStream(
				"converted/htmlConverted1.pdf");
	
		ConverterManager
			.createConverterFor(EFormat.HTML)
			.from(bytesHtml)
			.to(fileOutHtml)
			.validade()
			.convert();

	}

	private void convertByFile() throws PdfConverterException, FileValidationException, FileFormatException,
			FileNotInformedException, FileNotFoundException, IOException {
		
		File filePdf = new File("resources/file.pdf");
		FileOutputStream fileOutPdf = new FileOutputStream(
				"converted/pdfConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.PDF)
			.from(filePdf)
			.to(fileOutPdf)
			.validade()
			.convert();
		
		File fileTxt = new File("resources/file.txt");
		FileOutputStream fileOutTxt = new FileOutputStream(
				"converted/txtConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.TXT)
			.from(fileTxt)
			.to(fileOutTxt)
			.validade()
			.convert();

		File fileGif = new File("resources/file.gif");
		FileOutputStream fileOutGif = new FileOutputStream(
				"converted/gifConverted.pdf");

		TxtImageConfiguration configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A3);

		ConverterManager
			.createConverterFor(EFormat.GIF)
			.from(fileGif)
			.to(fileOutGif)
			.setConfigurations(configurations)
			.validade()
			.convert();

		File fileTiff = new File("resources/file.tif");
		FileOutputStream fileOutTiff = new FileOutputStream(
				"converted/tiffConverted.pdf");

		configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A4);

		ConverterManager
			.createConverterFor(EFormat.TIFF)
			.from(fileTiff)
			.to(fileOutTiff)
			.setConfigurations(configurations)
			.validade()
			.convert();

		File fileJpeg = new File("resources/file.jpg");
		FileOutputStream fileOutJpeg = new FileOutputStream(
				"converted/jpgConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.JPEG)
			.from(fileJpeg)
			.to(fileOutJpeg)
			.validade()
			.convert();

		File filePng = new File("resources/file.png");
		FileOutputStream fileOutPng = new FileOutputStream(
				"converted/pngConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.PNG)
			.from(filePng)
			.to(fileOutPng)
			.validade()
			.convert();

		File fileBmpA = new File("resources/file1.bmp");
		FileOutputStream fileOutBmpA = new FileOutputStream(
				"converted/bmpConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.BMP)
			.from(fileBmpA)
			.to(fileOutBmpA)
			.validade()
			.convert();

		File fileBmpL = new File("resources/file1.bmp");
		FileOutputStream fileOutBmpL = new FileOutputStream(
				"converted/bmpConvertedL.pdf");

		configurations = new TxtImageConfiguration();
		configurations.setOrientation(EOrientation.LANDSCAPE);
		
		ConverterManager
			.createConverterFor(EFormat.BMP)
			.from(fileBmpL)
			.to(fileOutBmpL)
			.setConfigurations(configurations)
			.validade()
			.convert();

		File fileBmp = new File("resources/file2.bmp");
		FileOutputStream fileOutBmp2 = new FileOutputStream(
				"converted/tigerBmpConverted.pdf");

		ConverterManager
			.createConverterFor(EFormat.BMP)
			.from(fileBmp)
			.to(fileOutBmp2)
			.validade()
			.convert();

		File fileRtf = new File("resources/file.rtf");
		FileOutputStream fileOutRtf = new FileOutputStream(
				"converted/rtfConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.RTF)
			.from(fileRtf)
			.to(fileOutRtf)
			.validade()
			.convert();

		File fileDoc = new File("resources/file.doc");
		FileOutputStream fileOutDoc = new FileOutputStream(
				"converted/docConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.DOC)
			.from(fileDoc)
			.to(fileOutDoc)
			.validade()
			.convert();

		File fileDocx = new File("resources/file.docx");
		FileOutputStream fileOutDocx = new FileOutputStream(
				"converted/docxConverted.pdf");

		ConverterManager
			.createConverterFor(EFormat.DOCX)
			.from(fileDocx)
			.to(fileOutDocx)
			.validade()
			.convert();

		File fileOdt = new File("resources/file.odt");
		FileOutputStream fileOutOdt = new FileOutputStream(
				"converted/odtConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.ODT)
			.from(fileOdt)
			.to(fileOutOdt)
			.validade()
			.convert();

		File fileHtml1 = new File("resources/file.html");
		File fileHtml2 = new File("resources/file.html");
		FileOutputStream fileOutHtml = new FileOutputStream(
				"converted/htmlConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.HTML)
			.from(fileHtml1, fileHtml2)
			.to(fileOutHtml)
			.validade()
			.convert();
	}
}

```
[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Customized-Configurations)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Supported-Formats)