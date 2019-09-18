
**Scripts**

[Apagar arquivos temporários](https://purainfo.com.br/script-para-limpar-os-arquivos-temporarios-de-todos-os-usuarios/)<br>

@echo off  <br>
color 2 <br>
@echo ================================================================= <br>
@echo                 Criado por: Wanderson Silva - Holandês <br>
@echo                 Analista de Suporte Técnico I <br>
@echo ================================================================= <br>
@echo Iniciando a limpeza, pressione qualquer tecla para continuar <br>
pause
 
IF EXIST c:\windows\temp\ del /f /s /q c:\windows\temp\ <br>
DEL /f /s /q %temp%\ <br>

IF EXIST c:\windows\prefetch\ del /f /s /q c:\windows\prefetch\ <br>
DEL /f /s /q prefetch\ <br>

IF EXIST “C:\Documents and Settings\” ( <br>
for /D %%x in (“C:\Documents and Settings\*”) do ( <br>
rmdir /s /q “%%x\Local Settings\Temporary Internet Files” <br>
mkdir “%%x\Local Settings\Temporary Internet Files” <br>
) <br>
) <br>
IF EXIST “C:\Documents and Settings\” ( <br>
for /D %%x in (“C:\Documents and Settings\*”) do ( <br>
rmdir /s /q “%%x\Local Settings\Temp” <br>
mkdir “%%x\Local Settings\Temp” <br>
) <br>
) <br>
IF EXIST “C:\Users\” ( <br>
for /D %%x in (“C:\Users\*”) do ( <br>
rmdir /s /q “%%x\AppData\Local\Temp” <br>
mkdir “%%x\AppData\Local\Temp” <br>
) <br>
) <br>
IF EXIST “C:\Users\” ( <br>
for /D %%x in (“C:\Users\*”) do ( <br>
rmdir /s /q “%%x\AppData\Local\Microsoft\Windows\Temporary Internet Files” <br>
mkdir “%%x\AppData\Local\Microsoft\Windows\Temporary Internet Files” <br>
) <br>
) <br>

@echo Arquivos temporários apagados com sucesso !<br>
@echo Pressione qualquer tecla para sair do programa !<br>
PAUSE <br>
EXIST <br>

-- revisar a construção da .bat




