
**Scripts**

[Apagar arquivos temporários](https://purainfo.com.br/script-para-limpar-os-arquivos-temporarios-de-todos-os-usuarios/)<br>

@echo off 
color 2 
@echo ================================================================= 
@echo Bat para apagar arquivos temporários temp, %temp% e prefetch 
@echo ================================================================= 
@echo Criado por: Wanderson Silva - Holandês 
@echo Analista de Suporte Técnico I 
@echo ================================================================= 
@echo Iniciando a limpeza, pressione qualquer tecla para continuar 

@echo ================================================================= 
@echo ================================================================= 
pause

IF EXIST c:\windows\temp\ del /f /s /q c:\windows\temp\ 
DEL /f /s /q %temp%\ 
@echo Arquivos temporários da pasta temp apagados com sucesso!
@echo Pressione uma tecla para continuar.

@echo ================================================================= 
@echo ================================================================= 
PAUSE 

IF EXIST c:\windows%temp%\ del /f /s /q c:\windows%temp%\ 
DEL /f /s /q %temp%\ 
@echo Arquivos temporários da pasta %temp% apagados com sucesso!
@echo Pressione uma tecla para continuar.

@echo ================================================================= 
@echo ================================================================= 
PAUSE 

IF EXIST c:\windows\prefetch\ del /f /s /q c:\windows\prefetch\ 
DEL /f /s /q prefetch\ 
@echo Arquivos temporários da pasta prefetch apagados com sucesso!
@echo Pressione uma tecla para continuar.

@echo ================================================================= 
@echo ================================================================= 
PAUSE 

@echo Arquivos temporários apagados com sucesso !
@echo Pressione qualquer tecla para sair do programa !
PAUSE 
EXIST 
-- revisar a construção da .bat




