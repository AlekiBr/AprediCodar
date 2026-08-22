# 🔐 Guia de Segurança - AprendiCodar

Documento de práticas de segurança e conformidade para o projeto AprendiCodar.

---

## 📋 Sumário
1. [Informações de Contato](#informações-de-contato)
2. [Vulnerabilidades de Segurança](#vulnerabilidades-de-segurança)
3. [Práticas de Desenvolvimento Seguro](#práticas-de-desenvolvimento-seguro)
4. [Conformidade LGPD](#conformidade-lgpd)
5. [Criptografia e Chaves](#criptografia-e-chaves)
6. [Autenticação e Autorização](#autenticação-e-autorização)
7. [Variáveis de Ambiente](#variáveis-de-ambiente)
8. [Deployment Seguro](#deployment-seguro)

---

## 🔴 Informações de Contato

**Para reportar vulnerabilidades de segurança:**

📧 **Email:** security@aprendicodar.com.br  
🔗 **PGP Key:** [Link para chave pública]  
⏱️ **Response Time:** 24-48 horas

**NÃO** abra issues públicas para vulnerabilidades. Envie por email privadamente.

---

## 🚨 Vulnerabilidades de Segurança

### ❌ NUNCA Fazer

```javascript
// ❌ NUNCA: Hardcoded bypass de autenticação
const isDevBypass = process.env.AUTH_BYPASS === "true";
if (isDevBypass) { return next(); }

// ❌ NUNCA: Senhas em código
const password = "admin123";
process.env.DB_PASSWORD = "senha_secreta";

// ❌ NUNCA: Commitar .env
// git add .env  ← NUNCA FAÇA ISSO!

// ❌ NUNCA: Console.log de dados sensíveis
console.log('User token:', token);
console.log('Credit card:', creditCard);

// ❌ NUNCA: Validação de lado do cliente apenas
if (req.body.isAdmin) { ... }  // Verificar no backend!

// ❌ NUNCA: SQL sem prepared statements
const query = `SELECT * FROM users WHERE id = ${id}`;  // SQL injection!

// ❌ NUNCA: Confiar em headers do cliente
const userId = req.headers['user-id'];  // Use JWT instead!
```

### ✅ SIM Fazer

```javascript
// ✅ SIM: Usar variáveis de ambiente protegidas
const secret = process.env.JWT_SECRET;

// ✅ SIM: Hash de senhas com bcrypt
const hashedPassword = await bcrypt.hash(password, 10);

// ✅ SIM: JWT para autenticação
const token = jwt.sign({ id, role }, process.env.JWT_SECRET);

// ✅ SIM: Validação no backend
if (req.usuario.role !== 'admin') {
  return res.status(403).json({ erro: 'Sem permissão' });
}

// ✅ SIM: Prepared statements para queries
const [rows] = await connection.execute(
  'SELECT * FROM usuarios WHERE id = ?',
  [id]
);

// ✅ SIM: HTTPS em produção
app.use((req, res, next) => {
  if (process.env.NODE_ENV === 'production' && !req.secure) {
    return res.redirect(301, `https://${req.host}${req.url}`);
  }
  next();
});
```

---

## 🛡️ Práticas de Desenvolvimento Seguro

### 1. Autenticação

✅ **JWT com expiração:**
```javascript
const token = jwt.sign(
  { id: usuario.id, role: usuario.tipo_usuario },
  process.env.JWT_SECRET,
  { expiresIn: '7d' }
);
```

✅ **Validar token em cada request:**
```javascript
const autenticarToken = (req, res, next) => {
  const token = req.headers['authorization']?.split(' ')[1];
  if (!token) return res.status(401).json({ erro: 'Token obrigatório' });
  
  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) return res.status(403).json({ erro: 'Token inválido' });
    req.usuario = user;
    next();
  });
};
```

### 2. Autorização baseada em Roles

```javascript
const autorizarRoles = (...rolesPermitidos) => {
  return (req, res, next) => {
    if (!rolesPermitidos.includes(req.usuario.role)) {
      return res.status(403).json({ erro: 'Sem permissão' });
    }
    next();
  };
};

// Uso:
router.delete('/usuarios/:id', 
  autenticarToken, 
  autorizarRoles('admin'),
  deleteUser
);
```

### 3. Criptografia de Dados Sensíveis

✅ **Senhas:**
```javascript
const bcrypt = require('bcrypt');

// Ao registrar
const hashedPassword = await bcrypt.hash(password, 10);

// Ao fazer login
const validPassword = await bcrypt.compare(password, usuario.senha);
```

✅ **Dados em repouso:**
```javascript
const crypto = require('crypto');

function encrypt(text, key) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  let encrypted = cipher.update(text);
  encrypted = Buffer.concat([encrypted, cipher.final()]);
  const tag = cipher.getAuthTag();
  return iv.toString('hex') + ':' + encrypted.toString('hex') + ':' + tag.toString('hex');
}
```

### 4. Validação de Input

```javascript
// ✅ SIM: Validar SEMPRE no backend
const { email, senha } = req.body;

if (!email || !email.includes('@')) {
  return res.status(400).json({ erro: 'Email inválido' });
}

if (!senha || senha.length < 6) {
  return res.status(400).json({ erro: 'Senha deve ter mínimo 6 caracteres' });
}

// Sanitizar strings
const email = req.body.email.trim().toLowerCase();
```

### 5. Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 5,  // máximo 5 tentativas
  message: 'Muitas tentativas de login. Tente novamente em 15 minutos.'
});

router.post('/login', loginLimiter, loginController);
```

### 6. CORS

```javascript
const cors = require('cors');

const corsOptions = {
  origin: process.env.ALLOWED_ORIGINS?.split(',') || '*',
  credentials: true,
  optionsSuccessStatus: 200
};

app.use(cors(corsOptions));
```

---

## 📜 Conformidade LGPD

### Artigos Implementados

| Artigo | Descrição | Status |
|--------|-----------|--------|
| Art. 7º | Base Legal | ✅ Implementado |
| Art. 8º | Consentimento | ✅ Implementado |
| Art. 12º | Transparência | ✅ Implementado |
| Art. 16º | Retificação | ✅ Implementado |
| Art. 17º | Esquecimento | ✅ Implementado |
| Art. 18º | Acesso | ✅ Implementado |
| Art. 19º | Portabilidade | ✅ Implementado |

### Direitos do Usuário

**Acesso (Art. 18):**
```javascript
GET /usuario/privacidade/meus-dados
// Retorna todos os dados pessoais do usuário
```

**Retificação (Art. 16):**
```javascript
PUT /usuario/privacidade/atualizar-dados
// Permite corrigir dados pessoais
```

**Esquecimento (Art. 17):**
```javascript
POST /usuario/privacidade/solicitar-delecao
// Solicita deleção permanente de conta
```

**Portabilidade (Art. 19):**
```javascript
POST /usuario/privacidade/exportar-dados
// Exporta dados em JSON/CSV
```

---

## 🔑 Criptografia e Chaves

### Geração de Chaves Seguras

**JWT_SECRET (32+ caracteres):**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**ENCRYPTION_KEY (32 caracteres para AES-256):**
```bash
openssl rand -hex 16
# Resultado: 32 caracteres em hex
```

### Armazenamento de Chaves

❌ **Nunca:**
- Commitar no git
- Armazenar em código
- Compartilhar em email
- Logar em arquivos

✅ **Sim:**
- Usar variáveis de ambiente
- Armazenar em key management service (AWS Secrets Manager, Hashicorp Vault)
- Usar .env file local (não commitado)
- Rotacionar regularmente

### Rotação de Chaves

```javascript
// Ao rotacionar JWT_SECRET, manter chave antiga por um tempo
const JWT_CURRENT = process.env.JWT_SECRET;
const JWT_PREVIOUS = process.env.JWT_SECRET_OLD;

jwt.verify(token, JWT_CURRENT, (err, user) => {
  if (err && JWT_PREVIOUS) {
    jwt.verify(token, JWT_PREVIOUS, (err2, user2) => {
      if (err2) return res.status(403).json({ erro: 'Token inválido' });
      req.usuario = user2;
      next();
    });
  }
});
```

---

## 🔐 Autenticação e Autorização

### Fluxo de Login Seguro

```javascript
router.post('/auth/login', async (req, res) => {
  const { email, senha } = req.body;
  
  // 1. Validar input
  if (!email || !senha) {
    return res.status(400).json({ erro: 'Email e senha obrigatórios' });
  }
  
  // 2. Buscar usuário
  const usuario = await Usuario.findOne({ email });
  if (!usuario) {
    // Não revelar se email existe (timing attack prevention)
    return res.status(401).json({ erro: 'Credenciais inválidas' });
  }
  
  // 3. Verificar senha
  const senhaValida = await bcrypt.compare(senha, usuario.senha);
  if (!senhaValida) {
    return res.status(401).json({ erro: 'Credenciais inválidas' });
  }
  
  // 4. Gerar token
  const token = jwt.sign(
    { 
      id: usuario.id, 
      role: usuario.tipo_usuario 
    },
    process.env.JWT_SECRET,
    { expiresIn: '7d' }
  );
  
  // 5. Registrar auditoria
  await AuditLog.create({
    usuarioId: usuario.id,
    acao: 'LOGIN_SUCESSO',
    ipAddress: req.ip,
    userAgent: req.get('user-agent')
  });
  
  res.json({ token, usuario });
});
```

### Proteção de Endpoints Admin

```javascript
router.delete(
  '/usuarios/:id',
  autenticarToken,
  autorizarRoles('admin'),
  deleteUser
);

// Ou mais granular:
router.patch('/usuarios/:id/role',
  autenticarToken,
  (req, res, next) => {
    if (req.usuario.role !== 'admin' && req.usuario.role !== 'super_admin') {
      return res.status(403).json({ erro: 'Sem permissão' });
    }
    next();
  },
  updateUserRole
);
```

---

## 🌐 Variáveis de Ambiente

### Template Seguro

```env
# Nunca deixe valores reais aqui!
# Use .env.example (commitado) com valores dummy
# Use .env local (não commitado) com valores reais

NODE_ENV=production
JWT_SECRET=substitua_com_chave_segura_de_32_caracteres
ENCRYPTION_KEY=substitua_com_chave_aes256_de_32_chars
DB_PASSWORD=substitua_com_senha_forte
EMAIL_PASSWORD=substitua_com_senha_app
```

### Validação de Variáveis

```javascript
const requiredEnvVars = [
  'NODE_ENV',
  'JWT_SECRET',
  'DB_HOST',
  'DB_USER',
  'DB_PASSWORD',
  'DB_NAME'
];

const missing = requiredEnvVars.filter(v => !process.env[v]);

if (missing.length > 0) {
  console.error(`❌ Variáveis de ambiente faltando: ${missing.join(', ')}`);
  process.exit(1);
}
```

---

## 🚀 Deployment Seguro

### Pre-Deploy Checklist

- [ ] ✅ Remover `console.log` de dados sensíveis
- [ ] ✅ Atualizar todas as dependências: `npm audit fix`
- [ ] ✅ Executar testes: `npm test`
- [ ] ✅ ESLint sem erros: `npm run lint`
- [ ] ✅ Variáveis de ambiente configuradas
- [ ] ✅ HTTPS/TLS habilitado
- [ ] ✅ Banco de dados backed up
- [ ] ✅ Monitoramento ativo
- [ ] ✅ Logs centralizados

### Configuração HTTPS

```javascript
const https = require('https');
const fs = require('fs');

if (process.env.NODE_ENV === 'production') {
  const options = {
    key: fs.readFileSync('certs/private-key.pem'),
    cert: fs.readFileSync('certs/certificate.pem')
  };
  https.createServer(options, app).listen(443);
} else {
  app.listen(3000);
}
```

### Headers de Segurança

```javascript
const helmet = require('helmet');
app.use(helmet()); // Adicionar proteções automáticas

// Ou manual:
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  next();
});
```

---

## 📊 Monitoramento e Auditoria

```javascript
// Registrar todas as ações sensíveis
const auditLog = async (usuarioId, acao, descricao, req) => {
  await AuditLog.create({
    usuarioId,
    acao,
    descricao,
    ipAddress: req.ip,
    userAgent: req.get('user-agent'),
    timestamp: new Date()
  });
};

// Usar em endpoints críticos
router.delete('/usuarios/:id', async (req, res) => {
  await auditLog(req.usuario.id, 'DELETE_USER', `Deletou usuário ${id}`, req);
  // ...
});
```

---

## 🆘 Resposta a Incidentes

### Se Descobrir Uma Vulnerabilidade

1. **Não publique** em issues públicas
2. **Reporte** via email security@aprendicodar.com.br
3. **Inclua:**
   - Descrição da vulnerabilidade
   - Passos para reproduzir
   - Possível impacto
   - Sugestão de fix (se tiver)

### Se Descobrir Uma Violação

1. **Assess** - Qual é o dano?
2. **Contain** - Pare o ataque imediatamente
3. **Notify** - Avise usuários afetados em 24h
4. **Fix** - Remediar a vulnerabilidade
5. **Review** - Aprender e melhorar

---

## 🧪 Análise de Vulnerabilidades (npm audit)

### Como Executar

```bash
# Verificar vulnerabilidades (nível moderado ou superior)
npm run audit

# Corrigir automaticamente vulnerabilidades seguras
npm run audit:fix

# Verificação completa com mensagem de status
npm run security:check

# Auditoria detalhada (mostra cada vulnerabilidade)
npm audit --json
```

### Como Interpretar os Resultados

| Severidade | Ação Recomendada |
|-----------|------------------|
| **Critical** | Corrigir **imediatamente** — risco de exploit ativo |
| **High** | Corrigir em até **24 horas** — risco elevado |
| **Moderate** | Corrigir na próxima sprint — risco controlável |
| **Low** | Avaliar e agendar correção futura |

### Frequência Recomendada

- **Desenvolvimento:** Execute `npm audit` antes de cada commit
- **CI/CD:** Incluir no pipeline (já configurado em `ci-cd.yml`)
- **Produção:** Verificar semanalmente via cron ou monitoramento

---

## 🔒 Configuração de HTTPS / TLS

### Desenvolvimento Local (certificado autoassinado)

```bash
# Gerar certificado autoassinado para desenvolvimento
openssl req -nodes -new -x509 \
  -keyout certs/private-key.pem \
  -out certs/certificate.pem \
  -days 365 \
  -subj "/CN=localhost"
```

### Produção (Let's Encrypt)

```bash
# Instalar Certbot (Ubuntu/Debian)
sudo apt install certbot

# Gerar certificado para seu domínio
sudo certbot certonly --standalone -d seusite.aprendicodar.com.br

# Os certificados ficam em:
# /etc/letsencrypt/live/seusite.aprendicodar.com.br/fullchain.pem
# /etc/letsencrypt/live/seusite.aprendicodar.com.br/privkey.pem
```

### Configuração no .env

```env
# Caminhos dos certificados (produção)
TLS_CERT_PATH=/etc/letsencrypt/live/seusite.aprendicodar.com.br/fullchain.pem
TLS_KEY_PATH=/etc/letsencrypt/live/seusite.aprendicodar.com.br/privkey.pem

# Ambiente
NODE_ENV=production
```

### Implementação no Servidor

O middleware `forcarHTTPS` em `middleware/security.js` redireciona automaticamente
requisições HTTP para HTTPS quando `NODE_ENV=production`.

```javascript
// Já implementado em middleware/security.js
const forcarHTTPS = (req, res, next) => {
  if (process.env.NODE_ENV === "production" && !req.secure && req.headers["x-forwarded-proto"] !== "https") {
    return res.redirect(301, `https://${req.hostname}${req.url}`);
  }
  next();
};
```

---

## 🛡️ Proteção Brute-force

### Como Funciona

O sistema bloqueia temporariamente tentativas de login após **5 falhas consecutivas** em uma janela de **15 minutos**:

1. Cada tentativa de login (sucesso ou falha) é registrada na tabela `tentativas_login`
2. Antes de autenticar, o sistema conta falhas recentes para o email
3. Se ≥ 5 falhas, retorna HTTP 429 com mensagem de bloqueio temporário
4. Após login bem-sucedido, as tentativas falhas anteriores são limpas

### Tabela Utilizada

```sql
-- database/02-tentativas-login.sql
CREATE TABLE tentativas_login (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL,
  ip_address VARCHAR(45) NOT NULL,
  sucesso TINYINT(1) DEFAULT 0,
  data_tentativa TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_email_data (email, data_tentativa)
);
```

### Resposta ao Usuário

```json
{
  "error": "Conta temporariamente bloqueada após 5 tentativas falhas. Tente novamente em 15 minutos.",
  "codigo": "CONTA_BLOQUEADA_BRUTEFORCE",
  "tentativas_restantes": 0
}
```

---

## ✅ Validação & Sanitização de Entrada

### Middleware `express-validator`

Todas as rotas de autenticação e verificação utilizam validação formal:

```javascript
// middleware/validationMiddleware.js
const validarCadastro = [
  body("nome").trim().notEmpty().isLength({ min: 2, max: 255 }).escape(),
  body("email").trim().isEmail().normalizeEmail(),
  body("senha").isLength({ min: 6 }).matches(/[A-Za-z]/).matches(/[0-9]/),
  body("tipo_usuario").isIn(["aluno", "professor"]),
  validar  // middleware que verifica os erros
];
```

### Rotas Protegidas

| Rota | Validação |
|------|-----------|
| `POST /api/auth/signup` | `validarCadastro` |
| `POST /api/auth/login` | `validarLogin` |
| `POST /api/verificacao/solicitar-codigo` | `validarSolicitarCodigo` |
| `POST /api/verificacao/validar-codigo` | `validarCodigoVerificacao` |
| `POST /api/verificacao/redefinir-senha` | `validarRedefinirSenha` |

---

## 📋 Checklist de Segurança Completo

### Implementado ✅

- [x] **Helmet** — Headers de segurança HTTP (HSTS, X-Frame-Options, etc.)
- [x] **CORS** — Restrição de origens permitidas via variável de ambiente
- [x] **Rate Limiting** — 100 req/15min (geral) + 20 req/15min (auth)
- [x] **JWT** — Autenticação stateless com expiração de 2h
- [x] **bcrypt** — Hash de senhas com salt rounds = 10
- [x] **Validação de entrada** — express-validator em todas as rotas sensíveis
- [x] **Sanitização** — `.trim()`, `.escape()`, `.normalizeEmail()`
- [x] **Proteção brute-force** — Bloqueio após 5 tentativas em 15 min
- [x] **Audit logs** — Registro de LOGIN_SUCESSO, LOGIN_FALHA, CADASTRO
- [x] **Verificação de e-mail** — Código de 6 dígitos via email
- [x] **Autorização por roles** — `autorizarRoles("professor", "admin")`
- [x] **Variáveis de ambiente** — `.env` + validação de variáveis obrigatórias
- [x] **LGPD Compliance** — Consentimentos, exportação, deleção, portabilidade
- [x] **Criptografia AES-256** — Dados sensíveis em repouso
- [x] **Prepared Statements** — Prevenção de SQL Injection (mysql2 `?`)
- [x] **Cache-Control** — `no-store` para rotas de API
- [x] **HTTPS redirect** — Middleware `forcarHTTPS` em produção
- [x] **npm audit** — Scripts de verificação de vulnerabilidades

### Recomendado para Futuro 🔮

- [ ] **CSP (Content Security Policy)** — Ativar quando frontend estiver no mesmo servidor
- [ ] **2FA (Autenticação de dois fatores)** — TOTP ou SMS
- [ ] **Refresh Tokens** — Rotação de tokens JWT
- [ ] **Redis** — Cache distribuído para rate limiting em cluster
- [ ] **WAF (Web Application Firewall)** — CloudFlare, AWS WAF
- [ ] **Logs centralizados** — ELK Stack, Datadog, Sentry

---

## 📚 Referências

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [LGPD - Lei 13.709/2018](http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
- [Node.js Security Checklist](https://blog.risingstack.com/node-js-security-checklist/)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [express-validator Docs](https://express-validator.github.io/docs/)
- [Helmet.js Docs](https://helmetjs.github.io/)
- [Let's Encrypt](https://letsencrypt.org/getting-started/)

---

**Última Atualização:** 22 de Agosto de 2026  
**Versão:** 2.1.0  
**Conformidade:** LGPD + OWASP + express-validator + Brute-force Protection

