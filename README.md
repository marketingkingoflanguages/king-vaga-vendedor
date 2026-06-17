# King of Languages — Formulário de Candidatura (Vaga de Vendas)

Formulário de candidatura para a vaga de **Vendedor(a) / Consultor(a) de Vendas**, no mesmo padrão visual do formulário de professores (`king-form-redesign`).

Site estático, sem dependências. Tudo em `index.html` (HTML + CSS + JS puro). Fonte Poppins via Google Fonts. Assets em `assets/`.

## Perguntas (nesta ordem)

1. Nome completo
2. Idade
3. Melhor e-mail
4. WhatsApp com DDD
5. Experiência com vendas (resposta longa)
6. Experiência com atingimento de metas (Sim / Não)
7. Disponibilidade para horário integral 09h–19h30 (Sim / Não)
8. Modalidade PJ / MEI — múltipla escolha (já possuo / posso abrir / não pretendo)
9. Computador ou notebook com internet estável (Sim / Não)
10. Upload do currículo (PDF, DOC ou DOCX)

Tela final: **"Obrigado por sua candidatura!"**

## Rodar localmente

```bash
cd king-form-vendedor
python -m http.server 8000
# abrir http://localhost:8000
```

## Deploy

Site estático. No mesmo esquema do form de professores (Vercel): Framework = Other, Build vazio, Output = `.`. Também funciona arrastando a pasta no Netlify.

## ⚠️ Pendência: conectar o envio dos dados

Hoje o `submit()` só faz `console.log` dos dados (igual ao form de professores). Falta conectar o destino real (respondi / Kommo / Google Sheets / e-mail).

**Atenção ao currículo:** o campo de upload (pergunta 10) gera um arquivo. Diferente dos outros campos, ele **precisa de um backend ou serviço de upload** (envio via `FormData` para um endpoint, Google Drive, Supabase Storage, etc.). Não dá pra enviar arquivo só com `console.log` ou um webhook simples de texto.
