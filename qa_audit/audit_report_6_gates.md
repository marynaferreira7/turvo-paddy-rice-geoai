# 📋 Relatório Auditado dos 6 Portões de Qualidade (`24/24 PASS`)

- **Projeto:** `turvo-paddy-rice-geoai` — Mapeamento de Arroz Irrigado em Escala de Talhão (`10 m`)
- **Recorte:** 7 municípios do Litoral Sul de Santa Catarina (`169.724,8 ha` territoriais, `EPSG:31982`)
- **Safra Mapeada:** `2025/2026` (`2025-09-01` a `2026-03-31`, `14` quinzenas)
- **Série Oficial de Referência:** `IBGE/PAM 2025` (Tabela 1612 — safra anterior, última consolidada pelo IBGE)
- **Amostra Rotulada:** `412` amostras consolidadas (`411` válidas após extração nos cubos: `206` arroz irrigado e `205` outros usos; `142` bloqueios não-agrícolas no Sanity Gate e `63` *hard negatives* no domínio ativo)
- **Veredito Global:** **`24/24 PASS`** (`0 WARN`, `0 FAIL`, `0` violações LGPD/IP)

---

## 1. Matriz Consolidada dos 6 Portões

| Portão | Check ID | Status | Evidência Auditada |
| :---: | :--- | :---: | :--- |
| **1** | `G1.1_CRS_VALIDITY` | **PASS** | `EPSG:31982` operacional e `EPSG:4674` nos encartes |
| **1** | `G1.2_TERRITORIAL_CONSERVATION` | **PASS** | `169.724,76 ha` territoriais (`erro 0,0001%`) |
| **1** | `G1.3_PARCELS_COUNT_MIN_AREA` | **PASS** | `2.885` talhões válidos (`área ≥ 0,25 ha`; `50.570,78 ha` vetorizados) |
| **1** | `G1.4_ZERO_OVERLAPS` | **PASS** | `0` sobreposições intramunicipais ou intermunicipais (`0,000000 m²`) |
| **2** | `G2.1_RASTER_GRID` | **PASS** | Grade unificada `5536 × 6985 px` a `10,0 m` |
| **2** | `G2.2_MASK_AND_BOUNDS` | **PASS** | Máscara AOI e envelope UTM perfeitamente alinhados |
| **2** | `G2.3_PIXEL_AREA_PARTITION` | **PASS** | Partição exaustiva com erro `0,0000 ha` (Raster `50.715,82 ha` × CSV × JSON) |
| **2** | `G2.4_ZARR_CUBES` | **PASS** | `7/7` cubos Zarr íntegros (`17` variáveis × `14` quinzenas) |
| **3** | `G3.1_BIOPHYSICAL_BOUNDS` | **PASS** | `p_arroz_mean ∈ [0,5234; 0,9688]`; declividade máxima `6,06° ≤ 7,5°` |
| **3** | `G3.2_SANITY_GATE_RETENTION` | **PASS** | `100%` retenção de arroz (`206/206`); `142` não-agrícolas bloqueados (encosta `52`, água/macrófita `47`, mata/urbano `126` — união `142`) |
| **3** | `G3.3_ABLATION_GAIN` | **PASS** | `-92,75%` em pixels isolados (`0,069% → 0,005%`) mantendo `Macro-F1 = 0,9878` |
| **3** | `G3.4_WATER_EXCLUSION` | **PASS** | Sobreposição com hidrografia oficial de apenas `0,0043%` (`< 0,5%`) |
| **4** | `G4.1_CROSS_RECONCILIATION` | **PASS** | `50.715,82 ha` GeoAI vs. `58.258,0 ha` IBGE/PAM 2025 (`2.885` talhões, `0` overlaps) |
| **4** | `G4.2_PAM_PARITY_MATH` | **PASS** | `R² linear = 0,9816`, `R² (1:1) = 0,8339`, `MAE = 1.077,45 ha`, `desvio = -12,95%` |
| **4** | `G4.3a_BLOCK_MANIFEST_SYNC` | **PASS** | `spatial_block_size_m = 2500 m` sincronizado em `7/7` manifestos |
| **4** | `G4.3b_QGIS_BASE_SYNC` | **PASS** | `0` artefatos legados órfãos |
| **4** | `G4.4_LGPD_AND_IP_HYGIENE` | **PASS** | `0` exposições de CPF, CNPJ, CAR não mascarado ou shapefiles brutos |
| **5** | `G5.1_FIGURES_300DPI` | **PASS** | `8` pranchas `3507 × 2480 px` (`300 DPI`), paridade PNG e `3` painéis JPG |
| **5** | `G5.2_QGZ_LAYOUTS_SYNC` | **PASS** | Layouts Regional e Atlas sincronizados com métricas e contagens finais |
| **5** | `G5.3_QGZ_SOURCES_AND_BASEMAPS` | **PASS** | `keepLayerSet = True` travado; `0` basemaps proprietários ativos |
| **6** | `G6.1_FEATURE_BLACKLIST_AND_MODELS` | **PASS** | `100` atributos (`63%` invariantes), `5` folds sincronizados, `0` coordenadas/IDs |
| **6** | `G6.2_SPATIAL_CV_DISJOINTNESS` | **PASS** | `412` amostras consolidadas (`411` em CV), `340` blocos (`172` ocupados), `max_folds/bloco = 1`, `multi_fold_parcels = 0` |
| **6** | `G6.3_LOMO_ZERO_SHOT` | **PASS** | `7` municípios (`411` amostras): `Macro-F1 = 0,9903`, pior município `= 0,9746` (`≥ 0,90`) |
| **6** | `G6.4_TEMPORAL_WINDOW_CONTRACT` | **PASS** | Janela `[2025-09-01, 2026-03-31]` validada em `7/7` cubos (`14` quinzenas) |

---

## 2. Reconciliação Municipal (GeoAI 10 m — Safra 2025/2026 vs. IBGE/PAM 2025)

| Código IBGE | Município | GeoAI Líquido (ha) | IBGE/PAM 2025 (ha) | Desvio (ha) | Desvio (%) | Talhões | Sobreposições |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `4218806` | Turvo - SC | `10.675,31` | `11.850,0` | `-1.174,69` | `-9,91%` | `447` | `0` |
| `4210803` | Meleiro - SC | `10.011,63` | `10.975,0` | `-963,37` | `-8,78%` | `486` | `0` |
| `4205456` | Forquilhinha - SC | `8.216,53` | `9.750,0` | `-1.533,47` | `-15,73%` | `633` | `0` |
| `4211603` | Nova Veneza - SC | `7.802,08` | `8.900,0` | `-1.097,92` | `-12,34%` | `469` | `0` |
| `4208708` | Jacinto Machado - SC | `7.044,45` | `8.056,0` | `-1.011,55` | `-12,56%` | `484` | `0` |
| `4201406` | Araranguá - SC | `3.990,95` | `5.527,0` | `-1.536,05` | `-27,79%` | `230` | `0` |
| `4205191` | Ermo - SC | `2.974,87` | `3.200,0` | `-225,13` | `-7,04%` | `136` | `0` |
| — | **Total (7 municípios)** | **`50.715,82`** | **`58.258,0`** | **`-7.542,18`** | **`-12,95%`** | **`2.885`** | **`0`** |

---

## 3. Estudo de Ablação Multi-Sensor & Pós-Processamento

| Variante | Macro-F1 (OOF) | ROC-AUC (OOF) | Speckle 3×3 (%) | Pixels Isolados (%) |
| :--- | :---: | :---: | :---: | :---: |
| `Pixel_Raw` | `0,9878` | `0,9981` | `0,387%` | `0,069%` |
| `Optical_Only_Guided` | `0,9854` | `0,9987` | `0,167%` | `0,008%` |
| `SAR_Only_Guided` | `0,9684` | `0,9942` | `0,201%` | `0,007%` |
| **`Full_MultiSensor_Guided` (Final)** | **`0,9878`** | **`0,9989`** | **`0,159%`** | **`0,005%`** |

---

## 4. Notas de Fronteira Metodológica da Auditoria

- **Escopo das Métricas de CV (*Olofsson et al.*, 2014):** `Spatial Block CV (0,9878)` e `LOMO-CV (0,9903)` avaliam a separabilidade fora da amostra sobre os `411` pontos válidos do conjunto rotulado (`412` consolidados; média de `~59` pontos/município, variando de `31` em Ermo a `87` em Araranguá). Essas métricas não substituem uma avaliação probabilística estratificada independente ajustada por área do mapa final.
- **Defasagem Temporal (`Safra 2025/2026` vs. `IBGE/PAM 2025`):** A comparação municipal utiliza a última série consolidada publicada pelo IBGE (safra anterior), incorporando ruído interanual de área plantada.
- **Decomposição do Desvio em Araranguá (`-27,79%`):** Combina exclusão de áreas não produtivas, defasagem declaratória/temporal da PAM e potencial erro de omissão residual em bordas costeiras fragmentadas.
- **Regime Pré-Germinado:** O classificador apoia-se na assinatura de lâmina d'água em Out–Nov (`SAR VH/VV` + `MNDWI/LSWI`), exigindo recalibração para arroz irrigado em solo seco (*cultivo mínimo*) ou janelas fenológicas deslocadas.
