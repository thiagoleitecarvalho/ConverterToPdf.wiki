# Architecture

ConverterToPdf has a simple architecture. It's a layer on some third-party components. The next image shows this.

Image

Basically, it has a engine that receives files that will be processed by converters. These converters communicate with the iText, JTidy, Flyinf Saucer and JODConverter libraries. Thus, bytes representing PDF files are returned. 

For this engine to work, the following classes are available. These are the main classes, but there are still others that support them.

Image Model

# Configuration

To start using ConverterToPdf you need to configure your pom.xml to import the jar. To do this, copy and paste the following code:

```xml
<!--ConverterToPdf-->
<dependency>
  <groupId></groupId>
  <artifactId></artifactId>
  <version></version>
</dependency>
```

After that, take a look at the additional dependencies that you must import.

# How to use?

ConverterToPdf is a fluent API, so some steps must be followed to use it properly. 

1. Create the manager;
2. Configure your format;
3. Set the origin, by bytes or by file;
4. Add the customized configurations, if you want;
5. Validate the datas;
6. Convert.

## First example

Thus, you are ready to create the code to make conversions. The next code is a simple example to convert a txt file to PDF.

```java
//Java code here
```
## Customized configurations

If you want, it's possible to set a few configurations, to each kind of file. By example, it's possible to set the page size and orientation for txt. The next code, show this.

```java
//Java code here
```
To see the customized configurations currently available, click [here](#)

<!--
## Dynamically getting the ConverterManager

If you need it, you can get the ConverterManager dynamically. To do this, use the following code:


```java
//Java code here
```
-->
## Other types

To see more examples, access [Examples of Use](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Examples-of-Use).

[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Requirements)