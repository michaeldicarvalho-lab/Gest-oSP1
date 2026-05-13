# SSP36 · Gestão à Vista — PWA

Progressive Web App para monitoramento de rotas do Mercado Envios (SSP36).

---

## 📁 Estrutura de arquivos

```
ssp36-pwa/
├── index.html       ← Shell do app (navegação, menu, home)
├── dashboard.html   ← Módulo: Dashboard de Rotas
├── manifest.json    ← Configurações do PWA
├── sw.js            ← Service Worker (offline)
└── README.md
```

---

## 🚀 Como publicar (grátis, 2 minutos)

### Opção 1 — Netlify Drop (recomendado)
1. Acesse **app.netlify.com/drop**
2. Arraste a **pasta inteira** `ssp36-pwa/` para a área indicada
3. Aguarde o upload
4. Copie o link gerado (ex: `https://amazing-name-123.netlify.app`)
5. Compartilhe com a equipe por WhatsApp ou e-mail

### Opção 2 — GitHub Pages
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Ative o GitHub Pages em Settings → Pages

---

## 📲 Instalar como app no celular

### Android (Chrome)
1. Abra o link no Chrome
2. Toque no menu ⋮ (3 pontinhos)
3. Selecione **"Instalar app"** ou **"Adicionar à tela inicial"**

### iPhone (Safari)
1. Abra o link no Safari
2. Toque no botão de compartilhamento ⬆
3. Selecione **"Adicionar à Tela de Início"**

---

## 🔥 Configurar Firebase (sincronização em tempo real)

O Firebase permite que múltiplos usuários vejam os dados ao mesmo tempo.

1. Acesse **console.firebase.google.com**
2. Crie um projeto chamado `ssp36-dashboard`
3. Ative o **Realtime Database** (modo de teste)
4. No app, abra o **Dashboard de Rotas** e cole as credenciais

---

## 📦 Módulos disponíveis

| Módulo | Status | Descrição |
|--------|--------|-----------|
| Dashboard de Rotas | ✅ Disponível | Monitoramento em tempo real, importação de dados, alertas |
| Gestão de Equipes | 🔜 Em breve | Cadastro, escalas, performance individual |
| Relatórios | 🔜 Em breve | Histórico, exportação, comparativos |
| Comunicados | 🔜 Em breve | Avisos internos, passagem de turno |

---

## 📋 Próximos passos

Para adicionar novos módulos, me envie o código HTML da próxima funcionalidade
e eu integro ao app com a mesma estrutura.

---

Desenvolvido por **Michael Douglas** · SSP36 · Mercado Envios
