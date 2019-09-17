# Miscellaneous

Some classes used internally in ConverterToPdf can help you to interact with the component. The following are some examples.

## FormatUtils

ConverterToPdf provides the `FormatUtils` class, which is useful for detecting mime types and file types. Use it whenever you need to find out the file type.

### Examples

* To detect the type, you can use `getType`

```java
FormatUtils.getType(getSource("file.gif"));

Result: EFormat.GIF
```
* To Check if a file it's an image:

```java
FormatUtils.isImage(getSource("file.doc"));

Result: false
```

* To check is a file it's an office file:

```java
FormatUtils.isOffice(getSource("file.docx"));

Result: true
```

* To check is a file it's a TXT:

```java
FormatUtils.isTxt(getSource("file.txt"));

Result: true
```

* To check is a file it's a HTML:

```java
FormatUtils.isHtml(getSource("file.bmp"));

Result: false
```

* To check is a file it's a PDF:

```java
FormatUtils.isPdf(getSource("file.pdf"));

Result: true
```

* To detect the mime type:

```java
FormatUtils.getMimeType(getSource("file.png"));

Result: "image/png"
```


<!-- Colocar numero nas paginas, pegar quantidade de páginas do pdf gerado, Colocar marca d'agua, I18N. -->

[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Supported-Formats)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/FAQ)


