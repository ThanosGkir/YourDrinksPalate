# 🥃 YourDrinksPalate — A Spirit & Cocktail Recommender & Taste Predictor

**YourDrinksPalate** is an interactive mobile application mockup designed to help users discover neat spirits (straight drinks), craft cocktails, and alcohol-free (0% ABV) serves tailored to their personal taste profile, while predicting how much they will enjoy any bottle or drink before ordering.

## 🌟 Novelty & Core Value Proposition

Existing beverage apps focus either on static recipe catalogs (e.g., Cocktail Flow) or crowdsourced wine/beer ratings (e.g., Vivino, Untappd). **YourDrinksPalate** bridges the gap between neat spirits, mixed cocktails, and zero-proof options by modeling—and continuously adapting—the user's sensory palate across **5 distinct flavor dimensions**:

1. **Sweetness** (Rich / Caramel)

2. **Acidity / Citrus** (Crisp / Tart)

3. **Bitterness** (Amaro / Oak Tannin)

4. **Smokiness / Peat** (Charred Oak / Smoke)

5. **Herbal & Botanical** (Spice / Anise)

## 🧠 Course Functional Requirements Covered

### 1. Recommender System (Tab 1: Taste Profile & Tab 2: Discover)

* **30-Second Quick Taste Quiz & 5-Level Intensity Scale:** Users can set up their profile in seconds via a 3-question everyday taste quiz  or fine-tune each flavor using an intuitive **5-level intensity scale** (*None, Light, Medium, Strong, Intense*) and Quick Styles, visualized live on a 5-axis SVG radar chart.

* **Hybrid Similarity Matching (`% Match` & `Est. ★`):** The recommender engine compares the user's effective 5D taste profile against a curated dataset of **15 beverages** (6 Neat Spirits, 6 Craft Cocktails, and 3 Alcohol-Free 0% ABV drinks) using a calibrated Cosine Similarity and proximity blend to compute a real-time **Match Percentage (`% Match`)** and **Estimated Enjoyment Score (`1.0–5.0 ★`)**.

* **Collapsible Multi-Dimensional Filters & Live Search:**

  * **Instant Search Bar:** Search across drink names, tasting notes, ingredients, bases, and occasions in real time.

  * **Collapsible Filters Drawer:** Keeps the `#1 Top Pick` visible above the fold while displaying active filter chips and quick-scroll desktop arrow controls (`‹` / `›`) + mouse-wheel support.

  * **Drink Format & Spirit Base:** Filter by *All*, *Neat Spirits* , or *Cocktails*, and across *Whisky, Rum, Tequila/Mezcal, Gin, Vodka, Tsipouro,* and *Zero-Proof Botanical*.

  * **Alcohol Strength (ABV) & Occasion:** Filter by *Alcohol-Free (0%)*, *Light (<22%)*, *Medium (22–39%)*, or *High (40%+)*, as well as *Summer & Refreshing*, *Aperitivo*, *After-Dinner Sipper*, *Bold & Night Out*, and *Saved Only*.

* **Full At-a-Glance Card Details:** Every drink card in the ranked list displays tasting notes, key ingredients, ABV%, occasion badges, quick rating stars, and favorite toggles directly without extra clicks.

### 2. Predictive Model & Closed-Loop Learning (Tab 3: Taste Predictor)

* **Personal Taste Rating Predictor (`1.0 – 5.0 ★`) & Smart Alternatives:** Before ordering an unfamiliar spirit or cocktail, the model predicts the user's enjoyment score, displays a **Dual Radar Comparison** (*Your Profile* vs. *Drink Profile*) with a **Flavor-by-Flavor Breakdown**, and automatically recommends a better-matching alternative when a drink scores low (`< 3.2★`).

* **"What-If" Serving Style Simulator:** Users can dynamically test how changing the serving style (*Neat / Straight*, *On the Rocks*, *+ Citrus Twist*, *Splash of Water*) alters bitterness, smoke, and citrus acidity—updating the **Predicted Score (`★`)** in real time.

* **Favorites, Ratings & Plain-English Profile Learning:** Users can save favorite drinks (`♥`) and log personal ratings (`1–5 ★`), with full state persistence (profile levels, quiz answers, favorites, and ratings) via `localStorage`. High-rated and saved drinks dynamically refine the user's taste profile, overlaying the learned shift on the radar chart and explaining in plain language what changed.

* **Built-In Score & Stars Guide (`? Guide`):** An interactive in-app guide clearly distinguishes `% Match` (flavor similarity), `Predicted ★` (pre-order enjoyment forecast), and `Your Rating ★` (personal feedback that trains the recommender).

## 🚀 How to Run the Interactive Mockup
1. Clone or download this repository.
2. Open `YourDrinksPalate_InteractiveMobileMockup.html` directly in any modern web browser (Chrome, Safari, Firefox, Edge). No build step or external server is required.
