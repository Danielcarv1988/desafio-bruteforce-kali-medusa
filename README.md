# desafio-bruteforce-kali-medusa
Desafio: Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático do curso de cibersegurança da DIO. Simulação de ataques de força bruta em ambiente controlado, usando Kali Linux e Medusa contra uma máquina vulnerável (Metasploitable 2), com documentação dos testes e recomendações de mitigação.

Ambiente
Atacante: Kali Linux (VirtualBox)
Alvo: Metasploitable 2 (VirtualBox)
Rede: Host-only (isolada), IPs:
Kali: 192.168.56.103
Metasploitable 2: 192.168.56.102
Reconhecimento

Scan inicial com Nmap para identificar serviços expostos:

nmap -sV 192.168.56.102

Principais serviços encontrados: FTP (vsftpd 2.3.4), SSH, Telnet, SMTP, DNS, HTTP (Apache, DVWA), SMB (Samba), MySQL, PostgreSQL, VNC, entre outros.

Wordlists utilizadas

Arquivos de usuários e senhas criados para o teste (propositalmente pequenos, para demonstrar o processo):

usuarios.txt

msfadmin
admin
root
user

senhas.txt

123456
password
admin
toor
msfadmin
root
letmein
Cenário 1: Força bruta em FTP

Comando:

medusa -h 192.168.56.102 -U usuarios.txt -P senhas.txt -M ftp | tee resultado_ftp.txt

Resultado: credencial válida encontrada.

ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]

Evidência: images/ftp-success.png, resultado_ftp.txt

Observação: a senha msfadmin (igual ao usuário) foi quebrada em segundos com uma wordlist de apenas 7 senhas, mostrando o risco de credenciais padrão/fracas.

Cenário 2: Password spraying em SMB

Enumeração de usuários e compartilhamentos com enum4linux e smbclient:

enum4linux -a 192.168.56.102
smbclient -L 192.168.56.102 -N

A enumeração via RID cycling retornou as contas locais do sistema (SID S-1-5-21-1042354039-2475377354-766472396), entre elas: root, daemon, bin, sys, sync, games, man, lp, mail, news, uucp, nobody, além dos grupos padrão (Administrators, Domain Admins, Domain Users, Domain Guests).

O smbclient -L confirmou os compartilhamentos expostos: print$, tmp (com listagem liberada), opt, IPC$ e ADMIN$ (acesso negado via sessão nula).

Wordlist de usuários usada no spray (contas reais filtradas da enumeração, sem os grupos): admin, root, daemon, sys, sync, msfadmin, games, mysql (entre outras testadas).

Comando do ataque:

medusa -h 192.168.56.102 -U usuarios_smb.txt -P senhas.txt -M smbnt

Resultado: credencial válida encontrada.

ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]

Evidência: images/smb-enum-users.png, images/smb-shares.png, images/smb-success.png

Observação: a mesma credencial fraca (msfadmin:msfadmin) encontrada no FTP também é válida no SMB, com acesso administrativo ao compartilhamento ADMIN$ — evidência clara de reuso de senha fraca entre serviços diferentes, ampliando o impacto de uma única credencial comprometida.

Cenário 3: Força bruta em formulário web (DVWA) — tentativa parcial

Login no DVWA realizado com sucesso (admin/password) e nível de segurança ajustado para Low em "DVWA Security", na página http://192.168.56.102/dvwa/vulnerabilities/brute/.

Foi montado o comando de ataque com o módulo web-form do Medusa, usando o cookie de sessão (PHPSESSID) capturado via DevTools do navegador:

medusa -h 192.168.56.102 -U usuarios.txt -P senhas.txt -M web-form \
-m FORM:"/dvwa/vulnerabilities/brute/index.php?username=&password=&Login=Login" \
-m DENY-SIGNAL:"Username and/or password incorrect" \
-m COOKIE:"security=low; PHPSESSID=<valor capturado>"

Status: o ataque retornou um código de resposta HTTP 302 (redirecionamento) não tratado pela configuração usada, impedindo o Medusa de diferenciar sucesso de falha dentro do prazo de entrega. Próximo passo para retomar: adicionar o parâmetro -m FOLLOW-REDIRECTS:FALSE e/ou validar se o PHPSESSID não expirou entre a configuração do nível de segurança e a execução do ataque.

Evidência: images/dvwa-login.png, images/dvwa-cookie.png

Mitigações recomendadas
Trocar credenciais padrão (ex.: msfadmin:msfadmin) imediatamente após instalação.
Implementar bloqueio de conta após N tentativas falhas (rate limiting).
Usar autenticação multifator (MFA) sempre que possível.
Monitorar e alertar sobre múltiplas tentativas de login falhas (fail2ban, SIEM).
Desabilitar/restringir acesso a serviços desnecessários (ex.: SMB exposto à internet).
Aplicar políticas de senha forte e únicas por serviço.
Aprendizados
Credenciais padrão/fracas (msfadmin:msfadmin) são encontradas em segundos com wordlists pequenas — não é preciso uma wordlist gigante para expor o problema.
O reuso da mesma senha fraca em serviços diferentes (FTP e SMB) multiplica o impacto de um vazamento: comprometer um serviço dá acesso a vários.
A enumeração de usuários (RID cycling via enum4linux) antes do ataque é o que transforma um "chute" em um password spray direcionado, reduzindo tentativas desnecessárias e o risco de bloqueio de conta.
Nem todo ataque funciona de primeira: o cenário de força bruta em formulário web exige ajuste fino de parâmetros (cookies de sessão, tratamento de redirecionamentos HTTP), e documentar uma tentativa que não deu certo também tem valor — mostra o processo real de testes e ajustes de um teste de intrusão.
