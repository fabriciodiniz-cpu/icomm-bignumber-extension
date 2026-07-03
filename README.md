# icomm-bignumber-extension

Viz Extension Tableau — Big Number KPI com Delta Bullet (estilo Tableau).

Exibe o valor atual de uma medida, período de referência, e dois trilhos visuais tipo "bullet chart" mostrando a variação MoM (vs mês anterior) e YoY (vs mesmo período do ano anterior).

---

## Estrutura

```
icomm-bignumber-extension/
├── index.html              # UI principal da extension (delta bullet)
├── config.html             # Painel de configuração (abre via context menu)
├── manifest.local.trex     # Manifest dev → http://localhost:8765/
├── manifest.prod.trex      # Manifest prod → GitHub Pages
├── lib/
│   └── tableau.extensions.1.latest.js   # API bundled (sem CDN)
├── assets/
│   └── icon.png            # Ícone 32x32
└── README.md
```

---

## 1. Rodar localmente

```powershell
# Na pasta da extension
cd C:\Users\fabricio.diniz\Downloads\Icomm\icomm-bignumber-extension
python -m http.server 8765
```

Abra `http://localhost:8765/index.html` no navegador para ver o modo demo (dados mockados, sem Tableau).

No Tableau Desktop:
1. Abra um workbook
2. Na worksheet, vá em Marks Card → tipo de marca → escolha "Extension"
3. "Acesse uma Extension" → selecione `manifest.local.trex`
4. Arraste a medida KPI para o campo **Valor** e a dimensão temporal para **Período**

---

## 2. Configurar o card

Clique com o botão direito na extension dentro do Tableau → "Configure..." para abrir o painel de configuração.

### 3 modos de formatação

| Modo | Exemplo | Quando usar |
|------|---------|-------------|
| **Moeda (R$)** | `R$ 4.320.000,00` | Faturamento, receita, custos |
| **Decimal** | `1.234,56` | Médias, percentuais calculados, taxas |
| **Inteiro** | `1.234.567` | Pedidos, unidades, clientes, SKUs |

### Outras opções

- **Sufixo** — adiciona texto após o valor: `%`, `un`, `pçs`, etc.
- **Abreviar** — ativa K / M / bi: `4,3 M` em vez de `4.320.000`
- **Trilho min/max** — define o range do bullet chart. "auto" usa o menor/maior da série. Um número fixo é útil para comparar com meta.

---

## 3. Publicar no GitHub Pages

```bash
cd C:\Users\fabricio.diniz\Downloads\Icomm\icomm-bignumber-extension

git init
git add .
git commit -m "feat: icomm-bignumber-extension v1.0.0"
git branch -M main
git remote add origin https://github.com/fabriciodiniz-cpu/icomm-bignumber-extension.git
git push -u origin main
```

No GitHub: Settings → Pages → Source: Deploy from branch `main` / root.

URL de produção: `https://fabriciodiniz-cpu.github.io/icomm-bignumber-extension/`

---

## 4. Allowlist no Tableau Cloud

O admin do site precisa adicionar o domínio uma vez só:

1. Tableau Cloud → admin → **Settings** → **Extensions**
2. Em "Dashboard and Viz Extensions" clique em **Edit List**
3. Adicione: `https://fabriciodiniz-cpu.github.io`
4. Salvar

Depois disso, use `manifest.prod.trex` ao adicionar a extension nos dashboards do Cloud.

---

## 5. Dados esperados (encodings)

| Campo no Marks Card | Tipo | Descrição |
|--------------------|------|-----------|
| **Valor** (obrigatório) | Medida contínua | O KPI numérico (ex: SUM([Faturamento Bruto])) |
| **Período** (obrigatório) | Dimensão discreta | Tempo ordenado (ex: MONTH([Data]), [Mês Referência]) |

A extension calcula automaticamente:
- **Valor atual** = último período da série
- **MoM** = delta % entre atual e o penúltimo período
- **YoY** = delta % entre atual e o período 12 posições atrás (ou o primeiro da série se houver menos de 13 registros)

---

## Metadados

- **Autor**: Fabricio Diniz / Icomm Group
- **Email**: bi@icommgroup.com.br
- **Extension ID**: `com.icomm.viz.bignumber`
- **API min-version**: 1.12 (Viz Extension)
