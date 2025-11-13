# Bank Security Lab

**API bancária segura + Pentest automatizado + Relatórios de vulnerabilidades**

> *"Se o banco cair, eu mostro por quê. Se não cair, eu mostro como."*

---

## BankFlow API (Secure Edition)

API bancária completa com foco em **segurança de nível bancário**.

### Funcionalidades
- Cadastro, login, transferência, extrato
- JWT com **refresh token rotation**
- Rate limiting (100 req/min por IP)
- CSP, HSTS, CORS seguro
- Criptografia de dados sensíveis (AES-256)
- Logs de auditoria (tentativas de login, transações)

### Tecnologias
```yaml
Backend: Java 17 + Spring Boot 3
Segurança: Spring Security, JJWT, BCrypt
Banco: PostgreSQL + Flyway
Infra: Docker, Docker Compose
