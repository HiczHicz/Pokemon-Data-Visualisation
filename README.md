# Pokémon Data Visualisation

**Quantifying the Rules of the Pokémon World — *Gotta Analyze 'Em All***

A collaborative data science project exploring Pokémon game statistics, evolution mechanics, Pokémon description keywords, Pokémon Trading Card Game (TCG) legality and card prices, and Nintendo stock performance.

The repository combines the full workflow: **data collection**, **data cleaning and merging** and **data visualization**.

## Repository Structure

```text
Pokemon-Data-Visualisation/
├── data/                      # Cleaned & raw CSV datasets
├── images/                    # Source Pokémon sprites and TCG card images
├── notebooks/
│   ├── data_prep/             # API ingestion, TCG web scraper, and data cleaning notebooks
│   └── visualizations/        # Analysis and chart generation notebooks
├── visualizations/            # Exported static charts (.png) and animations (.gif)
├── .gitignore
├── .pre-commit-config.yaml    
└── requirements.txt
```

## Data Collection & Cleaning Pipeline

Data collection and preprocessing live in `notebooks/data_prep/`, with output CSVs saved to `data/`:

* **TCG Price Scraper** (`[scrape_tcg_prices.ipynb]`): Uses `selenium`, `beautifulsoup4`, `requests`, and `schedule` to fetch Pokémon TCG card prices (Nov 2025 – Jan 2026) and export them to CSV.
* **Evolution API & Merging** (`[fetch_evolution_api.ipynb]`): Fetches evolution data from an external API to create `evolution_stage_map.csv` and `evolution_paths.csv`, normalizes Pokémon names to match `pokemon_data.csv`, and aggregates branching evolutions.
* **TCG** (`[clean_tcg_cards.ipynb]`): Prepares legality flags, banned card metadata.

## Visualizations


### Overview: Nintendo Stock History

#### 1. Nintendo (NTDOY) Stock Price History
Line chart of Nintendo's daily closing price in USD, highlighting the release of *Pokémon GO* (**6.07.2016**).
* **Key takeaways:** The *Pokémon GO* launch triggered an immediate spike from roughly ~$3.30–$3.50 to ~$7.40 USD.

![Nintendo (NTDOY) Stock Price History](visualizations/nintendo.png)


### Part One: World Created by Satoshi Tajiri

Analyzed across the **1,025 Pokémon** in the National Dex (9 generations, excluding regional forms), where 
`Total = HP + Attack + Defense + Sp. Atk + Sp. Def + Speed`.

#### 2. Frequent Keywords in Pokémon Descriptions
*Theme: Preferred Physical Appearance of Pokémon.* Word cloud masked with a Squirtle silhouette displaying the most frequent words across species descriptions.

![Frequent Keywords in Pokémon Descriptions](visualizations/pokemon_wordcloud.png)

#### 3. Type Distribution 
*Theme: Environmental Influence on Typing.* Stacked horizontal bar chart comparing **Primary** (blue) versus **Secondary** (red) type occurrences across all Pokémon types.
* **Key takeaways:** Water (~154 total; ~134 primary), Normal (~131 total), and Grass (~127 total) are the most common overall. **Flying** stands out sharply — appearing almost exclusively as a secondary type (~9 primary vs. ~100 secondary, ~109 total). Ice has the lowest total count (~48).

![Distribution of Primary and Secondary Types Across All Pokémon](visualizations/pokemon_types.png)

#### 4. Gender Distribution by Primary Type
*Theme: Gender Stereotypes.* Diverging horizontal bar chart showing the average Male/Female percentage per species by primary type.
* **Key takeaways:** **Fairy** is the most female-skewed type (~69% female), followed by Ice (~54%), Normal (~52%), and Ghost (~51%). Psychic, Bug, Dragon, and Steel sit close to 50/50. **Fire** and **Fighting** (~69% male each) and **Rock** (~65% male) show the strongest male skew.

![Average Gender Distribution of Pokémon by Primary Type](visualizations/pokemon_gender.png)

#### 5. Base Statistics Correlation Heatmaps
*Theme: Laws of Physics.* Six side-by-side correlation heatmaps covering `Height`, `Weight`, `HP`, `Attack`, `Defense`, `Attack Speed`, `Defense Speed`, and `Speed` for the **top 6 primary types**: Water, Normal, Grass, Fire, Psychic, and Bug.
* **Key takeaways:** `Height` and `Weight` correlate fairly strongly across Water, Normal, Grass, Fire, and Bug — **but not in Psychic**. Across most types, `Speed` shows the lowest values against bulk metrics (`Weight`, `Defense`, `HP`), reflecting a trade-off between speed and durability.

![Correlation Heatmap of Base Statistics for the Top 6 Pokémon Types](visualizations/pokemon_heatmap.png)

#### 6. Hierarchy of Power
*Theme: Hierarchy of Power.* Violin plots showing **Total Stats** distributions by primary type, sorted left-to-right by median strength.
* **Key takeaways:** **Bug** (median ~395), **Normal** (~418), and **Grass** (~420) sit at the bottom — though Normal has a narrow upper tail reaching past 700. **Dark** (~489), **Dragon** (~490, with heavy mass spanning 600–680), and **Steel** (highest median at ~500, no species below 300) lead the ranking.

![Hierarchy of Power: Pokémon Types](visualizations/pokemon_violin.png)

#### 7. Evolution and Dual Typing Sankey
*Theme: Relation of Dual Typing to Evolution Stage.* Plotly Sankey diagram tracking all **541 Stage 1 Pokémon** through dual typing and evolution availability up to Stage 3. 
* **Key takeaways:**
  * Stage 1 starts balanced: `258` dual-type (~47.7%) vs. `283` single-type (~52.3%).
  * `340` Stage 1 Pokémon can evolve into Stage 2 (`201` do not); single-type Stage 1 Pokémon advance to Stage 2 more frequently than dual-type ones.
  * At Stage 2, typing stays nearly even (`176` dual-type vs. `164` single-type).
  * Only `116` Stage 1 lines (~21.4%) reach Stage 3 (`425` stop earlier), where dual typing dominates (`80` dual-type, ~69.0%, vs. `36` single-type).

![Evolution and Dual Typing of Stage 1 Pokémon](visualizations/pokemon_evolution_sankey.png)


### Part Two: Trading Card Game

#### 8. Card Legalities by Generation
*Theme: Quantifying the Differences Between Formats.* Animated waffle chart stepping through generations, comparing playable card pools across **Standard Legal**, **Expanded Legal**, and **Unlimited Legal**.
* **Key takeaways:** Shows how format rotation keeps competitive play fresh — older sets (such as First Generation) remain playable in **Unlimited** while shrinking in Expanded and Standard.

![Legalities by Generations](https://github.com/HiczHicz/Pokemon-Data-Visualisation/blob/main/visualizations/tcg_legality_by_generations.gif?raw=true)

#### 9. Analytics of Banned Cards
*Theme: Principles of Card Banning.* Dual-panel breakdown of banned cards (**Expanded: 39**, **Unlimited: 6**) by generation and card supertype.
* **Key takeaways:** Most cards leave competitive play through rotation rather than bans. Bans cluster in the **Sixth** and **Seventh** generations. By supertype, **Trainer** cards account for over half of all bans, outnumbering Pokémon cards.

![Analytics of Banned Cards](visualizations/tcg_banned_cards.png)

#### 10. Most Expensive Cards Price History
*Theme: TCG Stock Market Rules.* USD price tracker (**25.11.2025 – 07.01.2026**) built from the scheduled scraper, plotting the single **Most Expensive Card** (solid line; color changes whenever a new card leads) against the **Top 15 Mean Price**, annotated with some card artwork.
* **Key takeaways:** While the Top 15 average held fairly steady between ~$92 and ~$109 USD, the #1 card swung sharply from $200 USD down to ~$103–$106, rebounded to ~$125 and ~$144, and settled near ~$104 USD in early Jan 2026.

![Price History: The Most Expensive Pokémon Cards](visualizations/tcg_card_prices.png)

## Tech Stack

* **Data Processing:** `pandas`, `numpy`
* **Data Collection & Scraping:** `requests`, `beautifulsoup4`, `selenium`, `tqdm`, `schedule`, `yfinance`
* **Visualization & Export:** `matplotlib`, `seaborn`, `plotly`, `kaleido>=1.0.0`, `wordcloud`, `Pillow`
* **Tooling & Environment:** Jupyter Notebook (`ipython`), `pre-commit`

## Team & Contributions

| Team Member | Responsibilities & Deliverables |
| :--- | :--- |
| `[@agens-a]` | TCG card price scraper (`selenium`, `beautifulsoup4`, `schedule`), `tcg_card_prices` visualization |
| `[@HiczHicz]` | Evolution API pipeline (`evolution_stage_map.csv`, `evolution_paths.csv`), data cleaning & name normalization |
| `[@HiczHicz]` | Nintendo stock data & chart (`yfinance`, `nintendo_stock_price`) |
| `[@HiczHicz]` & `[@queenpanterin123]` | Pokémon stats & text visualizations (`pokemon_types`, `pokemon_gender`, `pokemon_heatmap`, `pokemon_violin`, `pokemon_wordcloud`) |
| `[@agens-a]` | TCG legality & banned cards analysis (`tcg_banned_cards`, `tcg_legality_by_generations.gif`) |
| `[@agens-a]` | Repository structure, `.gitignore`, `requirements.txt`, `pre-commit` setup, `README.md` |

## Data Sources

- **Pokémon Base Stats (`pokemon_data.csv`):** [Kaggle — Pokémon Stats (1025 Pokémons)](https://www.kaggle.com/datasets/guavocado/pokemon-stats-1025-pokemons)
- **Pokémon Descriptions & Sprites (`compressed_captions.xlsx`, `images/pokemon_images/`):** [Kaggle — Images and Descriptions of All 1025 Pokémon](https://www.kaggle.com/datasets/anshumaantanwar/images-and-descriptions-of-all-1025-pokemon?select=images)
- **Pokémon Evolution API Data (`evolution_stage_map.csv`, `evolution_paths.csv`):** [PokéAPI](https://pokeapi.co/) — fetched via custom script in `api.ipynb`
- **Word Cloud Mask (`canva3.png`):** Edited in Canva based on [PNGitem — Squirtle Silhouette Clipart](https://www.pngitem.com/pimgs/m/136-1360310_squirtle-whos-that-pokemon-clipart-png-download-whos.png)
- **Nintendo Stock Data (`NTDOY`):** Yahoo Finance via `yfinance`
- **Pokémon TCG Card Prices (`tcg_card_prices.csv`):** Scraped from PokemonCardPrices.io — Top 100 Pokémon Cards (this site do not longer exist)
- **Pokémon TCG Full Card Dataset (`tcg_cards_raw.csv` → cleaned `tcg_cards_clean.csv`):** [Kaggle — Pokémon TCG All Cards (1999–2023)](https://www.kaggle.com/datasets/adampq/pokemon-tcg-all-cards-1999-2023?select=pokemon-tcg-data-master+1999-2023.csv)
- **Individual TCG Card Artwork (TCGplayer):**
  - [Krookodile — Dragons Exalted](https://www.tcgplayer.com/product/86544/pokemon-dragons-exalted-krookodile?Language=English)
  - [Dark Porygon2 — Neo Destiny](https://www.tcgplayer.com/product/84640/pokemon-neo-destiny-dark-porygon2?Language=English)
  - [Rayquaza C — Supreme Victors](https://www.tcgplayer.com/product/88639/pokemon-supreme-victors-rayquaza-c?Language=English)
