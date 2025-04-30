
**Solução de Problemas**

[Solução de problemas de administração do Office 365](https://docs.microsoft.com/pt-br/office365/troubleshoot/o365-admin-welcome) <br>
[Solução de Problemas de Produtos do Office](https://docs.microsoft.com/pt-br/office/troubleshoot/client) <br>
[Solução de problemas para administradores e profissionais de TI](https://docs.microsoft.com/pt-br/microsoftteams/troubleshoot/) <br>
[Base de conhecimento Easy365](https://www.easy365manager.com/docs-category/how-to/) <br>

[Desbloquear usuário bloqueado por limite de conta ou suspeito](https://security.microsoft.com/restrictedentities?) - [[Precisa logar como administrador]]<br>

Dell Bacup Data Safe (Programa de restauaração para Windows 7)
http://pt.community.dell.com/support-forums/software/f/37/t/30518

Del Backup End Recovery (Programa de restauaração para Windows 8 - 10)
http://pt.community.dell.com/support-forums/software/f/78/t/30749

**Erro: Office em modo Demonstração (DEMO) ou em Visualizador **<br>

1. Pressione as teclas Windows+Q e digite CMD; <br>
2. Clique com o botão direito do Mouse sobre CMD e escolha Executar como Administrador; <br>
3. Cole os comandos abaixo e pressione Enter:  <br>

REG ADD “HKCU\Software\Microsoft\Office\16.0\Common\Licensing” /V RetailDemo /T REG_DWORD /D 0 /F [Pressione Enter] <br>


