# Tips

Konverter tekst filer til xml (på Linux, ikke Mac):

`$ find fdirs/*/bio.txt | xargs sed -i '1i<?xml version="1.0" encoding="UTF-8"?>\n<bio>\n  <body>'`

`$ echo "\n  </body>\n</bio>\n" >> fdirs/*/bio.txt`

`$ rename 's/.txt/.xml/' fdirs/*/bio.txt`
