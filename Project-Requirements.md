## Basic Command Line Interface

App name - cabfixer.

Typical use case.

$ cabfixer *.log

This would run read in all the files ending in ".log" and apply the transformations to produce files whose suffix has been changed to ".xcbr" (extended Cabrillo).

If it's run in a directory where the matching files are N6DE.log, NS6T.log, and W1AW.log. This would produce N6DE.xcbr, NS6T.xcbr, and W1AW.xcbr. If the directory already contained NS6T.xcbr, it would convert N6DE.log and then fail before overwriting NS6T.xcbr unless the command line -f/--force was specified.

When converting a single file, you can specify the output filename:
```
$ cabfixer --output NS6T.extended_cabrillo NS6T.log
```
This would write NS6T.extended_cabrillo assuming it doesn't already exist.

The --inplace command line flag would request overwriting the input file with the output file.

## High-Level Description of What To Transform

From a high level, a Cabrillo file (https://wwrof.org/cabrillo/) looks like this:
```
<HEADER>
<QSO_LINES>
<TRAILER>
```

QSO lines start with either "QSO:" or "X-QSO:" and typically end with an end of line \r\n or \n. At this point, we can consider the header as everything that proceeds the first QSO line, and the trailing is everything after the last QSO line. Normally, the trailer is just a single line with "END-OF-LOG:".

Eventually, we want to perform some transformations on the header to convert everything to a normal form.

The goal of the program is to figure out the table structure and where field breaks occur. The recommended approach is the one here: https://medium.com/dsmli/extracting-tables-from-plain-text-files-statistically-with-numpy-72c1363cf287
X-QSO: lines will need some kind of hack to work. Typicaly hams will simply insert "X-" in front of a QSO: line to "comment it out" for various reasons. This means that all the columns are shifted right by two.
Here is an example:
```
QSO: 3525 CW 2016-01-10 1507 G9XYZ 599 005 M9XSV 599 005
X-QSO: 7021 CW 2016-01-10 1508 G9XYZ 599 006 M8XTT 599 009
QSO: 7022 CW 2016-01-10 1509 G9XYZ 599 007 M7VXE 599 001
```
For purposes of finding the breaks between fields, the approach should ignore the first two characters of the "X-QSO:" line.

When writing the output, the default should be to left justify data in the field and pad with spaces on the right. The field width is the maximum width of that item in all the QSO lines. For example, if I was writing callsigns, it might look like this:
```
|N6T     |
|W6/VE1DC|
|N6DE    |
```
Once the field breaks have been determined, leading and trailing spaces should be removed before determining the maximum width.

Eventually the app should account for wrapped lines. Something like this:

```
QSO: 14250 PH 2014-10-04 1600 W1AW/6       0001 SCLA NS6T         1
     ALAM
QSO:  7233 PH 2014-10-04 1603 W1AW/6       0002 SCLA N6O          7
     CCOS
```
In later versions of cabfixer, it would be nice to have a first pass that would unwrap lines like this first.

For CQP, the canonical QSO line format is shown here: http://robot.cqp.org/cqp/qso_syntax.html  The last field is an optional integer indicating the transceiver number for a multi-transceiver entrant.

## Character Sets

Presumably, we should treat the input text as UTF-8. Technically speaking, Cabrillo is an ASCII format. In practices, the header content sometimes contains international characters in the name and address fields. For the QSO lines section, it should all be ASCII. Actually the only allowable characters are [a-zA-Z], [0-9], :, -, /, space, and newline.

If you detect pipe characters in the QSO line areas, it probably means that cabfixer has already been run on the file. In this case, it should probably cause the program to exit with an error message.