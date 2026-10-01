> Atualizado em 01/10/2026: logs por janela e `cron_hoje.log`; scripts podem gravar/apagar dados reais. Confira o destino do Admin SDK.

# 🚀 Manual de Automação e Validadores (Veja o Preço)

Este guia detalha como operar o ecossistema de coleta, triagem e validação do backend.

---

## ⚡ ⚡ ENTRADA RÁPIDA: PAINEL DE CONTROLE UNIFICADO

Para não precisar lembrar de nenhum comando de terminal individual ou ativar ambientes virtuais (`venvs`) manualmente, basta rodar o **Gerenciador Central** de qualquer terminal na raiz do projeto:

```bash
python3 scripts/gerenciador.py
```

O gerenciador abrirá uma interface de menu interativa amigável e se encarregará de chamar automaticamente o interpretador Python do `venv` adequado para cada script.

### 📋 Estrutura de Funções do Gerenciador

O menu principal é dividido em 6 categorias de responsabilidades operacionais:

#### 1. 🤖 COLETA & CRAWLERS (`menu_coleta`)
*   **Iniciar Robô de Captura Geral (`cron_playwright.py`)** — Dispara o robô Playwright para acessar o Instagram (reels/posts) e sites configurados e colher novas mídias/encartes.
*   **Renovar Login do Instagram (`logar_instagram.py`)** — Abre o navegador Chromium de forma visível para realizar autenticação manual e salvar a sessão no perfil persistente.
*   **Exibir Logs de Captura de Hoje (`cron_hoje.log`)** — Exibe o relatório de saída do robô gerado na execução programada do dia atual.

#### 2. 🔍 TRIAGEM & OCR (`menu_triagem`)
*   **Executar Triagem por OCR Local (`triagem_automatizada.py`)** — Roda o EasyOCR sobre as capturas locais brutas do dia, filtrando posts puramente institucionais e mantendo apenas imagens com ofertas/preços explícitos.
*   **Depurar OCR Local Visualmente (`triagem_local.py`)** — Abre a detecção de preços desenhando retângulos de debug sobre as imagens para verificar a acurácia do OCR.
*   **Forçar Envio para Cloud (`enviar_triagem.py`)** — Despacha as mídias aprovadas na triagem local diretamente para processamento das Cloud Functions na nuvem.
*   **Testar API do Gemini Vision (`testar_visao.py`)** — Executa uma requisição direta ao Gemini Vision com imagem de teste para validar o funcionamento do cérebro de I.A.

#### 3. 🛒 CONECTORES DE LOJAS (`menu_validadores`)
*   **Validadores Individuais (`validador_mateus.py`, `validador_atacadao.py`, `validador_economico.py`, `validador_guerreirao.py`)** — Testam a conectividade, as APIs das lojas e a legibilidade de PDFs, assegurando que mudanças de layout dos mercados não quebrem o fluxo.

#### 4. 🧹 HIGIENIZAÇÃO & CURADORIA (`menu_curadoria`)
*   **Abrir Central de Imagens Interativa (`central_imagens.py`)** — Utilitário de curadoria de fotos de produtos. Permite busca no Google Imagens via Playwright, com fallback Bing (varredura de múltiplos links em caso de erro 403/404), aprovação rápida de recortes de IA (`auto_crop_aceito`) ou curadoria manual arrastando fotos do computador (`drag-and-drop`). Suporta o parâmetro `--autopilot` para rodar 100% de forma autônoma.
*   **Mesclagem Automática de Produtos (Lote completo) (`mesclar_produtos.py`)** — Executa varredura e fusão de cadastros com ID equivalente de forma automatizada no Firestore.
*   **Mesclagem Manual de Produtos (União Cirúrgica)** — Une cirurgicamente dois IDs específicos de produtos, herda fotos, transfere ofertas ativas de um para o outro e cria a regra na tabela `/sinonimos` para redirecionamentos automáticos futuros.
*   **Assistente de Duplicatas Inteligente (Fuzzy Matching) (`identificar_duplicatas.py`)** — Executa o assistente de similaridade semântica (Levenshtein e tokens) para propor mesclagens no terminal ou ignorá-las permanentemente (salvando na coleção `/duplicatas_ignoradas`).
*   **Limpar Bebidas Alcoólicas / Proibidas (`limpar_bebidas.py`)** — Remove do Firestore produtos e ofertas proibidas de aparecer no App.
*   **Assistente de Auditoria de Categorias (`auditar_categorias.py`)** — Submete lotes de itens classificados genericamente como `ALIMENTOS` para reclassificação semântica automática via IA (Gemini 3.1 Flash Lite) para subcategorias mais específicas (Padaria, Hortifruti, etc.).

#### 5. 📊 MONITORAMENTO & RELATÓRIOS (`menu_relatorios`)
*   **Dashboard de Saúde e Cobertura (`auditoria_dashboard.py`)** — Exibe o percentual de cobertura e o número total de ofertas por supermercado no terminal.
*   **Exibir Resumo das Ofertas de Hoje (`resumo_hoje.py`)** — Tabela detalhada segregando os dados agregados hoje no banco (Sites/E-commerce vs Redes Sociais) e a eficiência do cache de imagens no Firebase Storage.
*   **Listar Ofertas Ativas no App/Firestore (`ver_ofertas_banco.py`)** — Exibe a lista bruta de documentos presentes na coleção `/ofertas`.

#### 6. 🧪 TESTES & AMBIENTE (`menu_testes`)
*   **Seed Firestore (`seed_firestore.py`)** — Apaga e recria coleções no destino do Admin SDK; confirmar explicitamente o emulador antes de usar.
*   **Rodar Teste de Integração Completo (`testar_integracao.py`)** — Dispara um fluxo de teste de ponta a ponta cobrindo o download, processamento, e persistência das ofertas.
*   **Testes de Playwright Chromium/WebKit** — Validam a inicialização dos drivers locais do navegador em ambiente macOS.

---


## 🏗️ 1. Ambientes Virtuais (Venvs)

O projeto utiliza dois ambientes distintos. Ative-os quando quiser rodar comandos simples (ex: `python3 script.py`):

*   **Ambiente Triagem (Playwright/OCR)**:
    ```bash
    source /Users/jplima/Documents/veja-o-preco-backend/venv_triagem/bin/activate
    ```
*   **Ambiente Functions (Firebase/IA)**:
    ```bash
    source /Users/jplima/Documents/veja-o-preco-backend/functions/venv/bin/activate
    ```

---

## ⚡ 2. Comandos para COPIAR E COLAR (Fora do Venv)

Use estes comandos de **qualquer lugar**, sem precisar ativar nada. Eles já chamam o Python correto:

### 📸 Captura e Robô
```bash
/Users/jplima/Documents/veja-o-preco-backend/venv_triagem/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/cron_playwright.py
```

### 🔍 Triagem Automatizada (OCR Local + Envio Cloud)
```bash
/Users/jplima/Documents/veja-o-preco-backend/venv_triagem/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/triagem_automatizada.py
```

### 🧪 Testar Visão (IA Gemini)
```bash
/Users/jplima/Documents/veja-o-preco-backend/functions/venv/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/testar_visao.py
```

### 📊 Ver Ofertas no Banco (Firestore)
```bash
/Users/jplima/Documents/veja-o-preco-backend/functions/venv/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/ver_ofertas_banco.py
```

### 🔄 Mesclar Produtos Duplicados (Firestore)
*   **Modo Automático (Varredura em Lote):**
    ```bash
    /Users/jplima/Documents/veja-o-preco-backend/functions/venv/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/mesclar_produtos.py
    ```
*   **Modo Manual (União Cirúrgica):**
    ```bash
    /Users/jplima/Documents/veja-o-preco-backend/functions/venv/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/mesclar_produtos.py --de ID_DUPLICADO --para ID_CORRETO
    ```

---

## 🛠️ 3. Comandos para uso DENTRO do Venv

Se você já deu `source venv_triagem/bin/activate`, use estes comandos curtos:

### No Ambiente `venv_triagem`:
*   **Rodar Robô**: `python3 scripts/cron_playwright.py`
*   **Rodar Triagem**: `python3 scripts/triagem_automatizada.py`
*   **Testar OCR Local**: `python3 scripts/triagem_local.py`
*   **Dashboard de Saúde**: `python3 scripts/auditoria_dashboard.py`

### No Ambiente `functions/venv`:
*   **Testar IA**: `python3 scripts/testar_visao.py`
*   **Validar PDF Atacadão**: `python3 scripts/validador_atacadao.py`
*   **Validar PDF Mateus**: `python3 scripts/validador_mateus.py`
*   **Validar PDF Econômico**: `python3 scripts/validador_economico.py`
*   **Mesclar Produtos**: `python3 scripts/mesclar_produtos.py [--de ID_DUPLICADO --para ID_CORRETO]`

---

## 🧹 4. Faxina Semanal (Limpeza Automática)

O script `triagem_automatizada.py` realiza uma limpeza automática para economizar espaço em disco.

**Quando ocorre?**
Sábados (após as 12:00h) ou Domingos, na primeira vez que o script for executado.

**O que é apagado?**
1.  `auditoria_visual/YYYY-MM-DD_Dia`: Todas as pastas de fotos brutas (prints originais do robô).
2.  `auditoria_visual/TRIAGEM_AUTOMATIZADA/YYYY-MM-DD_Dia`: Todas as pastas de resultados da triagem local (fotos filtradas).

> [!NOTE]
> A limpeza remove apenas as fotos das pastas datadas da semana atual para manter o disco leve. Os dados extraídos já estarão salvos no Firebase.

---

## 🔑 5. Gerenciamento de Login (Playwright)

O robô utiliza um perfil persistente (`scripts/playwright_profile`) para manter o login do Instagram salvo. A navegação atual utiliza um perfil natural **sem stealth**, com um User-Agent moderno para evitar loops de bloqueio do Instagram.

**Regra de Ouro**: O Playwright não permite que duas instâncias abram o mesmo perfil simultaneamente. Se o robô rodar enquanto o perfil estiver "trancado" (ex: você deixou uma janela aberta), ele acionará um **Modo de Emergência (Fallback)**, abrindo um navegador temporário e em branco. Qualquer login feito nesse modo temporário **não será salvo**.

### Como renovar o login corretamente:
Nunca tente abrir o Chromium da pasta manualmente com dois cliques. Sempre use o script dedicado:

```bash
/Users/jplima/Documents/veja-o-preco-backend/venv_triagem/bin/python3 /Users/jplima/Documents/veja-o-preco-backend/scripts/logar_instagram.py
```

*(Ou, dentro do venv: `python3 scripts/logar_instagram.py`)*

Após fazer o login no feed do Instagram, volte ao terminal e pressione ENTER para salvar o perfil definitivamente.

### Troubleshooting: Instagram bloqueado (ERR_TOO_MANY_REDIRECTS / Desafios)
Se o robô entrar em um loop de recargas no Instagram ou pedir desafios constantes (como verificação de SMS), significa que o Instagram bloqueou os cookies ou a conta.
A solução imediata é purgar o perfil atual e logar com uma conta nova (ou refazer o login limpo):

```bash
rm -rf scripts/playwright_profile && venv_triagem/bin/python3 scripts/logar_instagram.py
```

---

## ⏰ 6. Agendamento (macOS LaunchAgent)

O robô roda sozinho às **10:00** e **14:00** (Seg-Sáb).
Para verificar o status:
```bash
launchctl list | grep vejaopreco
```

> [!TIP]
> **Dica**: Logs de erro ficam em `scripts/cron_hoje.log`. Se o robô travar, verifique este arquivo primeiro.

---

## 🚀 7. Deploy na Nuvem (Firebase Cloud Functions)

Quando realizar modificações na pasta `functions/` (como regras de parse, novos endpoints ou mudanças de modelo de IA), as Cloud Functions precisam ser implantadas na nuvem.

> [!IMPORTANT]
> **Antes de realizar o deploy:** Sempre execute um teste de compilação rápida localmente na raiz do projeto para certificar-se de que não existem erros de sintaxe ou de importação básica no Python:
> ```bash
> python3 -m py_compile functions/main.py
> ```

### Comandos de Deploy (Firebase CLI):

*   **Deploy Completo de todas as Functions (Recomendado):**
    Envia todas as 11 funções do ecossistema de uma só vez para o Firebase:
    ```bash
    firebase deploy --only functions
    ```

*   **Deploy Individual (Mais rápido):**
    Caso tenha alterado apenas uma função específica (por exemplo, a de entrega de ofertas ou o processamento de imagem), implante apenas a função correspondente para agilizar a publicação:
    ```bash
    firebase deploy --only functions:get_ofertas_do_dia
    firebase deploy --only functions:buscar_encarte_assai
    firebase deploy --only functions:extrair_dados_imagem
    ```

> [!CAUTION]
> Conforme estabelecido no [fluxo.md](file:///Users/jplima/Documents/veja-o-preco-backend/.agents/workflows/fluxo.md), sempre avise e peça confirmação do usuário no chat antes de rodar os comandos de deploy de produção.

