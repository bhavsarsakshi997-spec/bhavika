<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=240&section=header&text=Superstore%20Sales%20Dashboard&fontSize=48&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Built%20with%20Power%20BI&descSize=22&descAlignY=58" alt="Superstore Sales Dashboard"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=C084FC&center=true&vCenter=true&width=750&height=50&lines=Interactive+Power+BI+Sales+Dashboard;Track+Sales%2C+Profit%2C+Discount+and+Quantity;Explore+by+Category+and+Region;From+raw+data+to+powerful+insights" alt="Typing animation"/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-6C2BD9?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-C084FC?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

<a name="toc"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Table%20of%20Contents&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Table of Contents"/>
</div>

- [Overview](#overview)
- [Dataset](#dataset)
- [Dashboard Pages](#pages)
- [Key Metrics (KPIs)](#kpis)
- [Visuals Used](#visuals)
- [Interactivity](#interactivity)
- [Design & Theme](#design)
- [Screenshots](#screenshots)
- [How to Open This Project](#how-to-open)
- [Project Structure](#structure)
- [Tools & Skills](#tools)
- [Author](#author)

---

<a name="overview"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Overview&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Overview"/>
</div>

This project is an interactive **Sales Dashboard built in Microsoft Power BI** using the popular **Superstore** sample dataset.

It helps a business user answer questions like:

- 💰 How much **revenue** and **profit** are we generating?
- 🛒 Which **product categories** sell the most?
- 🌍 Which **regions** are the most (and least) profitable?
- 🏷️ How do **discounts** and **quantity sold** look overall?
- 📦 What do the individual **orders** look like (customer, category, sub-category, ship date)?

The report has a clean **dark theme**, a custom landing page, and button-based navigation between pages.

---

<a name="dataset"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Dataset&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dataset"/>
</div>

| Detail | Info |
| --- | --- |
| **Source** | Sample – Superstore dataset |
| **Table name in model** | `Sample - Superstore (2)` |
| **Fields used** | Sales, Profit, Quantity, Discount, Category, Sub Category, Region, Customer Name, Order Number, Shipping Date, Ship Mode |

> 🔎 A report-level filter on **Ship Mode** is applied (*Second Class* and *Standard Class*), so the numbers shown reflect those two shipping modes.

---

<a name="pages"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Dashboard%20Pages&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dashboard Pages"/>
</div>

The report contains **3 pages**:

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=90&section=header&text=1.%20Home%20Page&fontSize=28&fontColor=FFFFFF&animation=twinkling&fontAlignY=40" alt="Home Page"/>
</div>
The landing page of the report, with a full-screen background image and **navigation buttons** that take you to the other pages:
- **Sales Dashboard**
- **Order Dashboard**

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=90&section=header&text=2.%20Sales%20Dashboard&fontSize=28&fontColor=FFFFFF&animation=twinkling&fontAlignY=40" alt="Sales Dashboard"/>
</div>
The main analytics page, titled **"Superstore Sales Dataset"**. It combines KPI cards, charts and slicers on a single canvas so you can explore sales performance at a glance.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=90&section=header&text=3.%20Order%20Details&fontSize=28&fontColor=FFFFFF&animation=twinkling&fontAlignY=40" alt="Order Details"/>
</div>
A detailed, order-level page ("Order Detail") with a large table so you can drill into individual transactions.

---

<a name="kpis"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Key%20Metrics%20(KPIs)&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Key Metrics (KPIs)"/>
</div>

| KPI Card | Based on |
| --- | --- |
| 💵 **Total Sales** | Sum of `Sales` |
| 📈 **Total Profit** | Sum of `Profit` |
| 🏷️ **Discount** | `Discount` |
| 📦 **Sum of Quantity** | Sum of `Quantity` |

---

<a name="visuals"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Visuals%20Used&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Visuals Used"/>
</div>

| Visual | What it shows |
| --- | --- |
| 🟣 **Bar Chart** | **Total Revenue by Product Category** (Sales by Category) |
| 🟣 **Bar Chart** | **Profit by Region** (Central, East, and more) |
| 🔢 **Card visuals (x4)** | Total Sales, Total Profit, Discount, Quantity |
| 🎚️ **Slicers (x2)** | Filter by **Category** and by **Region** |
| 📋 **Table** | Order details: Category, Sub Category, Customer Name, Order Number, Shipping Date (Year / Quarter / Month / Day), Sales, Profit, Quantity |
| 🖼️ **Images & Buttons** | Background, profit icon, and page-navigation buttons |

---

<a name="interactivity"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Interactivity&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Interactivity"/>
</div>

- ✅ **Slicers** for Category and Region: click to filter the whole dashboard page
- ✅ **Cross-filtering** between visuals (click a bar to highlight related data)
- ✅ **Page navigation buttons** from the Home Page
- ✅ **Date hierarchy** (Year → Quarter → Month → Day) in the order table

---

<a name="design"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Design%20%26%20Theme&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Design & Theme"/>
</div>

- **Theme:** Dark custom theme (`ReportThemeDark`) on top of the Fluent 2 base theme
- **Color palette:**

| Color | Hex |
| --- | --- |
| 🟦 Deep Navy | `#050B2C` |
| 🟪 Purple | `#6C2BD9` |
| 💜 Light Purple | `#C084FC` |
| ⬜ White | `#FFFFFF` |

- **Fonts:** Constantia, Segoe UI, Cambria
- **Canvas sizes:** Home & Order pages `1920 × 1080`, Sales Dashboard `1280 × 720`

---

<a name="screenshots"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Screenshots&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Screenshots"/>
</div>

> 📌 *Add your screenshots to a `/screenshots` folder and update the links below.*

| Home Page | Sales Dashboard | Order Details |
| :---: | :---: | :---: |
| ![Home](screenshots/home.png) | ![Sales](screenshots/sales-dashboard.png) | ![Orders](screenshots/order-details.png) |

---

<a name="how-to-open"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=How%20to%20Open%20This%20Project&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="How to Open This Project"/>
</div>

1. **Download** or clone this repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows only)
3. Double-click **`project_1_power_Bi.pbix`** to open it
4. Start on the **Home Page** and use the buttons to navigate 🎉

---

<a name="structure"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Project%20Structure&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Project Structure"/>
</div>

```
📦 your-repo-name
 ┣ 📄 project_1_power_Bi.pbix     # Power BI report file
 ┣ 📂 screenshots                 # Dashboard screenshots
 ┗ 📄 README.md                   # Project documentation
```

---

<a name="tools"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Tools%20%26%20Skills&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Tools & Skills"/>
</div>

- **Microsoft Power BI Desktop**
- **DAX** (measures & aggregations)
- **Data modelling & data cleaning**
- **Dashboard design & storytelling**
- **Interactive visuals** (slicers, navigation buttons)

---

<a name="author"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B2C,50:6C2BD9,100:C084FC&height=110&section=header&text=Author&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Author"/>
</div>

<div align="center">

**Your Name**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&pause=1000&color=C084FC&center=true&vCenter=true&width=500&lines=If+you+like+this+project%2C+give+it+a+star!" alt="Star request"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C2BD9,100:050B2C&height=120&section=footer" alt="footer"/>

</div>
