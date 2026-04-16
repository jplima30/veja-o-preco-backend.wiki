# 🏗️ Arquitetura do Sistema

O **Veja o Preço** utiliza uma arquitetura baseada em eventos e processamento híbrido para garantir a captura de dados em qualquer cenário.

## 1. Fluxo de Dados

O sistema opera em três camadas:

1. **Captura Local**: Robôs Playwright (`cron_playwright.py`) simulam navegação para extrair evidências visuais.
2. **Triagem OCR**: O **EasyOCR** local filtra ruídos e garante que apenas imagens com preços sejam processadas.
3. **Extração Cloud**: O **Gemini 3.1 Flash** processa as imagens aprovadas e gera o JSON final.

## 2. Banco de Dados (Firestore)

A modelagem separa produtos de ofertas para permitir um histórico de preços e evitar duplicidade.

### 📂 Coleção `/produtos` (Catálogo)
- `nome`: String normalizada (Ex: "Arroz Tio Urbano").
- `marca`: String.
- `unidade`: String (Ex: "5kg").
- `categoria`: String (Ex: "Mercearia").
- `imagem_url`: String.

### 📂 Coleção `/ofertas` (Dinâmica)
- `produto_id`: Referência ao produto.
- `preco`: Number (Ex: 24.90).
- `loja`: Nome do supermercado.
- `validade`: Data da oferta.
- `expira_em`: TTL automático (7 dias por padrão).

### 📂 Coleção `/supermercados`
- `nome`: Nome da unidade.
- `rede`: Grupo empresarial.
- `tipo_extracao`: Metodologia (IA vs API).

## 3. Deduplicação

Utilizamos **Índices Compostos** no Firestore para evitar que o mesmo produto tenha ofertas duplicadas no mesmo dia para a mesma loja.
