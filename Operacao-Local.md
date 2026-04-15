# 🖥️ Guia de Operação Local
Este guia detalha como configurar e rodar os robôs de captura e os filtros de I.A. local no seu computador.
## 1. Ambientes Virtuais (Venvs)
Para evitar conflitos, separamos as dependências:
- **`venv_triagem`**: Contém Playwright e EasyOCR (Pesado). Usado para captura e filtragem.
- **`functions/venv`**: Contém o SDK do Firebase e Gemini. Usado para integração com a nuvem.
## 2. Fluxo de Execução
Para rodar uma coleta completa manualmente:
1. **Captura**: python3 scripts/cron_playwright.py (Gera as imagens brutas).
2. **Triagem**: python3 scripts/triagem_automatizada.py (Filtra apenas ofertas válidas).
3. **Upload**: O processo de triagem já dispara o enviar_triagem.py para subir os dados.
## 3. Comandos Úteis
- python3 scripts/ver_ofertas_banco.py: Verifica se os dados chegaram no Firestore.
- python3 scripts/triagem_local.py: Testa o OCR sem gastar API ou salvar no banco.
