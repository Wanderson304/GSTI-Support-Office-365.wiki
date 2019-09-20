
**Scripts**

[Apagar arquivos temporários](https://purainfo.com.br/script-para-limpar-os-arquivos-temporarios-de-todos-os-usuarios/)<br>

Cole os script abaixo em um bloco de notas e salve com a extensão .bat <br>
Em seguida execute o arquivo com permissão de Administrador <br>

@echo off <br>
color 2  <br>
@echo. <br>
@echo          Bat para apagar arquivos temporarios do sistema. <br>
@echo. <br>
@echo ================================================================= <br>
@echo.       <br>     
@echo             Criado por: Wanderson Silva - Holandes <br>
@echo             Analista de Suporte Tecnico I         <br>
@echo.         <br>
@echo ================================================================= <br>
@echo. <br>
@echo Limpesa iniciada... <br>
PAUSE <br>

IF EXIST c:\windows\temp\ del /f /s /q c:\windows\temp\ <br>
DEL /f /s /q %temp%\ <br>
@echo. <br>
@echo.----------------------------------------------------------------- <br>
@echo Arquivos temporarios da pasta temp apagados com sucesso! <br>
@echo.----------------------------------------------------------------- <br>
@echo. <br>

PAUSE <br>
@echo. <br>
@echo. <br>

IF EXIST c:\windows\%temp%\ del /f /s /q c:\windows\%temp%\ <br>
DEL /f /s /q %temp%\ <br>
@echo. <br>
@echo.---------------------------------------------------------------- <br>
@echo Arquivos temporarios da pasta %temp% apagados com sucesso! <br>
@echo.---------------------------------------------------------------- <br>
@echo. <br>

PAUSE <br>
@echo.  <br>
@echo. <br>

IF EXIST c:\windows\prefetch\ del /f /s /q c:\windows\prefetch\ <br>
DEL /f /s /q prefetch\ <br>
@echo. <br>
@echo.--------------------------------------------------------------- <br>
@echo Arquivos temporarios da pasta prefetch apagados com sucesso! <br>
@echo.--------------------------------------------------------------- <br>
@echo. <br>

PAUSE <br>
@echo. <br>

@echo Arquivos temporarios apagados com sucesso ! <br>
PAUSE <br>
EXIST <br>
-- Revisar a construção da .bat <br> 
-- Sempre melhorar a .bat <br>




