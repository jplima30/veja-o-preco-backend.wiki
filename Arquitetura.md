# 🏗️ Arquitetura do Sistema

O **Veja o Preço** utiliza uma arquitetura baseada em eventos e processamento híbrido para garantir a captura de dados em qualquer cenário.

## 1. Fluxo de Dados

O sistema opera em três camadas:

1. **Captura Local**: Robôs Playwright (`cron_playwright.py`) simulam navegação para extrair evidências visuais.
2. **Triagem OCR**: O **EasyOCR** local filtra ruídos e garante que apenas imagens com preços sejam processadas.
3. **Extração Cloud**: O **Gemini 3.1 Flash** processa as imagens aprovadas e gera o JSON final.

## 2. Banco de Dados (Firestore)

- `/produtos`: Dados mestres (Nome, Marca, Categoria).
- `/ofertas`: Histórico de preços vinculado a supermercados.
- `/supermercados`: Cadastro das unidades e localizações.

## 3. Deduplicação

Utilizamos **Índices Compostos** no Firestore para evitar que o mesmo produto tenha ofertas duplicadas no mesmo dia para a mesma loja.
