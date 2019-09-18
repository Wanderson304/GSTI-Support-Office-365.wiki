
**Scripts**

[Apagar arquivos temporários](https://purainfo.com.br/script-para-limpar-os-arquivos-temporarios-de-todos-os-usuarios/)<br>

Cole os script abaixo em um bloco de notas e salve com a extensão .bat <br>

@echo off  <br>
color 2  <br>
@echo ================================================================= <br>
@echo Bat para apagar arquivos temporários temp, %temp% e prefetch <br>
@echo =================================================================  <br>
@echo Criado por: Wanderson Silva - Holandês  <br>
@echo Analista de Suporte Técnico I <br>
@echo =================================================================  <br>
@echo Iniciando a limpeza, pressione qualquer tecla para continuar  <br>

PAUSE <br>
@echo ================================================================= <br>
@echo ================================================================= <br>


IF EXIST c:\windows\temp\ del /f /s /q c:\windows\temp\  <br>
DEL /f /s /q %temp%\ <br>
@echo Arquivos temporários da pasta temp apagados com sucesso! <br>
@echo Pressione uma tecla para continuar. <br>

PAUSE <br>
@echo =================================================================  <br>
@echo =================================================================  <br>
 

IF EXIST c:\windows%temp%\ del /f /s /q c:\windows%temp%\ <br>
DEL /f /s /q %temp%\ <br>
@echo Arquivos temporários da pasta %temp% apagados com sucesso! <br>
@echo Pressione uma tecla para continuar. <br>

PAUSE <br>
@echo ================================================================= <br>
@echo ================================================================= <br>


IF EXIST c:\windows\prefetch\ del /f /s /q c:\windows\prefetch\ <br>
DEL /f /s /q prefetch\ <br>
@echo Arquivos temporários da pasta prefetch apagados com sucesso! <br>
@echo Pressione uma tecla para continuar. <br>

PAUSE <br>
@echo ================================================================= <br>
@echo =================================================================  <br>


@echo Arquivos temporários apagados com sucesso ! <br>
@echo Pressione qualquer tecla para sair do programa ! <br>
PAUSE <br>
EXIST <br>

-- Revisar a construção da .bat <br>
-- Sempre melhorar a .bat <br>




