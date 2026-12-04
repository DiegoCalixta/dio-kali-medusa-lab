# dio-kali-medusa-lab

# Ataques de Força Bruta em Ambiente Controlado (Kali Linux + Metasploitable2)

Simulação de ataques de força bruta em laboratório isolado, usando Kali Linux contra o Metasploitable2 e sua aplicação web DVWA, com documentação dos testes e recomendações de mitigação.

## Ambiente

- Atacante: Kali Linux (VirtualBox)
- Alvo: Metasploitable2, IP `192.168.56.101`
- Rede: host-only (isolada da internet)

Reconhecimento com Nmap confirmou os serviços-alvo:

```
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

### 1. Força bruta em FTP (Medusa)

```
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Credencial encontrada: `msfadmin:msfadmin`, validada com login manual via `ftp`.

### 2. Login do DVWA: Medusa falhou, Hydra resolveu

O comando de Medusa usado inicialmente (`-M http` com `-m PAGE`/`-m FORM`/`-m FAIL`) não é compatível com formulários web — esse módulo serve só para autenticação básica do navegador. O Medusa ignorou os parâmetros, fez requisições simples na raiz do site (`/`) e, como o servidor sempre respondeu `200 OK`, marcou **todas** as combinações como `[SUCCESS]`. Ou seja, deu um falso positivo: nenhuma senha foi realmente testada no login.

A solução foi trocar para o Hydra, com o módulo certo para formulário web (`http-post-form`), que envia os dados via POST e filtra pela mensagem de erro real do DVWA:

```
hydra -L users.txt -P pass.txt 192.168.56.101 http-post-form \
  "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
```

Credencial encontrada: `admin:password`, validada com login na aplicação.

### 3. Enumeração e password spraying em SMB

Enumeração de usuários com `enum4linux` — o servidor aceitou sessão nula e expôs várias contas locais.

```
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

Credencial encontrada: `msfadmin:msfadmin`, com acesso ao compartilhamento `ADMIN$`, validada com `smbclient -L`.

## Recomendações de mitigação

- Eliminar contas e senhas padrão e aplicar política de senha forte.
- Bloquear conta após tentativas falhas (lockout / fail2ban).
- Rate limiting e CAPTCHA em formulários de login web.
- Desabilitar sessão nula e restringir enumeração no SMB.
- Não expor FTP e SMB à internet — restringir por firewall/VPN.
- Monitorar tentativas de login repetidas (logs de autenticação).

## Estrutura do repositório

```
├── README.md
├── wordlists/
│   ├── medusabf/        # wordlists do ataque FTP
│   ├── smb/             # wordlists do password spraying SMB
│   └── enum4_output.txt # saída da enumeração SMB
└── images/
    ├── lab_bruteforce/
    ├── dvwa/
    └── password_spraying/
```

## Aviso

Projeto feito em ambiente de laboratório isolado, com máquinas vulneráveis para fins educacionais. Não aplicar essas técnicas contra sistemas sem autorização.
