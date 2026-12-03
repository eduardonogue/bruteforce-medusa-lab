# Guia Técnico — Brute Force com Medusa (Kali + Metasploitable 2 + DVWA)

Projeto prático desenvolvido para o desafio da DIO: simular ataques de força bruta em ambiente controlado, utilizando Kali Linux e Medusa contra alvos intencionalmente vulneráveis (Metasploitable 2 e DVWA), documentando o processo e propondo mitigações.

## Visão geral

Objetivo: simular, em ambiente controlado e isolado (sem acesso à internet), três cenários de ataque de força bruta com o Medusa e documentar resultados e mitigações.

- **Alvo 1 (FTP)**: força bruta de usuário/senha contra o serviço FTP do Metasploitable 2 (vsftpd 2.3.4, propositalmente vulnerável).
- **Alvo 2 (Web/DVWA)**: automação de tentativas de login no formulário web do DVWA, nível de segurança baixo.
- **Alvo 3 (SMB)**: enumeração de usuários via `enum4linux`/`smbclient` seguida de password spraying no SMB com Medusa.

Todo o laboratório roda em uma rede host-only isolada, sem exposição à internet nem a outras redes.

## Ambiente

1. **VirtualBox**: instale duas VMs.
   - **Kali Linux** (máquina atacante) — imagem oficial em kali.org.
   - **Metasploitable 2** (alvo) — download oficial via SourceForge; usuário padrão `msfadmin` / senha `msfadmin`.
2. **Rede host-only**: em ambas as VMs, configure o adaptador de rede como *Host-only Adapter* (VirtualBox cria uma rede isolada, ex.: `192.168.56.0/24`). Isso impede qualquer acesso à internet pelas VMs e garante que os testes fiquem contidos no laboratório.
3. Ligue as duas VMs e anote os IPs (`ip a` no Kali, `ifconfig` no Metasploitable).
4. **DVWA**: já vem pré-instalado no Metasploitable 2 (acessível em `http://<IP_METASPLOITABLE>/dvwa/`); defina o nível de segurança como *low* em DVWA Security.
5. Teste a conectividade: `ping <IP_METASPLOITABLE>` a partir do Kali.

## Reconhecimento

Antes de atacar, mapeie os serviços abertos no alvo com o Nmap:

```bash
nmap -sV -p 21,22,139,445,80 <IP_METASPLOITABLE>
```

Isso confirma as portas de FTP (21), SMB (139/445) e HTTP/DVWA (80) que serão usadas nos próximos passos, além das versões dos serviços (útil para o relatório).

## Ataque 1 — Força bruta em FTP

1. Crie duas wordlists simples em arquivos `.txt`, uma de usuários e outra de senhas (veja `wordlists/users.txt` e `wordlists/passwords.txt` neste repositório).

2. Rode o Medusa contra o módulo FTP:

```bash
medusa -h <IP_METASPLOITABLE> -U wordlists/users.txt -P wordlists/passwords.txt -M ftp
```

- `-h`: host alvo
- `-U` / `-P`: arquivos de usuários/senhas
- `-M ftp`: módulo de ataque FTP

3. O Medusa imprime `ACCOUNT FOUND` para cada combinação válida (no Metasploitable 2, `msfadmin:msfadmin` deve funcionar). Salve a saída com `medusa ... | tee resultado_ftp.txt` para anexar como evidência.

## Ataque 2 — Formulário de login do DVWA

O módulo `web-form` do Medusa automatiza tentativas de POST no formulário de login.

1. Identifique os campos do formulário (inspecione o HTML da página de login do DVWA): normalmente `username`, `password` e `Login`.

2. Rode o Medusa:

```bash
medusa -h <IP_METASPLOITABLE> -U wordlists/users.txt -P wordlists/passwords.txt -M web-form \
  -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
  -T 10
```

- `FORM:"<caminho>:<parâmetros com ^USER^/^PASS^>:F=<texto que aparece no login que falhou>"`
- `F=` define a *failure string* — o Medusa compara a resposta HTTP com esse texto para saber se a tentativa falhou.
- Para formulários protegidos por cookie de sessão/CSRF, pode ser necessário capturar o cookie antes (`Cookie:` no parâmetro `FORM`) ou usar o Burp Suite para mapear a requisição exata.

3. Registre quantas tentativas foram feitas e o tempo total — isso ilustra o impacto de não haver limite de tentativas (rate limiting) no login.

## Ataque 3 — Enumeração e password spraying em SMB

**Passo 1 — Enumerar usuários válidos** (sem gastar tentativas de senha à toa):

```bash
enum4linux -U <IP_METASPLOITABLE>
# ou
smbclient -L //<IP_METASPLOITABLE>/ -N
```

Isso lista contas SMB existentes (no Metasploitable 2: contas como `msfadmin`, `user`, `postgres`, `service`, `libuser` costumam aparecer). Salve a lista em `wordlists/users_smb.txt`.

**Passo 2 — Password spraying com Medusa**: ao invés de testar muitas senhas por usuário (o que gera bloqueios), testa-se **uma ou poucas senhas comuns contra todos os usuários**, reduzindo o risco de lockout:

```bash
medusa -h <IP_METASPLOITABLE> -U wordlists/users_smb.txt -p "123456" -M smbnt
```

- `-p` (minúsculo): uma senha única aplicada a toda a lista de usuários (spraying), diferente de `-P` (lista de senhas, usada no ataque 1).
- `-M smbnt`: módulo SMB do Medusa.

Repita com outras senhas fracas comuns (`password`, `admin`, em branco) para simular um ciclo de spraying.

## Validação de acesso

Para cada credencial que o Medusa reportar como válida, confirme manualmente o acesso e registre print/log como evidência:

- **FTP**: `ftp <IP_METASPLOITABLE>` e autentique com a combinação encontrada.
- **DVWA**: faça login pelo navegador com o par usuário/senha encontrado e confirme que a sessão foi aberta (redirecionamento para `index.php`).
- **SMB**: `smbclient //<IP_METASPLOITABLE>/<share> -U <usuario>%<senha>` e liste os arquivos do compartilhamento.

Documente, para cada serviço: usuário/senha encontrados, horário do teste, número de tentativas até o sucesso e print da tela confirmando o acesso. Organize as capturas de tela na pasta `/images`.

## Mitigação

| Serviço | Vulnerabilidade explorada | Recomendação |
| --- | --- | --- |
| FTP | Credenciais fracas/padrão, sem bloqueio de tentativas | Desativar FTP sem TLS, trocar credenciais padrão, usar SFTP, limitar tentativas (fail2ban) e bloquear IP após N falhas |
| DVWA (Web) | Login sem rate limiting nem CAPTCHA | Implementar bloqueio progressivo de tentativas, CAPTCHA, autenticação multifator (MFA) e WAF |
| SMB | Contas enumeráveis e senhas fracas aceitas em spraying | Desativar enumeração anônima (RestrictAnonymous), política de senha forte, bloqueio de conta após tentativas, monitorar logs de autenticação |

Recomendações gerais: política de senhas fortes e únicas, MFA sempre que possível, monitoramento/alerta de múltiplas falhas de login (SIEM) e segmentação de rede para serviços críticos.

## Aviso

Este laboratório foi executado em ambiente isolado (rede host-only, sem acesso à internet), usando máquinas virtuais intencionalmente vulneráveis (Metasploitable 2, DVWA) criadas para fins educacionais. As técnicas aqui descritas não devem ser aplicadas contra sistemas sem autorização explícita.
