# Documentação de Ataque de Força Bruta em FTP e Reutilização de Credenciais

> **Aviso:** Este documento registra testes realizados em ambiente controlado de laboratório com Kali Linux contra máquina alvo Metasploitable na rede local com fins exclusivamente educacionais e de conscientização em segurança defensiva.

---

## Sumário


1. [Reconhecimento e Enumeração](#reconhecimento-e-enumeração)
2. [Preparação das Wordlists](#preparação-das-wordlists)
3. [Exploração e Validação de Acesso](#exploração-e-validação-de-acesso)
4. [Vulnerabilidades e Riscos Identificados](#vulnerabilidades-e-riscos-identificados)
5. [Sugestões de Prevenção e Mitigação](#sugestões-de-prevenção-e-mitigação)

---


## Reconhecimento e Enumeração

### 1. Teste de Conectividade

Foi verificada a conectividade com o host alvo utilizando `ping`:

O alvo respondeu aos 3 pacotes enviados com `0%` de perda (`ttl=64`).

![Teste de conectividade ICMP com ping](Imagens/1.png)

### 2. Varredura de Portas e Serviços (Nmap)

Em seguida, foi executado o `nmap` nas portas `21,22,80,445,139`:


![Resultado da varredura Nmap](Imagens/2.png)

---

## Preparação das Wordlists

Foram criados dois arquivos de lista simples para o ataque de força bruta:

- **`users.txt`** contendo `user`, `msfadmin`, `admin` e `root`:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

![Criação da lista de usuários users.txt](Imagens/3.png)

- **`pass.txt`** contendo `123456`, `password`, `qwerty` e `msfadmin`:

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

![Criação da lista de senhas pass.txt](Imagens/4.png)

---

## Exploração e Validação de Acesso

### 1. Ataque de força bruta com Medusa

Foram testadas as combinações de `users.txt` e `pass.txt` contra o módulo `ftp`:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

O serviço não impôs bloqueio ou limitação de tentativas, permitindo a descoberta da credencial válida:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

![Execução do Medusa descobrindo credenciais válidas no FTP](Imagens/5.png)

### 2. Validação do Acesso FTP

As credenciais obtidas foram confirmadas com uma conexão manual via cliente `ftp`:

```bash
ftp 192.168.56.101
```

Após informar usuário e senha `msfadmin`, o servidor retornou `230 Login successful.`, concedendo acesso à sessão `ftp>`.

![Login bem-sucedido no servidor FTP](Imagens/6.png)

### 3. Utilizando as Credenciais no SMB

Para verificar se a mesma senha é possível executar o mesmo comando executado para o método FTP, porém trocando o método (-m) para smb. Como sabe-se que é o mesmo login e senha para todos os métodos, não foi executado o comando novamente.
Neste caso foi executado o comando `smbclient` listando os compartilhamentos (`-L`):

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

Com o usuário `msfadmin`, a autenticação foi aceita via **SMB1** no servidor `Samba 3.0.20-Debian`, expondo os compartilhamentos `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin` (`Home Directories`).

![Enumeração de compartilhamentos SMB com as mesmas credenciais](Imagens/7.png)

---

## Vulnerabilidades e Riscos Identificados

1. Credenciais fracas e padrão;
2. O servidor FTP permitiu múltiplas tentativas paralelas consecutivas sem bloqueio de IP ou atraso progressivo;
3. **Uso de FTP sem criptografia:** O protocolo FTP tradicional trafega usuário, senha e arquivos em texto claro, expondo credenciais a interceptação na rede (sniffing).
4. **Reutilização de credenciais entre serviços:** A mesma senha comprometida no FTP também concedeu acesso ao serviço SMB, ampliando a superfície de impacto.


---

## Sugestões de Prevenção e Mitigação

### 1. Política de Senhas e Gestão de Contas
- Substituir imediatamente senhas padrão e proibir senhas iguais ao nome de usuário ou presentes em listas comuns.
- Exigir senhas longas, complexas e únicas por serviço, utilizando gerenciadores de senhas ou autenticação baseada em chaves (quando aplicável).
- Desabilitar ou remover contas de teste/padrão em ambientes de produção.

### 2. Proteção contra Força Bruta
- Implementar ferramentas como **Fail2ban** para monitorar logs de autenticação e bloquear automaticamente IPs após determinado número de falhas consecutivas.
- Configurar limites de conexão e tentativas no próprio daemon FTP (ou firewall), além de adicionar atraso entre tentativas falhas.

### 3. Substituição do FTP por Protocolos Seguros
- Desativar o FTP em texto claro sempre que possível e migrar para **SFTP** (sobre SSH) ou **FTPS** (FTP sobre TLS).
- No caso de SFTP, priorizar autenticação por **chave pública SSH** e desabilitar login por senha e acesso direto do usuário `root`.

### 4. Segmentação de Credenciais e Princípio do Menor Privilégio
- Evitar o compartilhamento de contas locais entre múltiplos serviços (FTP, SMB, SSH).
- Restringir diretórios acessíveis (ex.: `chroot` no FTP/SFTP) e limitar permissões de leitura/escrita apenas ao estritamente necessário.

### 5. Atualização de Software e Hardening de Rede
- Manter serviços atualizados (evitando versões conhecidamente vulneráveis como `vsftpd 2.3.4` e `Samba 3.0.20`).
- Desativar protocolos obsoletos como **SMBv1** (`SMB1`), exigindo **SMBv2/SMBv3** com assinatura/criptografia habilitada.
- Utilizar regras de firewall para restringir o acesso às portas `21`, `139` e `445` apenas a endereços IP ou sub-redes autorizadas (ou via VPN).

### 6. Monitoramento e Detecção
- Centralizar e monitorar logs de autenticação (`/var/log/auth.log`, `/var/log/vsftpd.log`, logs do Samba) para detectar picos de falhas de login (`NT_STATUS_LOGON_FAILURE`, erros `530 Login incorrect`) em tempo real.

  ---
  ## Ataque 3: Força Bruta em Formulário Web (Medusa + DVWA)

### 3.1 Reconhecimento do Formulário Alvo

Antes de configurar a ferramenta de força bruta, foi inspecionado o tráfego de rede da página de login do DVWA (`http://192.168.56.101/dvwa/login.php`) pelo DevTools do navegador:

- **Método:** `POST` para `login.php`
- **Campos enviados:** `username`, `password`, `Login=Login`
- **Indicador de falha na resposta:** mensagem `Login failed`

![Inspeção do formulário de login do DVWA na aba Network](Imagens/Captura%20de%20tela%202026-11-10%20045637.png)

### 3.2 Ajustes e Execução do Medusa

Foram realizados testes incrementais com o **Medusa v2.3** utilizando listas de usuários (`users.txt`) e senhas (`pass.txt`) com 6 threads (`-t 6`):

1. **Tentativa com módulo `-M http`:** gerou avisos de método inválido (`Invalid method: PAGE`, `FORM`, `FAIL`) e **falsos positivos**, marcando todas as combinações como `[SUCCESS]`.
2. **Consulta ao módulo `-M web-form`:** verificação da sintaxe correta de parâmetros (`FORM`, `DENY-SIGNAL`, `FORM-DATA`).
3. **Ajuste de rota e parâmetros:** correção de erro `404` causado por prefixo incorreto na URL até o formato final com `-m "POST:/dvwa/login.php:username=user&password=pass:F=Login failed"`.

| Tentativa inicial (`-M http`) | Falsos positivos com `-M http` |
| :---: | :---: |
| ![Comando inicial medusa -M http](Imagens/Captura%20de%20tela%202026-11-10%20044451.png) | ![Saída com falsos positivos no módulo http](Imagens/Captura%20de%20tela%202026-11-10%20045849.png) |

| Documentação do módulo `web-form` | Erro 404 por caminho incorreto |
| :---: | :---: |
| ![Opções do módulo web-form do Medusa](Imagens/Captura%20de%20tela%202026-11-10%20050310.png) | ![Erro 404 no Medusa web-form](Imagens/Captura%20de%20tela%202026-11-10%20053314.png) |

Execução ajustada do `medusa` com o módulo `web-form` contra `192.168.56.101`:

![Execução ajustada do Medusa com módulo web-form](Imagens/Captura%20de%20tela%202026-11-10%20054629.png)

> **Observação técnica:** A análise das imagens também evidencia a importância de validar respostas do servidor (códigos HTTP, redirecionamentos `302` e mensagens de erro) para evitar falsos positivos durante testes automatizados.

### 3.3 Sugestões de Prevenção contra Força Bruta Web

- **Rate Limiting e Bloqueio Temporário:** limitar tentativas de login por IP e por conta (ex.: bloqueio progressivo/exponential backoff após 5 falhas consecutivas).
- **CAPTCHA / Desafios Anti-Bot:** exigir desafio (ex.: Turnstile/reCAPTCHA) após múltiplas tentativas malsucedidas.
- **Tokens Anti-CSRF no Login:** incluir tokens únicos por sessão/requisição no formulário de login, dificultando automações simples de requisição `POST`.
- **Política de Senhas Fortes e MFA:** proibir senhas comuns/vazadas (como `123456`, `password`, `qwerty`) e exigir autenticação multifator.
- **WAF (Web Application Firewall) e Fail2Ban:** detectar padrões de rajadas de `POST` em endpoints de autenticação e bloquear automaticamente IPs ofensores.
- **Mensagens de Erro Genéricas e Logging:** retornar respostas consistentes sem vazar se o usuário existe, registrando tentativas falhas em SIEM para alertas em tempo real.

---

## Boas Práticas Gerais de Defesa em Profundidade

- **Camada de Rede:** segmentação de VLANs, firewall restritivo e monitoramento de tráfego anômalo.
- **Camada de Host:** sistema operacional e pacotes atualizados, menor privilégio, EDR/antivírus ativo e backups offline testados periodicamente.
- **Camada de Aplicação:** proteção contra força bruta (`rate limit`, MFA, anti-CSRF), validação de entrada e gestão segura de segredos.
- **Camada Humana:** treinamento contínuo contra engenharia social, phishing e práticas inseguras de armazenamento de senhas.


