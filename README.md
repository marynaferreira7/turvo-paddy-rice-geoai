# 🌾 Mapeamento de Arroz Irrigado em Escala de Talhão (10 m) — Litoral Sul de Santa Catarina

![Macro-F1 LOMO-CV](https://img.shields.io/badge/Macro--F1%20LOMO--CV-0.99-059669?style=flat-square)
![QA/QC](https://img.shields.io/badge/QA%2FQC-24%2F24%20PASS-16A34A?style=flat-square)
![PyQGIS](https://img.shields.io/badge/PyQGIS-3.44-589632?style=flat-square)
![CRS](https://img.shields.io/badge/CRS-EPSG%3A31982-0284C7?style=flat-square)

Mapeamento de **área líquida efetiva** em escala de talhão (`10 m`) para o Polo Arrozeiro do Litoral Sul de Santa Catarina (**safra 2025/2026**): **`50.715,8 ha`** em **`2.885` talhões** contíguos (`7` municípios, `169.724,8 ha` territoriais), **expurgando `7.542,2 ha` (`-12,95%`)** de superfícies não produtivas frente à área bruta de referência (`58.258,0 ha`, IBGE/PAM 2025 — safra anterior). O produto é voltado à **auditoria de área plantada**, **subscrição de seguro rural** e **regulação de sinistros**, entregando polígonos sem sobreposição (`0,0000 m²`) auditados por `24/24` contratos de qualidade.

A solução operacional combina **fusão multi-sensor (SAR Sentinel-1 RTC + Óptico Sentinel-2 L2A + COP-DEM 30 m)**, validação espacial livre de vazamento (*Spatial Block CV* + *Leave-One-Municipality-Out Zero-Shot* sobre `411` amostras válidas de um conjunto de `412` consolidadas), pós-processamento com **Guided Filter**, vetorização com **topologia planar limpa (`EPSG:31982`)** e geração automatizada de **8 pranchas cartográficas ABNT/IBGE (300 DPI)** via PyQGIS *headless*.

---

## 📊 Resumo Executivo dos Resultados (Auditados)

| Indicador | Resultado Auditado | Referência / Contrato |
| :--- | :---: | :--- |
| **Área Líquida Mapeada (GeoAI 10 m)** | **`50.715,8 ha`** | `58.258,0 ha` (IBGE/PAM 2025 — Tabela 1612, safra anterior) |
| **Desvio Regional vs. IBGE/PAM** | **`-12,95%` (`-7.542,2 ha`)** | Proxy regional líquido × bruto (PAM 2025, safra anterior) |
| **Paridade Municipal (IBGE/PAM)** | **`R² linear = 0,982` \| `R² (1:1) = 0,834`** | `MAE = 1.077,5 ha` (7 municípios) |
| **Spatial Block CV (2.500 m, sem vazamento)** | **`Macro-F1 = 0,9878`** | `411` amostras válidas (`412` consol.), `340` blocos, `0` talhões partidos |
| **LOMO-CV Zero-Shot (7 municípios)** | **`Macro-F1 = 0,9903`** | `411` amostras (`~59/mun.`), pior município: **`0,9746`** (`≥ 0,90`) |
| **Base Vetorial de Talhões** | **`2.885` talhões** | `0` sobreposições (`0,0000 m²`), `área ≥ 0,25 ha` |
| **Auditoria Hermética (6 Portões)** | **`24/24 PASS`** | `0 WARN`, `0 FAIL`, `0` vazamentos LGPD/IP |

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

> **Nota agronômica sobre os desvios:** Todos os 7 municípios apresentam viés negativo sistemático ao contrastar **área líquida efetiva a 10 m** (excluindo taipas, canais de irrigação/drenagem e carreadores internos) contra a **área bruta declarada** da IBGE/PAM 2025 (série municipal consolidada da safra anterior). Em *Araranguá (-27,8%)*, a planície costeira mais fragmentada por cordões arenosos, lagoas e expansão periurbana amplia o afastamento relativo, combinando exclusão de corpos d'água, defasagem declaratória/temporal e possível omissão residual (ver [Limitações Metodológicas](#️-limitações-metodológicas--fronteiras-de-generalização)).
>
> **Impacto em Crédito de Custeio e Seguro Rural (enquadramento regulatório):** No crédito rural oficial (**SNCR/MCR 2-1 / SICOR**), no **Proagro** e no **PSR**, a contratação **não** utiliza a estatística municipal da IBGE/PAM, e sim o **polígono geodésico da gleba (SIRGAS 2000)** declarado pelo mutuário ou segurado. Neste estudo, o contraste regional entre a área líquida mapeada a `10 m` (`50.715,8 ha`) e a área bruta de referência IBGE/PAM 2025 (`58.258,0 ha`, diferença de **`-7.542,2 ha` / `-12,95%`**, chegando a `-27,8%` em Araranguá) atua exclusivamente como **proxy empírico** do risco de superestimação da área financiável e segurada quando glebas são vetorizadas pelo **perímetro externo** — englobando taipas, canais de irrigação/drenagem, carreadores e corpos d'água — em vez da área líquida efetivamente cultivada. Ao isolar apenas a lâmina produtiva sem sobreposição de polígonos, a metodologia oferece base geodésica auditável para mitigar distorções na subscrição e subsidiar a regulação de sinistros.

---

## ⚙️ Arquitetura do Pipeline Multi-Sensor

1. **Cubos Espaço-Temporais Cloud-Native (`Zarr`):**
   * `7` cubos municipais alinhados em grade exata de `10 m` (`EPSG:31982`, `5536 × 6985 px`), cobrindo a janela fenológica completa da safra **`2025-09-01` a `2026-03-31`** (`14` quinzenas × `17` variáveis físicas de Sentinel-1 RTC, Sentinel-2 L2A, COP-DEM e WorldCover).
2. **Sanity Gate Biofísico & *Hard Negative Mining*:**
   * Filtro biofísico-topográfico de planície aluvial com **`100%` de retenção** das amostras de arroz (`206/206`) e bloqueio imediato de `142` pontos não-agrícolas (união de encostas íngremes [`52`], água/macrófitas [`47`] e mata perene/urbano [`126`]), restringindo o classificador aos `63` negativos difíceis no domínio ativo de várzea.
   * **Separação Arroz × Soja em Várzea:** conjunto rotulado de `412` amostras consolidadas (`411` válidas na modelagem: `206` arroz irrigado e `205` outros usos), incluindo *hard negative mining* explícito de **soja cultivada em rotação em terras baixas** — cultura que compartilha relevo plano e pico vegetativo de verão (Jan–Fev), sendo discriminada fisicamente pela assinatura de lâmina d'água pré-germinada no SAR (`VH`/`VV`) e `MNDWI`/`LSWI` em Out–Nov.
3. **Classificação Multi-Sensor (`LightGBM`) & Pós-Processamento (`Guided Filter`):**
   * `100` atributos espectrais, SAR e topográficos (`63%` invariantes fenológicos; `elevation_rel` normalizada; **zero** coordenadas geográficas ou códigos administrativos).
   * Suavização guiada (*Guided Filter*) sobre a superfície probabilística contínua antes da binarização e vetorização regularizada com recorte estrito aos limites municipais oficiais do IBGE.
4. **Motor Cartográfico Headless (`PyQGIS 3.44 LTR`):**
   * Geração automatizada de **8 pranchas A4 300 DPI** (`1` Regional + `7` Atlas Municipais), com grade UTM, escalas redondas, encartes Brasil/SC com distinção terra–oceano–fronteira e projeto `Turvo.qgz` auditado em caixa-branca.

---

## 🧪 Rigor Estatístico, Anti-Leakage e Ganho de Engenharia

### Validação Espacial Independente (`411` amostras válidas / `412` consolidadas)
* **Spatial Block CV (`2.500 m × 2.500 m`):** agrupamento via **componentes conexas (Union-Find)** unindo blocos adjacentes cortados pela mesma várzea contínua, garantindo simultaneamente `max_folds/bloco = 1` e **`multi_fold_parcels = 0`** (conforme Roberts et al., 2017) → **`Macro-F1 OOF = 0,9878`** (avaliado sobre o conjunto curado de `411` amostras válidas: `206` arroz e `205` outros usos).
* **Leave-One-Municipality-Out (`LOMO-CV Zero-Shot`):** treino em 6 municípios e inferência cega no 7º município inédito → **`Macro-F1 Global = 0,9903`** com piso mínimo de **`0,9746`** no município mais desafiador (`Araranguá`, `n = 87`; média de `~59` pontos/município, não equivalente à acurácia ajustada por área — ver [Limitações Metodológicas](#️-limitações-metodológicas--fronteiras-de-generalização)).

### Impacto do Pós-Processamento (*Guided Filter*)

| Etapa do Pipeline Multi-Sensor | Macro-F1 (OOF) | Speckle 3×3 (%) | Pixels Isolados (%) | Redução de Ruído |
| :--- | :---: | :---: | :---: | :---: |
| Classificação Bruta (`Pixel_Raw`) | `0,9878` | `0,387%` | `0,069%` | — |
| **Fusão Multi-Sensor + Guided Filter (Final)** | **`0,9878`** | **`0,159%`** | **`0,005%`** | **`-92,75%`** |

---

## 🛡️ Auditoria Contratual Hermética (`24/24 PASS`)

Todos os artefatos matriciais, vetoriais, estatísticos e cartográficos passam por uma suíte automatizada de **6 portões (`24` verificações)** antes da publicação. A especificação dos contratos e o relatório auditado completo (sanitizado) estão disponíveis publicamente em [`qa_audit/`](qa_audit/README.md) ([`contracts_spec.yaml`](qa_audit/contracts_spec.yaml), [`audit_report_6_gates.md`](qa_audit/audit_report_6_gates.md) e [`audit_report_6_gates.json`](qa_audit/audit_report_6_gates.json)):

1. **Gate 1 — Geodesia & Topologia Planar:** `EPSG:31982`, conservação territorial (`erro 0,0001%`), `2.885` talhões (`≥ 0,25 ha`), **`0` sobreposições (`0,000000 m²`)**.
2. **Gate 2 — Alinhamento Matricial & Cubos Zarr:** `7/7` cubos íntegros, partição exata de pixels (`erro 0,0000 ha` entre Raster, CSV e JSON).
3. **Gate 3 — Coerência Biofísica:** `p_arroz_mean ∈ [0,5234; 0,9688]`, `declividade máxima = 6,06° (≤ 7,5°)`, `100%` retenção no Sanity Gate, `-92,75%` em pixels isolados, sobreposição com hidrografia de apenas `0,0043%`.
4. **Gate 4 — Governança & Paridade IBGE/PAM:** reconciliação cruzada exata, `0` artefatos legados e `0` exposições LGPD/IP.
5. **Gate 5 — Auditoria Caixa-Branca Cartográfica (`300 DPI` & `.qgz`):** `8` pranchas `3507×2480 px`, `keepLayerSet` travado, `0` basemaps proprietários ativos nos layouts.
6. **Gate 6 — Integridade de ML & Anti-Leakage:** `100` features validadas, `multi_fold_parcels = 0`, `LOMO-CV = 0,9903` (`min = 0,9746`).

---

## ⚠️ Limitações Metodológicas & Fronteiras de Generalização

Para transparência técnica e interpretação rigorosa dos resultados em contextos de auditoria e risco agrícola, registram-se quatro fronteiras metodológicas explícitas:

1. **Escopo da Validação Amostral (`412` pontos vs. *Olofsson et al.*, 2014):** As métricas de `Spatial Block CV` (`Macro-F1 = 0,9878`) e `LOMO-CV Zero-Shot` (`Macro-F1 = 0,9903`) medem a capacidade discriminativa fora da amostra sobre o conjunto rotulado curado (`412` amostras consolidadas; `411` válidas após extração nos cubos — `206` de arroz e `205` de outros usos, com `63` *hard negatives* de várzea, incluindo soja em rotação) em `169.724,8 ha`. Elas **não substituem** uma estimativa de acurácia global e intervalos de incerteza ajustados por área obtidos via amostragem probabilística estratificada independente pós-classificação (*Good Practices* de Olofsson et al., 2014). Além disso, o fato de o `LOMO-CV` superar marginalmente o `Spatial Block CV` reflete a variância esperada de um conjunto moderado por município (média de `~59` pontos/município, variando de `31` em Ermo a `87` em Araranguá), no qual cada fold de treino retém ~`85%` da base.
2. **Defasagem Temporal da Referência Oficial (`Safra 2025/2026` vs. `IBGE/PAM 2025`):** Os cubos espaço-temporais mapeiam a safra **`2025/2026`** (`2025-09-01` a `2026-03-31`), enquanto a reconciliação oficial utiliza a última série municipal consolidada publicada pelo IBGE (**PAM 2025 — Tabela 1612**, referente à safra anterior, uma vez que a PAM 2026 ainda não foi divulgada). Assim, o desvio regional (`-12,95%`) e os desvios municipais incorporam ruído natural de variação interanual de área plantada somado à diferença geométrica entre área líquida e área bruta.
3. **Decomposição do Desvio em Araranguá (`-27,8%`):** O afastamento mais acentuado em Araranguá (`3.990,9 ha` GeoAI vs. `5.527,0 ha` IBGE/PAM 2025) não deve ser atribuído exclusivamente à exclusão física de taipas, canais e corpos d'água ou à defasagem declaratória/temporal da PAM. Por tratar-se de uma planície costeira mais fragmentada por cordões arenosos, lagoas e bordas periurbanas, uma parcela do desvio pode refletir **erro de omissão residual** em quadras pequenas, bordas mistas ou polígonos abaixo do corte mínimo vetorial (`< 0,25 ha`).
4. **Especificidade do Sistema Pré-Germinado & Janela Fenológica:** A separação física entre arroz irrigado e culturas de rotação em várzea (como soja) depende diretamente da assinatura de lâmina d'água inicial (**Out–Nov**) captada por SAR (`VH`/`VV`) e índices ópticos de umidade (`MNDWI`/`LSWI`). Consequentemente, a transferência direta (*zero-shot*) do modelo restringe-se ao regime pré-germinado do litoral catarinense; sua aplicação em regiões de arroz irrigado semeado em solo seco (*cultivo mínimo*, típico de parte do RS) ou em safras com atraso severo de plantio por anomalia climática exige recalibração ou retreinamento para o novo calendário fenológico.

---

## 🔒 Propriedade Intelectual, Transparência Técnica & Escopo

Este repositório público adota o modelo de **transparência auditável (*glass-box QA/QC*) com proteção de propriedade intelectual**:

* **O que é público e verificável:** arquitetura do pipeline, reconciliação oficial IBGE/SIDRA, pranchas cartográficas finais (`300 DPI`) e a camada completa de auditoria em [`qa_audit/`](qa_audit/README.md) — contendo a especificação declarativa dos 24 contratos ([`contracts_spec.yaml`](qa_audit/contracts_spec.yaml)) e os relatórios sanitizados dos 6 portões em [Markdown](qa_audit/audit_report_6_gates.md) e [JSON](qa_audit/audit_report_6_gates.json).
* **O que permanece em ambiente privado (não publicado):** código-fonte proprietário do motor de ingestão, engenharia de atributos e treinamento (`src/`), pesos do modelo e bases amostrais brutas, preservando propriedade intelectual e conformidade integral com a LGPD.

**All Rights Reserved © 2026 Maryna Barbosa Ferreira.** É proibida a reprodução, redistribuição ou uso comercial sem autorização expressa.

---

## 👩‍💻 Autora

**Maryna Barbosa Ferreira**  
Engenheira Agrônoma (UFRRJ) | Especialista em Sensoriamento Remoto & GeoAI  
*Mapeamento agrícola em escala de talhão, pipelines Cloud-Native EO e cartografia automatizada.*
