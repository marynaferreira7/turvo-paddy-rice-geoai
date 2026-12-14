# 🌾 Mapeamento de Arroz Irrigado em Escala de Talhão (10 m) — Litoral Sul de Santa Catarina

![GeoAI](https://img.shields.io/badge/GeoAI-Sentinel--1%20%2B%20Sentinel--2%20%2B%20COP--DEM-059669?style=flat-square)
![Cartografia](https://img.shields.io/badge/Cartografia-PyQGIS%20ABNT%20300%20DPI-334155?style=flat-square)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-All%20Rights%20Reserved%20(Showcase)-64748B?style=flat-square)

Pipeline **GeoAI Cloud-Native** para mapeamento operacional em escala de talhão (`10 m`) de **arroz irrigado (sistema pré-germinado, safra 2025/2026)** em um bloco contínuo de **7 municípios do Litoral Sul de Santa Catarina** (*Turvo, Meleiro, Forquilhinha, Nova Veneza, Jacinto Machado, Araranguá e Ermo* — `169.724,8 ha` territoriais, `EPSG:31982`).

A solução combina **fusão multi-sensor (SAR Sentinel-1 RTC + Óptico Sentinel-2 L2A + COP-DEM 30 m)**, validação espacial livre de vazamento (*Spatial Block CV* + *Leave-One-Municipality-Out Zero-Shot*), pós-processamento com **Guided Filter**, vetorização com **topologia planar limpa** e geração automatizada de **8 pranchas cartográficas ABNT/IBGE (300 DPI)** via PyQGIS *headless*.

---

## 📊 Resumo Executivo dos Resultados

| Indicador | Resultado | Referência / Padrão |
| :--- | :---: | :--- |
| **Área Líquida Mapeada (GeoAI 10 m)** | **`50.715,8 ha`** | `58.258,0 ha` (IBGE/PAM 2025 — Tabela 1612) |
| **Desvio Regional vs. IBGE/PAM** | **`-12,95%`** | Faixa operacional esperada (`-10%` a `-15%`) |
| **Paridade Municipal (IBGE/PAM)** | **`R² linear = 0,982` \| `R² (1:1) = 0,834`** | `MAE = 1.077,5 ha` (7 municípios) |
| **Spatial Block CV (2.500 m, sem vazamento)** | **`Macro-F1 = 0,9878`** | `340` blocos, `0` talhões partidos entre folds |
| **LOMO-CV Zero-Shot (7 municípios)** | **`Macro-F1 = 0,9903`** | Pior município inédito: **`0,9746`** (`≥ 0,90`) |
| **Base Vetorial de Talhões** | **`2.885` talhões** | `0` sobreposições (`0,0000 m²`), `área ≥ 0,25 ha` |

---

## 🗺️ Destaques Cartográficos & Paridade Oficial

<p align="center">
  <img src="assets/prancha_01_regional_sul_sc.png" alt="Prancha 01 — Mapa Regional de Arroz Irrigado no Sul de SC (300 DPI)" width="96%"/>
  <br/>
  <em>Prancha 01/08 (PyQGIS ABNT A4 300 DPI): Mosaico contínuo de 2.885 talhões de arroz irrigado sobre relevo sombreado COP-DEM e hidrografia oficial.</em>
</p>

<details>
<summary><strong>📂 Ver Atlas Municipal Completo (Pranchas 02/08 a 08/08 — 300 DPI)</strong></summary>
<br/>

| Prancha | Município | Visualização |
| :---: | :--- | :---: |
| **02/08** | Araranguá - SC | <img src="assets/prancha_02_ararangua_sc.png" width="420"/> |
| **03/08** | Ermo - SC | <img src="assets/prancha_03_ermo_sc.png" width="420"/> |
| **04/08** | Forquilhinha - SC | <img src="assets/prancha_04_forquilhinha_sc.png" width="420"/> |
| **05/08** | Jacinto Machado - SC | <img src="assets/prancha_05_jacinto_machado_sc.png" width="420"/> |
| **06/08** | Meleiro - SC | <img src="assets/prancha_06_meleiro_sc.png" width="420"/> |
| **07/08** | Nova Veneza - SC | <img src="assets/prancha_07_nova_veneza_sc.png" width="420"/> |
| **08/08** | Turvo - SC | <img src="assets/prancha_08_turvo_sc.png" width="420"/> |

</details>

<br/>

<p align="center">
  <img src="assets/grafico_paridade_modelo_vs_pam.png" alt="Gráfico de Paridade Regional — GeoAI vs. IBGE/PAM 2025" width="76%"/>
  <br/>
  <em>Paridade municipal entre área líquida mapeada a 10 m (GeoAI) e área bruta declarada (IBGE/PAM 2025 — Tabela 1612).</em>
</p>

### Planilha de Reconciliação Municipal (GeoAI vs. IBGE/PAM 2025)

| Município | Área GeoAI (ha) | IBGE/PAM 2025 (ha) | Desvio (%) | Talhões |
| :--- | :---: | :---: | :---: | :---: |
| Turvo - SC | 10.675,3 | 11.850,0 | -9,9% | 447 |
| Meleiro - SC | 10.011,6 | 10.975,0 | -8,8% | 486 |
| Forquilhinha - SC | 8.216,5 | 9.750,0 | -15,7% | 633 |
| Nova Veneza - SC | 7.802,1 | 8.900,0 | -12,3% | 469 |
| Jacinto Machado - SC | 7.044,4 | 8.056,0 | -12,6% | 484 |
| Araranguá - SC | 3.990,9 | 5.527,0 | -27,8% | 230 |
| Ermo - SC | 2.974,9 | 3.200,0 | -7,0% | 136 |
| **Total (7 mun.)** | **50.715,8** | **58.258,0** | **-12,95%** | **2.885** |

> **Nota agronômica sobre os desvios:** Todos os 7 municípios apresentam viés negativo sistemático, fisicamente esperado ao contrastar **área líquida efetiva a 10 m** (excluindo taipas, canais de irrigação/drenagem e carreadores internos) contra a **área bruta declarada** da IBGE/PAM. Em *Araranguá (-27,8%)*, a planície costeira mais fragmentada por cordões arenosos, lagoas e expansão periurbana amplia o afastamento relativo devido à exclusão estrita de corpos d'água e à defasagem declaratória.

---

## ⚙️ Arquitetura do Pipeline Multi-Sensor

1. **Cubos Espaço-Temporais Cloud-Native (`Zarr`):**
   * `7` cubos municipais alinhados em grade exata de `10 m` (`EPSG:31982`, `5536 × 6985 px`), cobrindo a janela fenológica completa da safra **`2025-09-01` a `2026-03-31`** (`14` quinzenas × `17` variáveis físicas de Sentinel-1 RTC, Sentinel-2 L2A, COP-DEM e WorldCover).
2. **Sanity Gate Biofísico & *Hard Negative Mining*:**
   * Filtro topográfico de planície aluvial com **`100%` de retenção** das amostras de arroz (`206/206`) e bloqueio imediato de `142` pontos não-agrícolas em encostas.
   * **Separação Arroz × Soja em Várzea:** treinamento com `412` amostras incluindo *hard negative mining* explícito de **soja cultivada em rotação em terras baixas** — cultura que compartilha relevo plano e pico vegetativo de verão (Jan–Fev), sendo discriminada fisicamente pela assinatura de lâmina d'água pré-germinada no SAR (`VH`/`VV`) e `MNDWI`/`LSWI` em Out–Nov.
3. **Classificação Multi-Sensor (`LightGBM`) & Pós-Processamento (`Guided Filter`):**
   * `100` atributos espectrais, SAR e topográficos (`63%` invariantes fenológicos; `elevation_rel` normalizada; **zero** coordenadas geográficas ou códigos administrativos).
   * Suavização guiada (*Guided Filter*) sobre a superfície probabilística contínua antes da binarização e vetorização regularizada com recorte estrito aos limites municipais oficiais do IBGE.
4. **Motor Cartográfico Headless (`PyQGIS 3.44 LTR`):**
   * Geração automatizada de **8 pranchas A4 300 DPI** (`1` Regional + `7` Atlas Municipais), com grade UTM, escalas redondas, encartes Brasil/SC com distinção terra–oceano–fronteira e projeto QGIS padronizado.

---

## 🧪 Rigor Estatístico, Anti-Leakage e Ganho de Engenharia

### Validação Espacial Independente
* **Spatial Block CV (`2.500 m × 2.500 m`):** agrupamento via **componentes conexas (Union-Find)** unindo blocos adjacentes cortados pela mesma várzea contínua, garantindo simultaneamente `max_folds/bloco = 1` e **`multi_fold_parcels = 0`** (conforme Roberts et al., 2017) → **`Macro-F1 OOF = 0,9878`**.
* **Leave-One-Municipality-Out (`LOMO-CV Zero-Shot`):** treino em 6 municípios e inferência cega no 7º município inédito → **`Macro-F1 Global = 0,9903`** com piso mínimo de **`0,9746`** no município mais desafiador.

### Impacto do Pós-Processamento (*Guided Filter*)

| Etapa do Pipeline Multi-Sensor | Macro-F1 (OOF) | Speckle 3×3 (%) | Pixels Isolados (%) | Redução de Ruído |
| :--- | :---: | :---: | :---: | :---: |
| Classificação Bruta (`Pixel_Raw`) | `0,9878` | `0,387%` | `0,069%` | — |
| **Fusão Multi-Sensor + Guided Filter (Final)** | **`0,9878`** | **`0,159%`** | **`0,005%`** | **`-92,75%`** |

---

## ✅ Controle de Qualidade Automatizado (QA/QC)

Antes da exportação final, o pipeline executa verificações automatizadas garantindo:
* **Topologia planar limpa:** `0` sobreposições (`0,0000 m²`) entre os `2.885` talhões vetorizados e recorte estrito aos limites municipais oficiais do IBGE.
* **Reconciliação exata de áreas:** erro de `0,0000 ha` entre o raster classificado (`10 m`), tabelas consolidadas e os indicadores impressos nas pranchas cartográficas.
* **Integridade de ML e biofísica:** zero vazamento intra-talhão no *Spatial Block CV*, ausência de variáveis espaciais/administrativas, `p_arroz_mean ∈ [0,52; 0,97]`, `declividade ≤ 6,06°` e exclusão de corpos d'água (`0,0043%` de sobreposição residual).
* **Governança LGPD e IP:** nenhuma exposição de CAR, CPF/CNPJ ou basemaps proprietários nas entregas cartográficas.

---

## 🔒 Propriedade Intelectual & Escopo deste Repositório

Este repositório público atua como **portfólio técnico (*showcase*)**, apresentando arquitetura, métricas validadas, reconciliação oficial IBGE/SIDRA e pranchas cartográficas finais. O código-fonte proprietário (`src/`), modelos treinados e bases amostrais brutas permanecem em repositório privado.

**All Rights Reserved © 2026 Maryna Barbosa Ferreira.** É proibida a reprodução, redistribuição ou uso comercial sem autorização expressa.

---

## 👩‍💻 Autora

**Maryna Barbosa Ferreira**  
Engenheira Agrônoma (UFRRJ) | Especialista em Sensoriamento Remoto & GeoAI  
*Mapeamento agrícola em escala de talhão, pipelines Cloud-Native EO e cartografia automatizada.*
