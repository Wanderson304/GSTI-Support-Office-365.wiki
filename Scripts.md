
**Scripts**

[Apagar arquivos temporários](https://purainfo.com.br/script-para-limpar-os-arquivos-temporarios-de-todos-os-usuarios/)<br>

Cole os script abaixo em um bloco de notas e salve com a extensão .bat <br>
Em seguida execute o arquivo com permissão de Administrador <br>

@echo off
color 2 
@echo.
@echo          Bat para apagar arquivos temporarios do sistema.
@echo.
@echo =================================================================
@echo.            
@echo             Criado por: Wanderson Silva - Holandes
@echo             Analista de Suporte Tecnico I         
@echo.         
@echo =================================================================
@echo.
@echo Limpesa iniciada...
PAUSE

IF EXIST c:\windows\temp\ del /f /s /q c:\windows\temp\
DEL /f /s /q %temp%\
@echo.
@echo.-----------------------------------------------------------------
@echo Arquivos temporarios da pasta temp apagados com sucesso!
@echo.-----------------------------------------------------------------
@echo.

PAUSE
@echo.
@echo.

IF EXIST c:\windows\%temp%\ del /f /s /q c:\windows\%temp%\
DEL /f /s /q %temp%\
@echo.
@echo.----------------------------------------------------------------
@echo Arquivos temporarios da pasta %temp% apagados com sucesso!
@echo.----------------------------------------------------------------
@echo.

PAUSE
@echo. 
@echo.

IF EXIST c:\windows\prefetch\ del /f /s /q c:\windows\prefetch\
DEL /f /s /q prefetch\
@echo.
@echo.---------------------------------------------------------------
@echo Arquivos temporarios da pasta prefetch apagados com sucesso!
@echo.---------------------------------------------------------------
@echo.

PAUSE
@echo. 

@echo Arquivos temporarios apagados com sucesso !
PAUSE
EXIST
-- Revisar a construção da .bat <br>
-- Sempre melhorar a .bat <br>




