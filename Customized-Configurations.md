Depending on the converter used, some settings are available. In addition, some settings are common for more than one converter. The currently available settings are:

## TxtConverter and Images Converters(GIF, BMP, PNG, JPEG, TIFF)

For this converters, you can set page size and/or page orientation. To do this, use the following codes:

```java
		TxtImageConfiguration configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A5);
		
		File fileTxt = new File("resources/file.txt");
		FileOutputStream fileOutTxt = new FileOutputStream(
				"converted/txtConverted.pdf");
		
		ConverterManager
			.createConverterFor(EFormat.TXT)
			.from(fileTxt)
			.to(fileOutTxt)
			.setConfigurations(configurations)
			.validade()
			.convert();

                TxtImageConfiguration  configurations = new TxtImageConfiguration();
		configurations.setOrientation(EOrientation.LANDSCAPE);
				
		File fileTiff = new File("resources/file.tif");
		byte[] bytesTiff = Files.readAllBytes(fileTiff.toPath());

		FileOutputStream fileOutTiff = new FileOutputStream(
				"converted/tiffConverted.pdf");

		ConverterManager
			.createConverterFor(EFormat.TIFF)
			.from(bytesTiff)
			.to(fileOutTiff)
			.setConfigurations(configurations)
			.validade()
			.convert();
```


[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Requirements)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Examples-of-Use)