# Consulta Automática de Multas — Baruk v2.0

Consulta multas de veículos em **16 portais** da Grande SP automaticamente via Playwright.

## Estrutura dos arquivos

| Arquivo | O que mexer aqui |
|---|---|
| `main.py` | Ponto de entrada, argumentos CLI, loop principal |
| `models.py` | Estrutura de dados de uma multa (campos) |
| `frota.py` | Leitura e validação do CSV da frota |
| `portais.py` | **Lista de portais** — adicionar/remover municípios aqui |
| `consultores.py` | Lógica de scraping de cada tipo de portal |
| `exportacao.py` | Formatação do CSV e Excel de saída |

## Como usar

```bash
# Instalar dependencias
pip install playwright openpyxl
python -m playwright install chromium

# Rodar
python main.py frota.csv
python main.py frota.csv --headless false   # abre o navegador na tela
python main.py frota.csv --delay 3          # aguarda 3s entre portais
```

## Formato do CSV da frota

```
Placa;RENAVAM;Modelo;Ativo
ABC1234;12345678901;Fiat Strada;Sim
XYZ5678;98765432100;VW Saveiro;Sim
```

## Portais suportados

| Portal | Tipo | Status |
|---|---|---|
| São Vicente | NDC | ✅ Automático |
| Osasco | NDC | ✅ Automático |
| Santo André | Sindata | ✅ Automático |
| Atibaia | Sindata | ✅ Automático |
| Diadema | ConsultaCidadao | ✅ Automático |
| São Caetano do Sul | ConsultaCidadao | ✅ Automático |
| Mogi das Cruzes | ConsultaCidadao | ✅ Automático |
| Mauá | Mobilidade Digital | ✅ Automático |
| São Bernardo do Campo | — | ⚠️ CAPTCHA — manual |
| Mauá (Cobrasin) | — | ⚠️ reCAPTCHA — manual |
| Guarulhos | — | ⚠️ Manual |
| Ferraz de Vasconcelos | — | ⚠️ Manual |
| Suzano | — | ⚠️ Manual |
| Poá | — | ⚠️ Manual |
| Campinas (EMDEC) | — | ⚠️ Manual |
| SENATRAN | — | ⚠️ Requer Gov.br |
