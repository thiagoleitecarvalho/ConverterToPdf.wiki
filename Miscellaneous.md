# Miscellaneous

Some classes used internally in ConverterToPdf can help you to interact with the component. The following are some examples.

## FormatUtils

ConverterToPdf provides the `FormatUtils` class, which is useful for detecting mime types and file types. Use it whenever you need to find out the file type. If desired, the bytes may be passed instead of the file.

### Examples

* To detect the type, you can use `getType`

```java
FormatUtils.getType(new File("file.gif"));

Result: EFormat.GIF
```
* To Check if a file it's an image:

```java
FormatUtils.isImage(new File("file.doc"));

Result: false
```

* To check is a file it's an office file:

```java
FormatUtils.isOffice(new File("file.docx"));

Result: true
```

* To check is a file it's a TXT:

```java
FormatUtils.isTxt(new File("file.txt"));

Result: true
```

* To check is a file it's a HTML:

```java
FormatUtils.isHtml(new File("file.bmp"));

Result: false
```

* To check is a file it's a PDF:

```java
FormatUtils.isPdf(new File("file.pdf"));

Result: true
```

* To detect the mime type:

```java
FormatUtils.getMimeType(new File("file.png"));

Result: "image/png"
```


<!-- Colocar numero nas paginas, pegar quantidade de páginas do pdf gerado, Colocar marca d'agua, I18N. -->

[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Supported-Formats)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Versions-Notes)


