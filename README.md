# Intranet · Sysmanager

Portal interno da Sysmanager — hub centralizado para comunicados, acesso a sistemas, áreas departamentais, vagas, organograma e políticas institucionais.

---

## Visão Geral

Aplicação **100% client-side** (HTML + CSS + JavaScript puro), sem dependência de servidor ou banco de dados. Todo o conteúdo é persistido no `localStorage` do navegador, permitindo edição em tempo real por colaboradores sem necessidade de deploy.

**Hospedagem:** Azure Static Web Apps
**URL de produção:** `https://polite-stone-0f0145610.7.azurestaticapps.net/intranet/`

---

## Funcionalidades

### Indicadores (Hero)
- 4 cards de métricas editáveis: Colaboradores, Vagas Abertas, Comunicados e Aniversariantes de Empresa
- Números e rótulos alteráveis diretamente no modo de edição

### Comunicados & Posts
- Feed de notícias com suporte a posts fixados (pinned)
- Badges coloridos por área (TI, RH, Diretoria, etc.)
- CRUD completo: criar, editar e excluir posts via modal

### Acesso Rápido — Sistemas
- Grade de atalhos para os principais sistemas corporativos
- 12 sistemas pré-cadastrados (BI, Ponto, ERP/Totvs, Teams, SharePoint, LMS, Helpdesk, Gestão de Docs, CRM, Contratos, SysMaia IA, E-mail Corp.)
- Gerenciável no modo de edição (adicionar, editar, excluir)

### Áreas da Empresa (7 departamentos)

| Departamento | Sub-áreas |
|---|---|
| 👥 RH — Recursos Humanos | DP · DHO · T&D · R&S |
| 💻 TI — Tecnologia da Informação | Infraestrutura · Desenvolvimento de Sistemas |
| 📦 Suprimentos e Contratações | Compras, fornecedores e processos |
| 📑 Gestão de Contratos Terceirizados | Controle, compliance e terceiros |
| 📣 Marketing | Marca, comunicação e geração de demanda |
| 💰 Área Comercial | Vendas, prospecção, CRM e clientes |
| 🚀 Delivery | Projetos, squads, SLA e entrega de valor |

Cada área contém: cabeçalho com ícone/gradiente/contato, sub-áreas com descrição e links de acesso rápido. Tudo editável no modo de edição.

### Vagas Abertas
- Embed (iframe) do site `sysmanager.com.br/vagas`
- Link direto para abrir em nova aba

### Recursos Institucionais
- **Organograma:** upload de imagem (PNG/JPG/PDF) ou embed de URL externa; exibido inline
- **Processos & Políticas:** CRUD de documentos com título, link e descrição
- **Todos os Sistemas:** lista completa com grid de ícones; gerenciável no modo de edição

### Agenda & Aniversários
- Card de aniversariantes do mês com iniciais, departamento e data
- Agenda de eventos corporativos (dia, mês, título e área responsável)
- Ambos editáveis no modo de edição

---

## Modo de Edição

Botão **Editar** no canto superior direito do navbar ativa o modo de edição:

- Campos `contenteditable` aparecem com sublinhado tracejado azul
- Botões **Editar** e **Excluir** ficam visíveis em todos os itens
- Botões **+ Adicionar** aparecem em cada seção
- Ao desativar o modo, todas as alterações são salvas automaticamente no `localStorage`

A chave de persistência é `sm_intranet_v2`.

---

## Estrutura

```text
intranet/
└── index.html    # Aplicação completa (HTML + CSS + JS inline)
```

Arquivo único, sem dependências externas além de:
- **Google Fonts** — Inter
- **iframe** do site de vagas

---

## Personalização

### Atualizar o embed de vagas
Altere a URL do `<iframe>` na seção `#vagas`:
```html
<iframe src="https://sysmanager.com.br/vagas" ...>
```

### Alterar o link do SysMaia IA
No `DEFAULT_DATA.allSystems` (linha ~384), atualize a `url` do item `SysMaia IA`.

### Resetar conteúdo para o padrão
No console do navegador:
```js
localStorage.removeItem('sm_intranet_v2'); location.reload();
```

---

## Cores da Marca

| Variável | Hex | Uso |
|---|---|---|
| `--blue-900` | `#1e3a6e` | Títulos, hero gradient |
| `--blue-800` | `#1e40af` | Primário, botões ativos |
| `--blue-600` | `#2563eb` | Links, destaques |
| `--teal` | `#0891b2` | Accent, gradientes |

---

© 2026 Sysmanager · Portal do Colaborador
