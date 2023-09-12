A veces AFNI no quiere correr scripts por errores en la forma que escribimos en el archivo.

Para revisar por errores en el text, escribimos

```
file_tool -test -infile script
```

Si hay error, 

```
file 'script' ends with a backslash
```

los puede corregir con el siguiente comando

```
file_tool -show_bad_backslash -infile script -prefix FIXED.txt
```

Si no tiene errores saldra este resultado

```
FIXED.txt has 0 bad characters

FIXED.txt file type: UNIX
```
