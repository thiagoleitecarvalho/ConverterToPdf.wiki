# FAQ

* [Why do you use so old version of iText?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Why-do-you-use-so-old-version-of-iText)

* [Why do you use JODConverter to converts the files to PDF?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Why-do-you-use-JODCOnverter-to-converts-the-files-to-PDF)

* [Which is the best version of Java to use with the ConverterToPdf?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Which-is-the-best-version-of-Java-to-use-with-the-ConverterToPdf)

* [Why can not I set the page size and orientation for OfficeConverter?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Why-can-not-I-set-the-page-size-and-orientation-for-OfficeConverter)

* [Sometimes converting PDFs is very processor intensive. What is going on?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Sometimes-converting-PDFs-is-very-processor-intensive-What-is-going-on)

* [Sometimes converting text office files generates pdfs with overlapping pages. What is going on?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Sometimes-converting-text-office-files-generates-pdfs-with-overlapping-pages-What-is-going-on)
<!--
* [Why is the byte conversion method from version 2.4.0 no longer available?](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Faq#Why-is-the-byte-conversion-method-from-version-240-no-longer-available)
-->
## Why do you use so old version of iText?

This is the latest version which is 100% free. It is currently covering all needs. If one day is not enough, an update will be made.

## Why do you use JODConverter to converts the files to PDF?

This was the best way I found to convert. Apache POI showed some problems with tables and images. Unfortunately, you need an office installed on the host machine.

## Which is the best version of Java to use with the ConverterToPdf?

It's was compiled in Java 8, but the oldest Java version compatible is Java 5.

## Why can not I set the page size and orientation for OfficeConverter?

Because these characteristics belong to the input file, in the case DOC, ODT, PPT, etc. Thus, the generated PDF can not change these characteristics without generating inexperienced results. Therefore, it is best not to allow such configurations.

## Sometimes converting PDFs is very processor intensive. What is going on?

It is an iText bug. When pdf does not have EOF configured correctly, iText 2.1.7 loops, which creates a heap space error or throws IOException. Unfortunately, this situation has no programmatic solution. But if it is possible to rebuild the file, these problems disappear.

## Sometimes converting text office files generates pdfs with overlapping pages. What is going on?

This is a source file configuration problem on doc, odt, etc. Generally the file has images, graphics, etc. that are not configured for the text to be around them. This makes the generated pdf inconsistent.
<!--
## Why is the byte conversion method from version 2.4.0 no longer available? 

When converters for XLS, XLSX, PPT, PPTX, ODS, ODP, SXW, SXC, SXI were added, Tika could not correctly detect the type of some of these files from their bytes. Therefore, for better operation, the method `from(byte[] bytes)` has been removed. If this problem is corrected one day, the method will return.
-->
[<<Back](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Miscellaneous)
[Index](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki)
[Next>>](https://github.com/thiagoleitecarvalho/ConverterToPdf/wiki/Versions-Notes)