# Prancheta

App de pendências de entrega de obra: vistorias por prédio, pendências separadas por profissional, envio da lista em texto ou imagem.

- Hospedado no GitHub Pages; dados no Firebase (mesmo projeto do Finanças, coleções `prancheta_*`).
- Login com conta Google.
- `dados/prancheta.json` é mantido pelo Claude a partir dos PDFs das vistorias. Ao abrir, o app importa os itens novos (ou com `rev` maior) e nunca altera o que já foi marcado como feito.

## Regra do Firestore

No console do Firebase (Firestore → Regras), as coleções da Prancheta precisam estar liberadas para o seu e-mail, por exemplo:

```
match /prancheta_predios/{id}    { allow read, write: if request.auth != null && request.auth.token.email in ["SEU_EMAIL@gmail.com"]; }
match /prancheta_aptos/{id}      { allow read, write: if request.auth != null && request.auth.token.email in ["SEU_EMAIL@gmail.com"]; }
match /prancheta_pendencias/{id} { allow read, write: if request.auth != null && request.auth.token.email in ["SEU_EMAIL@gmail.com"]; }
```
