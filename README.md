# Proiect-matematica
# Boabe & Unt — Smart Demand & Inventory

**Estimarea cererii zilnice de produse de patiserie și optimizarea stocurilor într-o rețea de cafenele artizanale prin metode de algebră liniară și analiză cantitativă.**

---

## 1. Contextul și problema reală din firmă

Într-o cafenea / patiserie artizanală (studiu de caz: *Boabe & Unt*, sortiment  — croissant cu fistic), planificarea producției și a aprovizionării este dificilă din cauza naturii perisabile a produselor și a fluctuațiilor zilnice de cerere:

* **Lipsa de stoc (stock-out):** dacă se pregătesc prea puține porții față de cererea reală (de exemplu, într-o zi caldă de weekend cu promoție), clienții pleacă nemulțumiți, iar cafeneaua pierde vânzări directe și marjă de contribuție.
* **Supraproducția și risipa:** dacă se pregătesc prea multe porții, produsele nevândute la finalul zilei generează pierderi de materii prime, timp de lucru și spațiu de stocare.
* **Comenzi de aprovizionare neoptimizate:** comandarea ingredientelor de bază prea des crește costurile fixe de livrare, iar comandarea în cantități prea mari crește costurile de depozitare/păstrare.

---

## 2. Structura datelor din model

În codul Python (`main.py`), modelul pornește de la un istoric de **6 zile** pentru un produs *signature*:

* **Matricea de design $A \in \mathbb{R}^{6 \times 3}$:**
  * Coloana 1: `1` — termenul liber (*intercept*), care reprezintă nivelul de bază al modelului liniar.
  * Coloana 2: `indice_vreme_calda` (valori `1–5`) — factor numeric ce surprinde atractivitatea produsului în funcție de vreme.
  * Coloana 3: `factor_weekend_promo` (valori `1–3`) — factor ce surprinde creșterea de trafic din weekend sau campanii promoționale.
* **Vectorul observațiilor $b \in \mathbb{R}^6$:** numărul real de porții vândute în fiecare dintre cele 6 zile istorice (`[68, 82, 88, 114, 118, 146]`).

---

## 3. Ce se întâmplă exact în fiecare etapă a programului

### Etapa 1 & 2 — Algebră liniară: Matricea Gram, determinantul și sistemul OLS
* Se formează **matricea Gram** $G = A^T A \in \mathbb{R}^{3 \times 3}$, prin înmulțirea transpusei lui $A$ cu $A$. Această matrice simetrică concentrează produsele scalare dintre coloanele caracteristicilor.
* Se calculează **determinantul** $\det(G)$ pentru a verifica dacă matricea este inversabilă ($\det(G) \neq 0$). Dacă $\det(G) = 0$, coloanele sunt liniar dependente și inversa clasică nu există.
* Se calculează inversa $G^{-1}$ și se rezolvă **ecuațiile normale** ale metodei celor mai mici pătrate (OLS):
  $$\theta = (A^T A)^{-1} A^T b$$
  Vectorul $\theta = [\theta_0, \theta_1, \theta_2]^T$ conține ponderile care minimizează suma pătratelor erorilor dintre valorile reale $b$ și cele estimate $\hat{b} = A\theta$.

### Etapa 3 — Media aritmetică și media mobilă ponderată (WMA)
* **Media aritmetică** oferă o valoare medie constantă pe toată perioada istorică, tratând toate zilele la fel.
* **Media mobilă ponderată (WMA)** acordă ponderi mai mari zilelor recente (`[1, 2, 3, 4, 5, 6]`), astfel încât să surprindă mai rapid tendințele curente din cafenea.

### Etapa 4 — Prognoza combinată pentru o zi nouă
* Pentru o zi țintă cu caracteristicile $x_{\text{țintă}} = [1, 4, 3]$, programul calculează:
  1. Estimarea prin **medie simplă**.
  2. Estimarea prin **regresie liniară OLS** ($\hat{b}_{\text{OLS}} = x_{\text{țintă}}^T \theta$).
  3. Estimarea **combinată** (hibridă), folosind o pondere `pondere_ols = 0.65` pentru modelul liniar și `1 - pondere_ols = 0.35` pentru WMA:
     $$\hat{b}_{\text{combinat}} = w \cdot \hat{b}_{\text{OLS}} + (1 - w) \cdot \text{WMA}$$

### Etapa 5 — Validarea pe un set de test (MAE, RMSE, $R^2$)
* Modelele sunt testate pe **3 zile noi** (`A_validare` și `b_validare_real`), pe care nu s-a făcut antrenarea:
  * **MAE** (*Mean Absolute Error*): eroarea absolută medie în porții — arată cu cât greșește în medie modelul.
  * **RMSE** (*Root Mean Squared Error*): rădăcina pătrată a erorii medii pătratice — penalizează mai puternic abaterile mari.
  * **$R^2$** (coeficientul de determinație): arată ce fracțiune din variația cererii reale este explicată de model.

### Etapa 6 — Optimizarea stocurilor: Stoc tampon (SS) și EOQ
* **Stocul de siguranță / tampon ($\text{SS}$):**
  $$\text{SS} = z \cdot \sigma \cdot \sqrt{L}$$
  unde $\sigma$ este deviația standard istorică a cererii, $z = 1.65$ corespunde unui nivel de serviciu de aproximativ $95\%$, iar $L$ este timpul de reaprovizionare (*lead time*). Se adaugă la prognoza zilei pentru a stabili producția / stocul țintă zilnic (rotunjit prin adaos cu `np.ceil`).
* **Cantitatea economică de comandă ($\text{EOQ}$):**
  $$\text{EOQ} = \sqrt{\frac{2 D S}{H}}$$
  unde $D$ este cererea estimată pe intervalul de analiză (30 de zile), $S$ este costul fix per comandă la furnizor, iar $H$ este costul de păstrare pe unitate în perioada respectivă.

### Etapa 7 — Simularea impactului financiar
* Pe baza prețului per porție, a marjei de contribuție și a reducerii estimate a porțiilor pierdute din lipsă de stoc pe o lună (30 de zile), programul estimează diferența dintre pierderea inițială și cea de după aplicarea modelului.

---

## 4. Cum rulezi și urmărești programul

### Cerințe
* Python 3.x
* Biblioteca `numpy`

### Instalare și rulare
```bash
pip install numpy
python main.py
