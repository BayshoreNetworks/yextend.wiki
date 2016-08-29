In yextend (as of version 1.5) if a PDF file is encountered (whether inside an archive or not) it is natively processed against a given Yara ruleset in 2 ways:

- the target PDF's binary data set
- the raw text (extracted out of the binary data set) from the target PDF

This is useful for those cases where one wants to scan a PDF for structural issues (i.e. embedded malware) at the same time as scanning the actual text inside of the same document (i.e. keyword search). Yextend performs both of these checks automatically.

Here is an example outlining some differences via an example ...

We will use 2 target files to explain the point here:

- lipsum.txt.pdf - a simple PDF with some text)
- lipsum.pdf.zip - a zip file that holds lipsum.pdf.tar.gz. Inside that gzipped tarball is lipsum.txt.pdf

For our example ruleset we will use 'lorem_pdf.yara', found in directory 'test_rulesets'. It has 2 very simple rules in it.

Note: we will ignore rule warnings here

# Case 1: Yara run against the zip file 'lipsum.pdf.zip'

    dre@debian:~/software/yextend$ yara -w -s test_rulesets/lorem_pdf.yara test_files/lipsum.pdf.zip 
    dre@debian:~/software/yextend$

As expected we got zero hits on that run.

# Case 2: Yara run against the pdf file 'lipsum.txt.pdf'

    dre@debian:~/software/yextend$ yara -w -s test_rulesets/lorem_pdf.yara test_files/lipsum.txt.pdf 
    invalid_trailer_structure test_files/lipsum.txt.pdf
    0x0:$magic: 25 50 44 46 
    dre@debian:~/software/yextend$

In this case we got a hit against the PDF data in native format but no hit against the actual text from the content inside the PDF.

 

