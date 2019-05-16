# Examples of Use

The Example Class provides a complete code to make the conversions currently available.

```java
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
		
    	        example.convertByByte();
		example.convertByFile();
		
	}

	private void convertByByte() throws IOException, PdfConverterException, FileValidationException,
			FileFormatException, FileNotInformedException, FileNotFoundException {
		
		File fileTxt = new File("resources/file.txt");
		byte[] bytesTxt = Files.readAllBytes(fileTxt.toPath());
		
		TxtImageConfiguration configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A4);
		configurations.setOrientation(EOrientation.LANDSCAPE);
		
		ConverterManager converterManagerTxt = new ConverterManager();
		byte[] fileConvertedTxt = converterManagerTxt
				.createFor(EFormat.TXT)
				.setFile(bytesTxt)
				.setConfigurations(configurations)
				.validade()
				.convert();

		FileOutputStream outTxt = new FileOutputStream(
				"converted/txtConverted1.pdf");
		outTxt.write(fileConvertedTxt);
		outTxt.flush();
		outTxt.close();
		
		ConverterManager converterManagerGif = new ConverterManager();
		File fileGif = new File("resources/file.gif");
		byte[] bytesGif = Files.readAllBytes(fileGif.toPath());
		
		byte[] fileConvertedGif = converterManagerGif
				.createFor(EFormat.GIF)
				.setFile(bytesGif)
				.validade()
				.convert();

		FileOutputStream outGif = new FileOutputStream(
				"converted/gifConverted1.pdf");
		outGif.write(fileConvertedGif);
		outGif.flush();
		outGif.close();
		
		configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A4);
				
		ConverterManager converterManagerTiff = new ConverterManager();		
		File fileTiff = new File("resources/file.tif");
		byte[] bytesTiff = Files.readAllBytes(fileTiff.toPath());
		
		byte[] fileConvertedTiff = converterManagerTiff
				.createFor(EFormat.TIFF)
				.setFile(bytesTiff)
				.setConfigurations(configurations)
				.validade()
				.convert();

		FileOutputStream outTiff = new FileOutputStream(
				"converted/tiffConverted1.pdf");
		outTiff.write(fileConvertedTiff);
		outTiff.flush();
		outTiff.close();

		ConverterManager converterManagerJpeg = new ConverterManager();
		File fileJpeg = new File("resources/file.jpg");
		byte[] bytesJpeg = Files.readAllBytes(fileJpeg.toPath());
		
		byte[] fileConverted1Jpeg = converterManagerJpeg
				.createFor(EFormat.JPEG)
				.setFile(bytesJpeg)
				.validade()
				.convert();

		FileOutputStream outJpeg = new FileOutputStream(
				"converted/jpgConverted1.pdf");
		outJpeg.write(fileConverted1Jpeg);
		outJpeg.flush();
		outJpeg.close();

		ConverterManager converterManagerPng = new ConverterManager();
		File file1Png = new File("resources/file.png");
		byte[] bytesPng = Files.readAllBytes(file1Png.toPath());
		
		byte[] fileConvertedPng = converterManagerPng
				.createFor(EFormat.PNG)
				.setFile(bytesPng)
				.validade()
				.convert();

		FileOutputStream outPng = new FileOutputStream(
				"converted/pngConverted1.pdf");
		outPng.write(fileConvertedPng);
		outPng.flush();
		outPng.close();

		ConverterManager converterManagerBmp = new ConverterManager();
		File fileBmpA = new File("resources/file1.bmp");
		byte[] bytesBmpA = Files.readAllBytes(fileBmpA.toPath());
		
		byte[] fileConvertedBmpA = converterManagerBmp
				.createFor(EFormat.BMP)
				.setFile(bytesBmpA)
				.validade()
				.convert();

		FileOutputStream outBmpA = new FileOutputStream(
				"converted/bmpConverted1.pdf");
		outBmpA.write(fileConvertedBmpA);
		outBmpA.flush();
		outBmpA.close();

		configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A1);		
		
		converterManagerBmp = new ConverterManager();
		File fileBmpTiger = new File("resources/file2.bmp");
		byte[] bytesBmpTiger = Files.readAllBytes(fileBmpTiger.toPath());
		
		byte[] fileConvertedBmpTiger = converterManagerBmp
				.createFor(EFormat.BMP)
				.setFile(bytesBmpTiger)
				.setConfigurations(configurations)
				.validade()
				.convert();

		FileOutputStream outBmpTiger = new FileOutputStream(
				"converted/tigerBmpConverted1.pdf");
		outBmpTiger.write(fileConvertedBmpTiger);
		outBmpTiger.flush();
		outBmpTiger.close();
		
		ConverterManager converterManagerRtf = new ConverterManager();
		File fileRtf = new File("resources/file.rtf");
		byte[] bytesRtf = Files.readAllBytes(fileRtf.toPath());
		
		byte[] fileConvertedRtf = converterManagerRtf
				.createFor(EFormat.RTF)
				.setFile(bytesRtf)
				.validade()
				.convert();

		FileOutputStream outRtf = new FileOutputStream(
				"converted/rtfConverted1.pdf");
		outRtf.write(fileConvertedRtf);
		outRtf.flush();
		outRtf.close();		
		
		ConverterManager converterManagerDoc = new ConverterManager();
		File fileDoc = new File("resources/file.doc");
		byte[] fileContentDoc = Files.readAllBytes(fileDoc.toPath());
		
		byte[] fileConvertedDoc = converterManagerDoc
				.createFor(EFormat.DOC)
				.setFile(fileContentDoc)
				.validade()
				.convert();

		FileOutputStream outDoc = new FileOutputStream(
				"converted/docConverted1.pdf");
		outDoc.write(fileConvertedDoc);
		outDoc.flush();
		outDoc.close();		

		ConverterManager converterManagerDocx = new ConverterManager();
		File fileDocx = new File("resources/file.docx");
		byte[] bytesDocx = Files.readAllBytes(fileDocx.toPath());
		
		byte[] fileConvertedDocx = converterManagerDocx
				.createFor(EFormat.DOCX)
				.setFile(bytesDocx)
				.validade()
				.convert();

		FileOutputStream outDcox = new FileOutputStream(
				"converted/docxConverted1.pdf");
		outDcox.write(fileConvertedDocx);
		outDcox.flush();
		outDcox.close();		
		
		ConverterManager converterManagerOdt = new ConverterManager();
		File fileOdt = new File("resources/file.odt");
		byte[] bytesOdt = Files.readAllBytes(fileOdt.toPath());
		
		byte[] fileConvertedOdt = converterManagerOdt
				.createFor(EFormat.ODT)
				.setFile(bytesOdt)
				.validade()
				.convert();

		FileOutputStream outOdt = new FileOutputStream(
				"converted/odtConverted1.pdf");
		outOdt.write(fileConvertedOdt);
		outOdt.flush();
		outOdt.close();		

		ConverterManager converterManagerHtml = new ConverterManager();
		File fileHtml = new File("resources/file.html");
		byte[] bytesHtml = Files.readAllBytes(fileHtml.toPath());
		
		byte[] fileConvertedHtml = converterManagerHtml
				.createFor(EFormat.HTML)
				.setFile(bytesHtml)
				.validade()
				.convert();

		FileOutputStream outHtml = new FileOutputStream(
				"converted/htmlConverted1.pdf");
		outHtml.write(fileConvertedHtml);
		outHtml.flush();
		outHtml.close();
	}

	private void convertByFile() throws PdfConverterException, FileValidationException, FileFormatException,
			FileNotInformedException, FileNotFoundException, IOException {
		
		ConverterManager converterManagerTxt = new ConverterManager();
		File fileTxt = new File("resources/file.txt");
		byte[] fileConvertedTxt = converterManagerTxt
				.createFor(EFormat.TXT)
				.setFile(fileTxt)
				.validade()
				.convert();

		FileOutputStream outTxt = new FileOutputStream(
				"converted/txtConverted.pdf");
		outTxt.write(fileConvertedTxt);
		outTxt.flush();
		outTxt.close();
		
		TxtImageConfiguration configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A3);

		ConverterManager converterManagerGif = new ConverterManager();
		File fileGif = new File("resources/file.gif");
		byte[] fileConvertedGif = converterManagerGif
				.createFor(EFormat.GIF)
				.setFile(fileGif)
				.setConfigurations(configurations)
				.validade()
				.convert();

		FileOutputStream outGif = new FileOutputStream(
				"converted/gifConverted.pdf");
		outGif.write(fileConvertedGif);
		outGif.flush();
		outGif.close();
		
		configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A4);
		
		ConverterManager converterManagerTiff = new ConverterManager();
		File fileTiff = new File("resources/file.tif");
		byte[] fileConvertedTiff = converterManagerTiff
				.createFor(EFormat.TIFF)
				.setFile(fileTiff)
				.setConfigurations(configurations)
				.validade()
				.convert();

		FileOutputStream outTiff = new FileOutputStream(
				"converted/tiffConverted.pdf");
		outTiff.write(fileConvertedTiff);
		outTiff.flush();
		outTiff.close();

		ConverterManager converterManagerJpeg = new ConverterManager();
		File fileJpeg = new File("resources/file.jpg");
		byte[] fileConvertedJpeg = converterManagerJpeg
				.createFor(EFormat.JPEG)
				.setFile(fileJpeg)
				.validade()
				.convert();

		FileOutputStream outJpeg = new FileOutputStream(
				"converted/jpgConverted.pdf");
		outJpeg.write(fileConvertedJpeg);
		outJpeg.flush();
		outJpeg.close();
		
		ConverterManager converterManagerPng = new ConverterManager();
		File filePng = new File("resources/file.png");
		byte[] fileConvertedPng = converterManagerPng
				.createFor(EFormat.PNG)
				.setFile(filePng)
				.validade()
				.convert();

		FileOutputStream outPng = new FileOutputStream(
				"converted/pngConverted.pdf");
		outPng.write(fileConvertedPng);
		outPng.flush();
		outPng.close();

		ConverterManager converterManagerBmp = new ConverterManager();
		File fileBmpA = new File("resources/file1.bmp");
		byte[] fileConvertedBmpA = converterManagerBmp
				.createFor(EFormat.BMP)
				.setFile(fileBmpA)
				.validade()
				.convert();

		FileOutputStream outBmpA = new FileOutputStream(
				"converted/bmpConverted.pdf");
		outBmpA.write(fileConvertedBmpA);
		outBmpA.flush();
		outBmpA.close();
		
		configurations = new TxtImageConfiguration();
		configurations.setOrientation(EOrientation.LANDSCAPE);
		
		converterManagerBmp = new ConverterManager();
		File fileBmpL = new File("resources/file1.bmp");
		byte[] fileConvertedBmpL = converterManagerBmp
				.createFor(EFormat.BMP)
				.setFile(fileBmpL)
				.setConfigurations(configurations)
				.validade()
				.convert();

		FileOutputStream outBmpL = new FileOutputStream(
				"converted/bmpConvertedL.pdf");
		outBmpL.write(fileConvertedBmpL);
		outBmpL.flush();
		outBmpL.close();

		converterManagerBmp = new ConverterManager();
		File fileBmp = new File("resources/file2.bmp");
		byte[] fileConvertedBmp = converterManagerBmp
				.createFor(EFormat.BMP)
				.setFile(fileBmp)
				.validade()
				.convert();

		FileOutputStream outBmp = new FileOutputStream(
				"converted/tigerBmpConverted.pdf");
		outBmp.write(fileConvertedBmp);
		outBmp.flush();
		outBmp.close();

		ConverterManager converterManagerRtf = new ConverterManager();
		File fileRtf = new File("resources/file.rtf");
		byte[] fileConvertedRtf = converterManagerRtf
				.createFor(EFormat.RTF)
				.setFile(fileRtf)
				.validade()
				.convert();

		FileOutputStream outRtf = new FileOutputStream(
				"converted/rtfConverted.pdf");
		outRtf.write(fileConvertedRtf);
		outRtf.flush();
		outRtf.close();		

		ConverterManager converterManagerDoc = new ConverterManager();
		File fileDoc = new File("resources/file.doc");
		byte[] fileConvertedDoc = converterManagerDoc
				.createFor(EFormat.DOC)
				.setFile(fileDoc)
				.validade()
				.convert();

		FileOutputStream outDoc = new FileOutputStream(
				"converted/docConverted.pdf");
		outDoc.write(fileConvertedDoc);
		outDoc.flush();
		outDoc.close();		

		ConverterManager converterManagerDocx = new ConverterManager();
		File fileDocx = new File("resources/file.docx");
		byte[] fileConvertedDocx = converterManagerDocx
				.createFor(EFormat.DOCX)
				.setFile(fileDocx)
				.validade()
				.convert();

		FileOutputStream outDocx = new FileOutputStream(
				"converted/docxConverted.pdf");
		outDocx.write(fileConvertedDocx);
		outDocx.flush();
		outDocx.close();		
		
		ConverterManager converterManagerOdt = new ConverterManager();
		File fileOdt = new File("resources/file.odt");
		byte[] fileConvertedOdt = converterManagerOdt
				.createFor(EFormat.ODT)
				.setFile(fileOdt)
				.validade()
				.convert();

		FileOutputStream outOdt = new FileOutputStream(
				"converted/odtConverted.pdf");
		outOdt.write(fileConvertedOdt);
		outOdt.flush();
		outOdt.close();		
		
		ConverterManager converterManagerHtml = new ConverterManager();
		File fileHtml = new File("resources/file.html");
		byte[] fileConvertedHtml = converterManagerHtml
				.createFor(EFormat.HTML)
				.setFile(fileHtml)
				.validade()
				.convert();

		FileOutputStream outHtml = new FileOutputStream(
				"converted/htmlConverted.pdf");
		outHtml.write(fileConvertedHtml);
		outHtml.flush();
		outHtml.close();
	}
}

```
[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Customized-Configurations)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Supported-Formats)