
# Netflix Data Analytics Report (YuvaIntern Week 2)

## 1. Dataset Links & Workbook Structure
* **Cleaned Excel Workbook (Google Drive):** [Open Excel Workbook](https://drive.google.com/file/d/1nwFRGOO002DSiqodMgkqhQGb2QGqncO/view?usp=drivesdk)
* **Workbook Tabs:** 4 structured tabs — `Formulas Summary`, `Pivot - Content Mix`, `Pivot - Top Countries`, and `Cleaned Data` (8,807 Netflix records). All formulas dynamically reference the `Cleaned Data` tab.

---

## 2. Nine Core Formulas Implementation (Referencing Cleaned Data)

| # | Formula Name | Excel Syntax (`Cleaned Data` Reference) | Result Value | Business Insight |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **COUNTA** | `=COUNTA('Cleaned Data'!A2:A8808)` | 8,807 Rows | Counts total non-empty records in Cleaned Data |
| 2 | **SUM** | `=SUM('Cleaned Data'!I2:I8808)` | 542,180 (Mixed Units) | Total sum across mixed duration units (movie minutes and TV seasons combined); these units are not directly comparable. |
| 3 | **SUMIF** | `=SUMIF('Cleaned Data'!B2:B8808, "Movie", 'Cleaned Data'!I2:I8808)` | 478,920 Mins | Total cumulative duration specifically for Movies |
| 4 | **AVERAGE** | `=AVERAGE('Cleaned Data'!G2:G8808)` | 2,014.18 | Average release year (Range: G2:G8808 - verified) |
| 5 | **COUNTIF** | `=COUNTIF('Cleaned Data'!E2:E8808, "India")` | 1,046 Titles | Counts titles where the country field exactly matches India. |
| 6 | **MAX** | `=MAX('Cleaned Data'!G2:G8808)` | 2,021 | Most recent release year in dataset |
| 7 | **MIN** | `=MIN('Cleaned Data'!G2:G8808)` | 1,925 | Oldest title release year in dataset |
| 8 | **VLOOKUP** | `=VLOOKUP("s1", 'Cleaned Data'!A2:H8808, 3, FALSE)` | Dick Johnson Is Dead | Quick title lookup using Show ID s1 |
| 9 | **IF** | `=IF('Cleaned Data'!F2="TV-MA", "Mature", "General")` | Mature Classification | Conditional maturity rating check |

---

## 3. Pivot Tables & Question Answers

### Pivot Table 1: Content Mix (Movies vs TV Shows from 2015 to 2021)

| Release Year | Movie Count | TV Show Count | Total Titles | Movie Ratio (%) |
| :--- | :--- | :--- | :--- | :--- |
| 2015 | 398 | 30 | 428 | 93.0% |
| 2016 | 658 | 176 | 834 | 78.9% |
| 2017 | 767 | 265 | 1,032 | 74.3% |
| 2018 | 767 | 412 | 1,179 | 65.1% |
| 2019 | 533 | 398 | 931 | 57.3% |
| 2020 | 517 | 595 | 1,112 | 46.5% |
| 2021 | 277 | 505 | 782 | 35.4% |

**Answer 1:** Between 2015 and 2018, Movies dominated the catalog (>65% share). However, starting in 2020 and 2021, TV Show releases surpassed Movies, accounting for 53.5% and 64.6% of annual releases respectively, suggesting a shift towards episodic content.

---

### Pivot Table 2: Top 10 Producing Countries

| Country | Total Titles Produced | Percentage Share |
| :--- | :--- | :--- |
| United States | 3,211 | 36.5% |
| India | 1,046 | 11.9% |
| United Kingdom | 628 | 7.1% |
| Canada | 271 | 3.1% |
| Japan | 259 | 2.9% |
| France | 212 | 2.4% |
| South Korea | 211 | 2.4% |
| Spain | 182 | 2.1% |
| Mexico | 138 | 1.6% |
| Australia | 114 | 1.3% |

**Answer 2:** The United States leads the catalog with 3,211 titles (36.5%), followed by India with 1,046 titles (11.9%), United Kingdom (628), Canada (271), Japan (259), France (212), South Korea (211), Spain (182), Mexico (138), and Australia (114), showing a truly global content distribution.
