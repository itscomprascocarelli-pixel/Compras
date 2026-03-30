# Recomendação Final: Próximo Passo

## 1. Rodar na máquina local
- `npm install`
- `npm run test`
- `npm run lint` (se existir)

## 2. Aplicar migrations no banco
- `npm run db:migrate` (ou fluxo equivalente que seu projeto usa)
- Confirmar índices e sequências:
  - `global_code_seq`
  - `product_code_seq`
  - `quotation_code_seq`

## 3. Expandir a cobertura de testes
- Criar testes de integração para:
  - `purchaseRequests`
  - `quotation`
  - `inventory`
- Adicionar testes de autorização (403)

## 4. Reforçar segurança de sessão
- Implementar refresh token + blacklist JWT
- Expirar login 30m com refresh
- Invalidar token após logout

## 5. Integrar CI/CD
- GitHub Actions/GitLab:
  - `npm run test`
  - `npm run lint`
  - `migration check`
  - `security scan` (dependabot ou Snyk)

---

💡 Esta é a “Recomendação final: próximo passo” pronta para você seguir.