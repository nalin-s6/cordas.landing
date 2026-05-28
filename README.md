# Cordas e Música — Landing

Landing estática (HTML/CSS) para o app **Cordas e Música**. Sem build step.

## Estrutura

```
.
├── assets/
│   ├── cordas-logo.png
│   ├── cordas-logo-dark.png
│   └── home.jpeg
├── index.html              # Home
├── privacidade.html        # Política de Privacidade
├── termos.html             # Termos de Uso
├── exclusao-conta.html     # Instruções de exclusão de conta (App Store / Play exigem)
├── styles.css              # Tokens espelhando lib/core/theme/app_theme.dart
├── netlify.toml            # Headers, redirects e pretty URLs
└── robots.txt
```

## Rodar localmente

Qualquer servidor estático serve. Exemplos:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .

# Netlify CLI (testa redirects/headers como em produção)
npx netlify-cli dev
```

Acesse <http://localhost:8000>.

## Deploy no Netlify

### Opção A — drag & drop (mais rápido)

1. Acesse <https://app.netlify.com/drop>
2. Arraste a pasta `cordas.landing` inteira.
3. Pronto: você recebe uma URL `*.netlify.app`.

### Opção B — Netlify CLI

```bash
npm install -g netlify-cli
netlify login
cd cordas.landing
netlify deploy            # preview
netlify deploy --prod     # produção
```

### Opção C — conectar a um repositório Git

1. Suba esta pasta para um repositório Git.
2. No Netlify: **Add new site → Import an existing project** e selecione o repo.
3. Em **Build settings**: deixe **Build command** vazio e **Publish directory** = `.` (o `netlify.toml` já configura isso).

## TODO antes de publicar

- [ ] Substituir `[SEU EMAIL DE CONTATO]` em `privacidade.html`, `termos.html` e `exclusao-conta.html`.
- [ ] Trocar os botões "Em breve na App Store / Google Play" pelos links reais.
- [ ] Conferir a "Última atualização" das páginas legais antes de publicar.
- [ ] (Opcional) Configurar domínio customizado no Netlify.
