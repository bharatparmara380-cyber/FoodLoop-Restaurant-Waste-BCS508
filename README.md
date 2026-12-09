# FoodLoop AI: Intelligent Restaurant Food Waste Prevention & Dynamic Surplus Rescue Network

> **Academic Course:** Environmental Studies and E-Waste Management (Subject Code: **BCS508**)  
> **Target Department:** Department of Information Science & Engineering / Computer Science & Engineering (Sem V)  
> **Student Assignment:** Design a Digital Solution for an Environmental Problem  
> **Selected Problem:** Food Waste from Commercial Restaurants, Banquets, and Food Businesses  

---

## 1. Problem Context & Environmental Urgency
Commercial food establishments, restaurants, and catering banquets discard millions of tonnes of perfectly edible cooked food every year due to erratic demand, over-preparation, and lack of real-time redistribution logistics.

This triggers profound environmental and social impacts:
1. **Potent Methane ($CH_4$) Landfill Emissions:** When organic food waste decomposes in municipal landfills without oxygen, it generates methane, a greenhouse gas 28 times more potent than carbon dioxide in trapping atmospheric heat over a 100-year window.
2. **Squandered Natural Resources (Virtual Water & Energy):** Agriculture consumes 70% of global freshwater. Discarding 1 kg of cooked food squanders an average of 1,500 to 2,500 litres of embedded freshwater, in addition to the diesel, synthetic fertilizers, electricity, and land used in production.
3. **Severe Soil & Groundwater Leachate:** Massive food heaps in open dump-yards produce highly acidic, organic-rich leachate that acidifies topsoil and contaminates regional groundwater aquifers.
4. **The Hunger-Waste Paradox:** Vast quantities of nutrient-dense food are dumped into garbage bins while millions in urban slums, shelter homes, and orphanages face acute nutritional insecurity.

---

## 2. The Digital Solution: FoodLoop AI Architecture
**FoodLoop AI** implements a two-fold cyber-physical solution:
- **Level 1 (Source Reduction):** AI Machine Learning demand forecasting model directly integrated into restaurant Kitchen Display Systems (KDS) and inventory ERPs to prevent batch over-preparation.
- **Level 2 (Dynamic Rescue & Safe Redistribution):** IoT smart insulated containers with temperature and spoilage gas monitoring coupled with dynamic multi-stop routing to safely deliver surplus food to verified charities before the FSSAI 4-hour microbial safety deadline.
- **Level 3 (Circular Economy Diversion):** Automatic routing of inedible kitchen scraps to localized anaerobic bio-methanation plants, yielding clean cooking biogas and organic bio-fertilizer.

---

## 3. Workflow Pipeline: Input $\rightarrow$ Processing $\rightarrow$ Output

```
+------------------------------------------------------------------------------------------+
|                                    1. INPUT DATA                                         |
|  - Real-time surplus weight (kg) from smart IoT kitchen load scales (HX711)              |
|  - Storage chamber temperature (°C, DHT22) & freshness gas VOCs (MQ-135)                 |
|  - Cooked time timestamp & FSSAI safe consumption window (max 4 hours)                   |
|  - Verified NGO hunger demand capacity (headcounts & dietary restrictions)               |
|  - Urban street graph and traffic speeds for electric rescue vehicles (EVs)              |
+--------------------------------------------+---------------------------------------------+
                                             |
                                             v
+------------------------------------------------------------------------------------------+
|                                   2. PROCESSING                                          |
|  - AI Demand Forecasting (Random Forest): Prescribes lean prep quotas to chefs           |
|  - IoT Quality Verification: Validates hot chain (>60°C) or cold chain (<5°C) compliance |
|  - Automated Hyperlocal Matching: Connects surplus donor restaurants with closest NGOs   |
|  - Dynamic TSP-TW Routing: Calculates shortest multi-stop pickup and drop-off path       |
+--------------------------------------------+---------------------------------------------+
                                             |
                                             v
+------------------------------------------------------------------------------------------+
|                                     3. OUTPUT                                            |
|  - Turn-by-turn navigation dispatched to Electric Food Rescue Van driver tablets        |
|  - Fresh, safe, wholesome meals delivered to orphanages & community shelters             |
|  - 100% of inedible organic scraps diverted to municipal biomethanation digesters        |
|  - Quantified environmental impact: Landfill methane averted, virtual water conserved    |
+------------------------------------------------------------------------------------------+
```

---

## 4. Key Environmental & Social Benefits

1. **Massive Landfill Methane ($CH_4$) Mitigation:** Every 1 kg of food waste diverted from landfills prevents 2.5 kg of $CO_2$-equivalent greenhouse gas emissions. Rescuing 740 kg daily prevents over 1.85 tonnes of $CO_2$e daily.
2. **Virtual Water & Energy Conservation:** Conserves over 1.1 million litres of embedded freshwater daily that would otherwise be wasted in dump-sites.
3. **Alleviation of Urban Hunger:** Transforms commercial restaurant overage into hundreds of hot, dignified meals for underprivileged children and elderly shelters daily.
4. **Clean Renewable Biogas Generation:** Inedible trimmings generate clean cooking gas, offsetting fossil fuel LPG usage in municipal community kitchens.
5. **Zero-Emission EV Transport:** Perishable redistribution is carried out using electric food rescue vans, ensuring that transportation generates zero tailpipe exhaust.

---

## 5. Repository File Inventory

```
├── index.html                               # Live GitHub Pages Entrypoint (Interactive Web GIS App)
├── FoodLoop_Restaurant_Waste_System.html    # Standalone Interactive Web App & GIS Map Prototype
├── food_waste_ml_and_route_optimizer.py     # Python ML Forecasting & Perishable Routing Script
├── Food_Waste_Colab_Notebook.ipynb          # Google Colab / Jupyter Notebook Analysis
└── README.md                                # Complete System Documentation & Specifications
```

---

## 6. Live Deployment & Running Locally

### 1. Live Interactive Web GIS Dashboard (GitHub Pages)
Open the live deployed dashboard directly in any browser:
- **Live URL:** [https://bharatparmara380-cyber.github.io/FoodLoop-Restaurant-Waste-BCS508/](https://bharatparmara380-cyber.github.io/FoodLoop-Restaurant-Waste-BCS508/)

### 2. Run Locally
Open `index.html` or `FoodLoop_Restaurant_Waste_System.html` in any browser (Chrome, Edge, Firefox) to explore the live map, test the interactive Kitchen Prep AI Forecaster, simulate EV Cold-Chain Dispatch, and adjust the Biogas Diversion simulator.

### 2. Python ML Optimizer
Run the benchmark script:
```bash
python food_waste_ml_and_route_optimizer.py
```
Outputs the source reduction percentage, meals served, route duration, and exact kilograms of methane avoided.
