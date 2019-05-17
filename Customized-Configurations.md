Depending on the converter used, some settings are available. In addition, some settings are common for more than one converter. The currently available settings are:

## TxtConverter and Images Converters(GIF, BMP, PNG, JPEG, TIFF)

For this converters, you can set page size and/or page orientation. To do this, use the following codes:

```java
		TxtImageConfiguration configurations = new TxtImageConfiguration();
		configurations.setPageSize(EPageSize.A5);
		
		ConverterManager converterManagerTxt = new ConverterManager();
		byte[] fileConvertedTxt = converterManagerTxt
				.createFor(EFormat.TXT)
				.setFile(bytesTxt)
				.setConfigurations(configurations)
				.validade()
				.convert();

                TxtImageConfiguration  configurations = new TxtImageConfiguration();
		configurations.setOrientation(EOrientation.LANDSCAPE);
				
		ConverterManager converterManagerTiff = new ConverterManager();		
		File fileTiff = new File("resources/file.tif");
		byte[] bytesTiff = Files.readAllBytes(fileTiff.toPath());
		
		byte[] fileConvertedTiff = converterManagerTiff
				.createFor(EFormat.TIFF)
				.setFile(bytesTiff)
				.setConfigurations(configurations)
				.validade()
				.convert();
```


[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Requirements)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Examples-of-Use)