## Tools

Following the tools which will also assist you during your journey

***

### Background Analyzer

This analyzer tries to guess content, and highlights its findings using individual colors:

![](images/Tool-BackgroundAnalyzer.png)

Coloring schema as of now:

* *Azure blue* indicates a value matching the file size was found. 
    This might assist in isolating file headers.

* *Beige* is used to mark string occurrences. 
    For now, only `VarString` supported (positive length: Ascii, negative length: Unicode)

* ... more to come in future