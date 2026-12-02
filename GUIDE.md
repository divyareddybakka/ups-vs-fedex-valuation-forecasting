# Step-by-step guide

This takes you from the downloaded zip to a live GitHub profile and dashboard. No coding is needed. Plan on about 30 minutes.

The forecasting results are already included in the `outputs` folder, so you can skip running the notebook.

---

## Part 1 - Create your GitHub account (5 min)

1. Go to **github.com/signup** and sign up with your email.
2. Use the username **`divyareddybakka`**. Every link in this project already uses it. (If it is taken, tell Claude the username you got and the links will be updated.)
3. Verify your email, then click your picture (top right) > **Settings** > **Public profile**. Add your name, **Financial Analyst**, location **Texas**, your LinkedIn URL and a professional photo. Click **Update profile**.

---

## Part 2 - Upload the project (10 min)

1. Click **+** (top right) > **New repository**.
2. Name it `ups-vs-fedex-valuation-forecasting`, set it to **Public**, leave **Add a README file** unticked, and click **Create repository**.
3. On the next page, click the **uploading an existing file** link.
4. Unzip `divya-ups-vs-fedex-valuation-forecasting.zip` on your computer. Open the **`ups-vs-fedex-valuation-forecasting`** folder, select **everything inside it** (not the folder itself), and drag it into the browser window.
5. Click **Commit changes**.
6. Check that the repo shows the folders `data`, `src`, `model`, `report`, `notebooks`, `outputs`, `scripts`, `tests`, `images`, plus `app.py` and `README.md`.
   - The `.streamlit` folder is hidden on most computers. If it does not upload, that is fine; it only sets the dashboard colors.

---

## Part 3 - Create your profile page (5 min)

1. Click **+** > **New repository** again.
2. Name it exactly **`divyareddybakka`** (the same as your username). GitHub will say this is a special repository. Set it to **Public** and click **Create repository**.
3. Click **uploading an existing file**, drag in the **`README.md`** from the **`profile`** folder, and click **Commit changes**.
4. Open **github.com/divyareddybakka**. Your intro now shows at the top of your profile.

---

## Part 4 - Put the dashboard online (10 min)

1. Go to **share.streamlit.io** and click **Continue with GitHub**. Approve access.
2. Click **Create app** > **Deploy a public app from GitHub**.
3. Repository: `divyareddybakka/ups-vs-fedex-valuation-forecasting`, branch `main`, main file path **`app.py`**.
4. App URL: **`divya-ups-fedex-valuation`** (the README and profile already link to this). If you see **Advanced settings**, choose Python **3.12**.
5. Click **Deploy**. The first build takes 2-4 minutes. Click through every tab to check it works.
6. Back on the repo page, click the gear next to **About** > **Website** > paste `https://divya-ups-fedex-valuation.streamlit.app` > **Save changes**.

> Free Streamlit apps go to sleep after a few days without visitors. Anyone who opens the link can wake it with one click. Open it yourself the day before an interview.

---

## Part 5 - Show it to recruiters (10 min)

**GitHub profile:** go to your profile page > **Customize your pins** > tick this repo > **Save pins**.

**Resume - Projects section:**

> **UPS vs FedEx: Valuation, Strategy & Forecasting** | Excel, Python, Streamlit | github.com/divyareddybakka/ups-vs-fedex-valuation-forecasting
> - Built a 15-sheet, 1,500-formula DCF model from UPS and FedEx 10-Ks (ratio and DuPont analysis, CAPM WACC, reverse DCF, sensitivity and strategy scenarios); a reverse DCF showed UPS's price implied an 8.1% margin vs 9.6% guidance (+25% upside) and FedEx's a 9.5% margin vs 7.0% actual (30% downside).
> - Developed a Python valuation engine with 10,000-run Monte Carlo and trained ARIMA, gradient boosting and LSTM price forecasters on 16 years of daily data; deployed an interactive Streamlit dashboard.

Use one bullet if space is tight. Put your GitHub link in your resume header next to LinkedIn.

**LinkedIn:** Profile > **Add profile section > Recommended > Add featured** > **Link**, and paste the Streamlit dashboard URL.

---

## Part 6 - Run it on your own computer (optional)

1. Install Python 3.12 from python.org (on Windows, tick **Add Python to PATH**).
2. Open a terminal in the project folder and run:
   ```
   pip install -r requirements.txt
   streamlit run app.py
   ```
3. Your browser opens the dashboard at `http://localhost:8501`.

To rebuild the Excel model and report after editing a CSV in `data/`:
```
pip install -r requirements-dev.txt
python scripts/build_excel_model.py
python scripts/build_report.py
```
Then open the workbook in Excel and save it once, so it stores the recalculated values, and run `python -m pytest tests -q` to confirm Excel and Python still agree.

---

## Part 7 - Know it cold for interviews

Be ready to explain these five things in your own words:

1. **Why the two stocks diverged:** UPS's price implied an 8.1% operating margin, below its own 9.6% guidance, because investors doubted the Amazon glide-down plan. FedEx's implied 9.5%, above its 7.0% today, because investors had priced in Network 2.0 savings and the Freight spin-off.
2. **How WACC was built:** CAPM cost of equity = risk-free rate + beta x equity risk premium; cost of debt = interest expense / average debt, after tax; weights at market value.
3. **Why terminal value dominates:** it is 73-78% of enterprise value, which is why WACC and long-run growth are the most powerful value drivers.
4. **What DuPont revealed:** UPS's ROE (34%) is more than twice FedEx's (14%) because it wins on three of the five factors: a higher operating margin (the biggest gap), faster asset turnover, and more leverage (assets are 4.5x equity after years of buybacks and dividends). Part of its ROE edge is borrowed, not earned.
5. **What the ML models showed:** daily prices behave close to a random walk, so beating the naive forecast is hard. That is why the valuation relies on fundamentals, and saying so shows judgment.

Open `model/UPS_vs_FedEx_Valuation_Model.xlsx` and change a yellow assumption (for example, FedEx operating margin to 9.5%) to watch the value per share approach the share price. Practice doing this live.
