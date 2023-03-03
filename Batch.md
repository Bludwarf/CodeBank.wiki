# Copy files by extension

```batch
REM author : http://stackoverflow.com/a/472701/1655155
ROBOCOPY "C:\Source" "C:\Destination" *.extension /E
```

# IF

```batch
REM Utiliser une variable définie dans un THEN
IF %div4% EQU 0 (
	SET /a div100=%annee% %% 100
	IF !div100! GTR 0 SET /a bissextile=1
)
```

# Copie la structure d'un dossier

````batch
REM Copie de la structure d'un dossier
XCopy "src" "dest" /T /E
```