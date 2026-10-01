> **Estado atual — 01/10/2026:** [[Estado-Atual]] reúne contrato, integração, limitações e validação da sincronização. Registros anteriores abaixo são históricos.

# 🛒 Veja o Preço — Wiki Oficial

<div align="center">

![Veja o Preço Banner](https://raw.githubusercontent.com/jplima30/veja-o-preco-backend/main/docs/banner.png)

**Backend inteligente para agregação de ofertas de supermercados de Belém e Ananindeua.**

</div>

---

> [!NOTE]
> O backend está atualmente na **Fase 5+ (Estável)**, operando com **Gemini 3.1** (`gemini-3.1-flash-lite` via Vertex AI), **WriteBatch (Firestore)**, **Padronização de Categorias (9 abas)**, **Auditoria Inteligente (Gemini Lote)** e **11 Cloud Functions** deployadas em produção.

---

## 🗺️ Navegação da Wiki

### 🏗️ Fundamentos e Arquitetura

| Página | O que você encontra |
|---|---|
| **[[Arquitetura]]** | Visão geral do ecossistema, histórico de sessões e decisões de design |
| **[[Arquitetura-Firestore]]** | Modelagem do banco de dados e estratégias de persistência e deduplicação |
| **[[Explicação-Técnica]]** | Como os robôs e as I.A.s trabalham em harmonia para extrair dados |

### 💻 Guia do Desenvolvedor

| Página | O que você encontra |
|---|---|
| **[[Contrato-de-Dados]]** | Formato JSON obrigatório para integração com o App iOS |
| **[[Operacao-Local]]** | Comandos "Copy & Paste" para rodar o robô e a triagem |
| **[[Supermercados]]** | Mapeamento das redes integradas e métodos de extração |

### 📊 Status do Projeto

| Página | O que você encontra |
|---|---|
| **[[Checklist-de-Implementacao]]** | Progresso em tempo real das Fases 1 a 7 |

---

## ⚡ Início Rápido

**Abrir Painel de Controle (Recomendado):**
```bash
python3 scripts/gerenciador.py
```

**Deploy (somente após aprovação explícita conforme /fluxo):**
```bash
firebase deploy --only functions
```

**Verificar ofertas ativas no Firestore:**
```bash
python3 scripts/ver_ofertas_banco.py
```


---

## 🛒 Supermercados Integrados

| Supermercado | Método | Status |
|---|---|---|
| Mix Mateus | API Oficial + Gemini PDF | ✅ Ativo |
| Atacadão | API GraphQL Regionalizada | ✅ Ativo |
| Seja Econômico | API VipCommerce | ✅ Ativo |
| Guerreirão (AM/BR) | Scraping HTML + Vision AI | ✅ Ativo |
| Assaí Atacadista | Playwright + Vision AI | ✅ Ativo |
| Líder & Formosa | I.A. Multimodal (PDF) | ✅ Ativo |

---

<div align="center">

**Desenvolvido com ❤️ e Antigravity (Google DeepMind)** 🦾🤖

*Última atualização: 07/07/2026 · Belém do Pará, Brasil 🇧🇷*

</div>
