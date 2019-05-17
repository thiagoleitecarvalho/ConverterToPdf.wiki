# Architecture

ConverterToPdf has a simple architecture. It's a layer on some third-party components. The next image shows this.

<img src="https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/images/architecture.jpg">

Basically, it has a engine that receives files that will be processed by converters. These converters communicate with the iText, JTidy, Flyinf Saucer and JODConverter libraries. Thus, bytes representing PDF files are returned. 

For this engine to work, the following classes are available. These are the main classes, but there are still others that support them.

<img src="https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/images/ClassDiagram.png" width="900" height="510">

# Configuration

To start using ConverterToPdf you need to configure your pom.xml to import the jar. To do this, copy and paste the following code:

```xml
<!--ConverterToPdf-->
<dependency>
    <groupId>com.github.thiagoleitecarvalho</groupId>
    <artifactId>convertertopdf</artifactId>
    <version>1.0.0</version>
</dependency>
```

After that, take a look at the additional dependencies that you must import.

# How to use?

ConverterToPdf is a fluent API, so some steps must be followed to use it properly. 

1. Create the manager;
2. Configure your format, by a String or by EFormat enum;
3. Set the origin, by bytes or by file;
4. Add the optional customized configurations, if you want;
5. Validate the datas;
6. Convert.

## First example

Thus, you are ready to create the code to make conversions. The next code is a simple example to convert a txt file to PDF.

```java
		ConverterManager converterManagerTxt = new ConverterManager();
		File fileTxt = new File("resources/file.txt");
		byte[] fileConvertedTxt = converterManagerTxt
				.createFor(EFormat.TXT)
				.setFile(fileTxt)
				.validade()
				.convert();
```
## Customized configurations

If you want, it's possible to set a few configurations, to each kind of file. To see the customized configurations currently available, click [here](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/customized-configurations)

## Other types

To see more examples, access [Examples of Use](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Examples-of-Use).

[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Requirements)