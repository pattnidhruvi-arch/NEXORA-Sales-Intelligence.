from PIL import Image, ImageDraw, ImageFont, ImageFilter
import os, zipfile, textwrap, shutil

out_dir = "/mnt/data/NEXORA_Final_Project"
assets_dir = os.path.join(out_dir, "Assets")
screens_dir = os.path.join(out_dir, "Screenshots")
os.makedirs(assets_dir, exist_ok=True)
os.makedirs(screens_dir, exist_ok=True)

# Load the two actual screenshots supplied in this conversation
p1 = Image.open("/mnt/data/Screenshot 2026-12-03 113901.webp").convert("RGB")
p2 = Image.open("/mnt/data/image.webp").convert("RGB")

# Preserve full screenshots as evidence; PNG makes README rendering reliable
p1.save(os.path.join(screens_dir, "page-1-sales-dashboard.png"), optimize=True)
p2.save(os.path.join(screens_dir, "page-2-sales-details.png"), optimize=True)

W, H = 1920, 1080
poster = Image.new("RGB", (W, H), (8, 16, 39))
pix = poster.load()
# subtle navy-to-purple gradient
for y in range(H):
    for x in range(W):
        t = x / W
        glow = max(0, 1 - (((x-1500)/950)**2 + ((y-150)/650)**2)) * 12
        pix[x, y] = (int(8 + 9*t + glow), int(16 + 2*t), int(39 + 25*t + glow*1.5))

draw = ImageDraw.Draw(poster)

def font(size, bold=False):
    candidates = [
        "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf" if bold else "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
        "/usr/share/fonts/truetype/liberation2/LiberationSans-Bold.ttf" if bold else "/usr/share/fonts/truetype/liberation2/LiberationSans-Regular.ttf"
    ]
    for f in candidates:
        if os.path.exists(f):
            return ImageFont.truetype(f, size)
    return ImageFont.load_default()

# Header
draw.rounded_rectangle((55, 42, 1865, 230), radius=34, fill=(13, 28, 62), outline=(47, 105, 180), width=3)
draw.text((95, 70), "NEXORA", font=font(88, True), fill=(245, 248, 255))
draw.text((100, 166), "SALES INTELLIGENCE & PERFORMANCE ANALYTICS", font=font( thirty:=30, True), fill=(66, 220, 218))
draw.text((1450, 90), "POWER BI  |  PR 1", font=font( thirty, True), fill=(255, 205, 65))
draw.text((1450, 142), "PROJECT OVERVIEW", font=font(22, True), fill=(220, 230, 250))

# KPI cards based only on actual Page 1 screenshot
kpis = [("2.30M", "TOTAL SALES"), ("286.40K", "TOTAL PROFIT"), ("38K", "TOTAL QUANTITY"), ("0.16", "AVG. DISCOUNT")]
x0, y0, card_w, card_h, gap = 55, 265, 430, 122, 22
for i, (value, label) in enumerate(kpis):
    x = x0 + i*(card_w+gap)
    draw.rounded_rectangle((x, y0, x+card_w, y0+card_h), radius=22, fill=(19, 43, 83), outline=(40, 188, 201), width=3)
    draw.text((x+25, y0+17), value, font=font(43, True), fill=(255, 210, 75))
    draw.text((x+27, y0+76), label, font=font(19, True), fill=(225, 237, 255))

# Screenshot crop helper: crop to report canvas area for a cleaner preview
crop1 = p1.crop((40, 225, 1060, 810))
crop2 = p2.crop((50, 255, 1185, 910))

def fit_card(im, size, radius=18):
    im = ImageOps.fit(im, size, method=Image.Resampling.LANCZOS)
    mask = Image.new("L", size, 0)
    ImageDraw.Draw(mask).rounded_rectangle((0,0,size[0]-1,size[1]-1), radius=radius, fill=255)
    return im, mask

# Main Page 1 image
draw.rounded_rectangle((55, 425, 1195, 1005), radius=28, fill=(13, 29, 61), outline=(62, 126, 204), width=3)
draw.text((85, 445), "01  |  SALES PERFORMANCE DASHBOARD", font=font(25, True), fill=(255, 255, 255))
im1, mask1 = fit_card(crop1, (1080, 490))
poster.paste(im1, (85, 490), mask1)

# Page 2 image
draw.rounded_rectangle((1225, 425, 1865, 800), radius=28, fill=(13, 29, 61), outline=(62, 126, 204), width=3)
draw.text((1255, 445), "02  |  SALES DETAIL TABLE", font=font(23, True), fill=(255,255,255))
im2, mask2 = fit_card(crop2, (580, 295))
poster.paste(im2, (1255, 490), mask2)

# Verified feature list from screenshot
draw.rounded_rectangle((1225, 825, 1865, 1005), radius=25, fill=(19, 43, 83), outline=(142, 91, 224), width=3)
draw.text((1260, 850), "PROJECT HIGHLIGHTS", font=font(25, True), fill=(255, 210, 75))
highlights = ["2 report pages", "2 bar charts + 2 slicers", "Customer / date / category details"]
for j, s in enumerate(highlights):
    draw.text((1265, 895+j*31), "• " + s, font=font(18), fill=(232, 240, 255))

# Footer
draw.text((75, 1025), "Dhruvi Pattni  |  Red & White Skill Education", font=font(20, True), fill=(225, 235, 255))
draw.text((1450, 1025), "ANALYZE  •  EXPLORE  •  GROW", font=font(19, True), fill=(66, 220, 218))

overview_path = os.path.join(assets_dir, "NEXORA_Project_Overview.png")
poster.save(overview_path, optimize=True)

readme = """<div align="center">

# NEXORA
## Sales Intelligence & Performance Analytics

**A Power BI Superstore sales analysis project**

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Project](https://img.shields.io/badge/PR-1-172B4D?style=for-the-badge)
![Status](https://img.shields.io/badge/Report-2_Pages-13B8A6?style=for-the-badge)

*Turn sales data into clear, useful business information.*

</div>

---

## Project at a Glance

![NEXORA Project Overview](Assets/NEXORA_Project_Overview.png)

NEXORA is a Microsoft Power BI project built to explore Superstore sales information through summary indicators, charts, filters, and a detailed sales table. The report currently contains two pages: a sales performance dashboard and a detailed sales records view.

## Dashboard Preview

### Page 1 — Sales Performance Dashboard

![Page 1 Sales Dashboard](Screenshots/page-1-sales-dashboard.png)

The first page currently shows these summary values:

| KPI | Value shown in the report |
|---|---:|
| Total Sales | 2.30M |
| Total Profit | 286.40K |
| Total Quantity | 38K |
| Average Discount | 0.16 |

It also includes:
- Total Profit by Region bar chart
- Total Revenue by Product Category bar chart
- Region slicer
- Category slicer

### Page 2 — Sales Detail Table

![Page 2 Sales Details](Screenshots/page-2-sales-details.png)

The second page displays detailed records with these visible fields:
- Customer Name
- Year
- Quarter
- Month
- Day
- Category
- Sum of Sales
- Sum of Profit

## Project Objectives

- Summarize sales, profit, quantity, and discount.
- Compare profit across regions.
- Compare revenue across product categories.
- Filter the report by region and category.
- Review customer and date-related sales details.

## Tools

- **Microsoft Power BI Desktop** — report building and visualization.
- **Power Query** — available in Power BI for data preparation.
- **GitHub** — project versioning and documentation.

## How to Open

1. Download or clone this repository.
2. Open `Superstore_Project.pbix` in Power BI Desktop.
3. If Power BI requests a data source, reconnect it to the dataset used in your project.
4. Refresh the report if required.
5. Select Page 1 or Page 2 to explore the report.

## Repository Structure

```text
NEXORA/
├── Assets/
│   └── NEXORA_Project_Overview.png
├── Screenshots/
│   ├── page-1-sales-dashboard.png
│   └── page-2-sales-details.png
├── Superstore_Project.pbix
└── README.md
```

## Author

**Dhruvi Pattni**  
Red & White Skill Education  
**Project:** Power BI — Practical Report 1

---

<div align="center">

**NEXORA — Analyze • Explore • Grow**

</div>
"""
readme_path = os.path.join(out_dir, "README.md")
with open(readme_path, "w", encoding="utf-8") as f:
    f.write(readme)

# Package everything except the PBIX itself (not supplied as a mounted file in this turn)
zip_path = "/mnt/data/NEXORA_Final_README_and_Pictures.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for root, dirs, files in os.walk(out_dir):
        for name in files:
            full = os.path.join(root, name)
            arc = os.path.relpath(full, out_dir)
            z.write(full, arc)

print("Created:")
print(readme_path)
print(overview_path)
print(zip_path)
