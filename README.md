# Sistema de Aluguel de Roupas

Sistema web 100% client-side para gestão de loja de aluguel de roupas
(noivas, padrinhos, formaturas, etc).

## ⚠️ Importante sobre os dados

Este protótipo usa **localStorage do navegador**.
Cada navegador/dispositivo tem seu próprio banco de dados.
**Não compartilha dados entre usuários.**

Para uso em produção com múltiplos usuários, ainda falta:
- Backend (Node, Postgres ou similar)
- Autenticação real
- Sincronização entre dispositivos
- Backup automático

## 🚀 Como rodar localmente

Basta abrir `index.html` no navegador. Não precisa de servidor.

Se quiser servir via http (recomendado para evitar restrições do navegador):

```bash
# Python 3
python3 -m http.server 8000

# Node
npx serve

# Live Server (VSCode)
# Click direito no index.html > "Open with Live Server"
```

Depois acesse `http://localhost:8000`.

## 📦 Estrutura

```
outputs/
├── index.html              # estrutura HTML
├── vercel.json             # config Vercel
└── assets/
    ├── styles.css          # estilos
    └── js/
        ├── 01-state.js                  # estado global
        ├── 02-cadastros-comissoes.js    # vendedores, comissões, provas, separação, categorias
        ├── 03-conteudo.js               # dashboard, trajes, histórico, DRE
        ├── 04-aluguel.js                # novo aluguel (6 passos), retirada, devolução
        ├── 05-recepcao-caixa.js         # recepção, caixa, eventos, contrato A4
        ├── 06-operacional.js            # entregas, caixa do dia
        ├── 07-extensoes.js              # cancelamento, importação, alteração pós-pagto, Inter
        └── 08-auditoria.js              # login + logs de ações
```

## 🔐 Login padrão

Cadastre vendedores em **Configurações → Vendedores**.
Use o login + senha definidos. Senhas mock para testes em modais
(gerente, alterações em massa): `1234`.

## 📋 Funcionalidades

- Recepção / pré-cadastro com fila
- Atendimento e Novo Aluguel em 6 passos
- Caixa: pagamentos + caixa do dia (abertura/sangria/despesas/fechamento)
- Retirada e devolução com checklists e tratamento de avarias
- Eventos / listas de padrinhos com swatch de cor dos trajes
- Cadastro de trajes + importação em massa via CSV/Google Sheets
- Cadastro parametrizável de categorias (prazos, ajustes, prova, comissão)
- Vendedores + regras de comissão por faixa
- DRE + Fluxo de Caixa
- Pesquisas pós-devolução via WhatsApp
- Cancelamento com regras escalonadas, alteração pós-pagamento
- Banco Inter (mock + roteiro de implementação)
- Auditoria com filtros e exportação CSV
