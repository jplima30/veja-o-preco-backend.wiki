# 🚀 Manual de Automação e Validadores (Veja o Preço)

Este guia detalha como operar o ecossistema de coleta, triagem e validação do backend.

---

## ⚡ ⚡ ENTRADA RÁPIDA: PAINEL DE CONTROLE UNIFICADO

Para não precisar lembrar de nenhum comando individual ou ativar ambientes virtuais (`venvs`) manualmente, basta rodar o **Gerenciador Central** de qualquer terminal na raiz do projeto:

```bash
python3 scripts/gerenciador.py
```

O gerenciador abrirá uma interface de menu amigável separada por categorias e disparará automaticamente cada script no ambiente virtual correspondente!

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
> **Dica**: Logs de erro ficam em `scripts/cron_playwright.log`. Se o robô travar, verifique este arquivo primeiro.
