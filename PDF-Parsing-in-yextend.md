In yextend (as of version 1.5) if a PDF file is encountered (whether inside an archive or not) it is natively processed against a given Yara ruleset in 2 ways:

- the target PDF's binary data set
- the raw text (extracted out of the binary data set) from the target PDF

This is useful for those cases where one wants to scan a PDF for structural issues (i.e. embedded malware) at the same time as scanning the actual text inside of the same document (i.e. keyword search). Yextend performs both of these checks automatically.