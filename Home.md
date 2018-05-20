# Tips

## Konverter til ny `<source>` fra gammel note.

`:%s/<note>Teksten følger.*p\. \([0-9]\+-[0-9]\+\).*note>/<source pages="\1"\/>/`


## Konverter tekst filer til xml (på Linux, ikke Mac):

`$ find fdirs/*/bio.txt | xargs sed -i '1i<?xml version="1.0" encoding="UTF-8"?>\n<bio>\n  <body>'`

`$ echo "\n  </body>\n</bio>\n" >> fdirs/*/bio.txt`

`$ rename 's/.txt/.xml/' fdirs/*/bio.txt`


