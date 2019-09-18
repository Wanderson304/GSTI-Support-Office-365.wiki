
**Scripts**

[Apagar arquivos temporários](https://purainfo.com.br/script-para-limpar-os-arquivos-temporarios-de-todos-os-usuarios/)<br>

@echo off  <br>
color 2 <br>
@echo ================================================================= <br>
@echo  Bat para apagar arquivos temporários temp, %temp% e prefetch <br>
@echo ================================================================= <br>
@echo                 Criado por: Wanderson Silva - Holandês <br>
@echo                 Analista de Suporte Técnico I <br>
@echo ================================================================= <br>
@echo Iniciando a limpeza, pressione qualquer tecla para continuar <br>
pause
 
IF EXIST c:\windows\temp\ del /f /s /q c:\windows\temp\ <br>
DEL /f /s /q %temp%\ <br>
@echo arquivos temporários da pasta temp apagados com sucesso<br>

IF EXIST c:\windows\%temp%\ del /f /s /q c:\windows\%temp%\ <br>
DEL /f /s /q %temp%\ <br>
@echo arquivos temporários da pasta  %temp% apagados com sucesso<br>

IF EXIST c:\windows\prefetch\ del /f /s /q c:\windows\prefetch\ <br>
DEL /f /s /q prefetch\ <br>
@echo arquivos temporários da pasta prefetch apagados com sucesso<br>

@echo Arquivos temporários apagados com sucesso !<br>
@echo Pressione qualquer tecla para sair do programa !<br>
PAUSE <br>
EXIST <br>

-- revisar a construção da .bat




