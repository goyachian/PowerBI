import matplotlib.pyplot as plt
import matplotlib.ticker as mtick
import numpy as np
import pandas as pd
import matplotlib.colors as mcolors

# ==============================================================================
# 🛠️ 控制面板 (Control Panel) - 所有圖表外觀都在這裡調！
# ==============================================================================

# 📏 畫布尺寸與留白
FIG_WIDTH = 20              # 畫布寬度
FIG_HEIGHT = 6.5            # 畫布高度
MARGIN_BOTTOM = 0.12        # 底部留白 (給雙層 X 軸文字用的)
MARGIN_TOP = 0.92           # 頂部留白
MARGIN_LEFT = 0.10          # 左側留白
MARGIN_RIGHT = 0.95         # 右側留白

# 🎨 顏色設定
COLOR_DN_PICK = '#2b82c9'   # 淺藍色 (DN Picking)
COLOR_WO_PICK = '#111e6c'   # 深藍色 (WO Picking)
COLOR_COMP_DN = "#8bc34a"   # 淺綠色 (DN Complete)
COLOR_COMP_WO = '#2e7d32'   # 深綠色 (WO Complete)

# 🔤 全域字體設定
FONT_WEIGHT_BOLD = 'bold'   # 粗體字串
FONT_TITLE_SIZE = 16        # 左上角標題大小
FONT_YLABEL_SIZE = 28       # Y 軸標題大小
FONT_YTICK_SIZE = 24        # Y 軸刻度數字大小
FONT_XLABEL_SIZE = 14       # X 軸下方文字 (Load / Comp. / 月份) 大小

# 📊 柱子設定
BAR_WIDTH = 0.35            # 柱子寬度
BAR_MIN_HEIGHT_FOR_TEXT = 500 # 內部數字大於多少才顯示 (避免太矮擠在一起)
FONT_BAR_INNER_SIZE = 15    # 柱子「內部」數字大小
FONT_BAR_TOTAL_SIZE = 17    # 柱子「頂部」總和數字大小
BAR_OFFSET_Y = 4            # 頂部數字往上偏移的像素距離

# 📖 圖例設定
FONT_LEGEND_SIZE = 19       # 圖例文字大小
LEGEND_NCOL = 4             # 圖例排成幾列 (現在有4個圖例，排成1排)
LEGEND_Y_ANCHOR = 1.12      # 圖例的高度位置 (大於1代表在圖表上方)

# 📅 X軸雙層標籤設定
X_LABEL_SUB_OFFSET = -0.03  # Load/Comp. 距離 X 軸的高度
X_LABEL_MONTH_OFFSET = -0.10# 月份距離 X 軸的高度

# 🔮 FORECAST 區域設定
FORECAST_COLOR = '#E6E6FA'  # 預測背景色
FORECAST_ALPHA = 0.45       # 背景透明度
FORECAST_TEXT_COLOR = '#4A4A4A' # 預測文字顏色
FONT_FORECAST_SIZE = 12     # 預測文字大小
FORECAST_Y_POS = 0.93       # 預測文字的高度

# ==============================================================================
# 1. 資料處理與日期轉換
# ==============================================================================
df = dataset.copy()

# 動態尋找日期欄位
col_date = None
for c in df.columns:
    if 'date' in c.lower() or '日期' in c:
        col_date = c
        break
if col_date is None:
    col_date = "PickedDate"

df[col_date] = pd.to_datetime(df[col_date])
df["Month_Str"] = df[col_date].dt.strftime("%Y-%m")

# 自動偵測數量欄位名稱
qty_col = None
for col in df.columns:
    if "Quantity" in col or "Qty" in col or "item" in col.lower():
        qty_col = col
        break
if qty_col is None:
    qty_col = "Quantity"

# 動態撈出所有不重複且排序好的月份清單
months = sorted(df["Month_Str"].unique())
x = np.arange(len(months))
width = BAR_WIDTH

# ==============================================================================
# 2. 數據精準提取
# ==============================================================================
# 左側 Picking 數據
dn_vals = np.array([df[(df["Month_Str"] == m) & (df["Status"] == "DN Picking")][qty_col].sum() for m in months])
wo_vals = np.array([df[(df["Month_Str"] == m) & (df["Status"] == "WO Picking")][qty_col].sum() for m in months])

# 右側 Complete 數據
comp_dn_vals = np.array([df[(df["Month_Str"] == m) & (df["Status"] == "DN Complete")][qty_col].sum() for m in months])
comp_wo_vals = np.array([df[(df["Month_Str"] == m) & (df["Status"] == "WO Complete")][qty_col].sum() for m in months])

# ==============================================================================
# 3. 繪製直條圖
# ==============================================================================
fig, ax = plt.subplots(figsize=(FIG_WIDTH, FIG_HEIGHT))

# 左側堆疊柱
rects_dn = ax.bar(x - width / 2, dn_vals, width, label="DN Picking", color=COLOR_DN_PICK)
rects_wo = ax.bar(x - width / 2, wo_vals, width, bottom=dn_vals, label="WO Picking", color=COLOR_WO_PICK)

# 右側堆疊柱 (淺綠在下，深綠在上)
rects_comp_dn = ax.bar(x + width / 2, comp_dn_vals, width, label="DN Complete", color=COLOR_COMP_DN)
rects_comp_wo = ax.bar(x + width / 2, comp_wo_vals, width, bottom=comp_dn_vals, label="WO Complete", color=COLOR_COMP_WO)

# ==============================================================================
# 4. FORECAST 預測區域動態定位（固定在最後兩個月）
# ==============================================================================
if len(months) >= 2:
    start_forecast_x = (x[-2] + x[-3]) / 2
    end_forecast_x = x[-1] + 1.0

    ax.axvspan(start_forecast_x, end_forecast_x, color=FORECAST_COLOR, alpha=FORECAST_ALPHA, zorder=0)
    ax.text(start_forecast_x + 0.05, FORECAST_Y_POS, "FORECAST", fontsize=FONT_FORECAST_SIZE, 
            fontweight=FONT_WEIGHT_BOLD, color=FORECAST_TEXT_COLOR, ha="left", va="center", 
            transform=ax.get_xaxis_transform())

# ==============================================================================
# 5. 標題與圖例設定
# ==============================================================================
ax.set_title("Monthly Picking Workload", loc="left", fontsize=FONT_TITLE_SIZE, fontweight=FONT_WEIGHT_BOLD, pad=25)
ax.set_ylabel("Quantity", fontsize=FONT_YLABEL_SIZE, fontweight=FONT_WEIGHT_BOLD)
ax.tick_params(axis="y", labelsize=FONT_YTICK_SIZE)
ax.yaxis.set_major_formatter(mtick.StrMethodFormatter("{x:,.0f}"))

# 圖例
ax.legend(loc="upper right", bbox_to_anchor=(1.0, LEGEND_Y_ANCHOR), ncol=LEGEND_NCOL, frameon=False, fontsize=FONT_LEGEND_SIZE)

# 隱藏邊框
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

# ==============================================================================
# 6. 雙層 X 軸標籤
# ==============================================================================
ax.set_xticks(x)
ax.set_xticklabels([])

for i, m in enumerate(months):
    # 上層：Load / Comp.
    ax.text(i - width / 2, X_LABEL_SUB_OFFSET, "Load", ha="center", va="top", fontsize=FONT_XLABEL_SIZE, color="#333333", transform=ax.get_xaxis_transform())
    ax.text(i + width / 2, X_LABEL_SUB_OFFSET, "Comp.", ha="center", va="top", fontsize=FONT_XLABEL_SIZE, color="#333333", transform=ax.get_xaxis_transform())
    
    # 下層：月份
    ax.text(i, X_LABEL_MONTH_OFFSET, m, ha="center", va="top", fontsize=FONT_XLABEL_SIZE, fontweight=FONT_WEIGHT_BOLD, color="black", transform=ax.get_xaxis_transform())

# ==============================================================================
# 7. 數據標籤自動產生
# ==============================================================================
def autolabel_stack(rects_base, rects_top, base_color):
    # 判斷底色是不是淺綠色，如果是，內部文字就變黑色
    color_rgba = mcolors.to_rgba(base_color)
    
    for r_base, r_top in zip(rects_base, rects_top):
        h_base = r_base.get_height()
        h_top = r_top.get_height()
        total = h_base + h_top

        # 底座數字
        if h_base > BAR_MIN_HEIGHT_FOR_TEXT:
            inner_color = "black" if color_rgba == mcolors.to_rgba(COLOR_COMP_DN) else "white"
            ax.annotate(f"{int(h_base):,}", xy=(r_base.get_x() + r_base.get_width() / 2, h_base / 2),
                        ha="center", va="center", color=inner_color, fontsize=FONT_BAR_INNER_SIZE)
        
        # 頂部數字
        if h_top > BAR_MIN_HEIGHT_FOR_TEXT:
            ax.annotate(f"{int(h_top):,}", xy=(r_top.get_x() + r_top.get_width() / 2, h_base + (h_top / 2)),
                        ha="center", va="center", color="white", fontsize=FONT_BAR_INNER_SIZE)
        
        # 總和數字
        if total > 0:
            ax.annotate(f"{int(total):,}", xy=(r_top.get_x() + r_top.get_width() / 2, total),
                        xytext=(0, BAR_OFFSET_Y), textcoords="offset points", ha="center", va="bottom",
                        fontweight=FONT_WEIGHT_BOLD, fontsize=FONT_BAR_TOTAL_SIZE)

autolabel_stack(rects_dn, rects_wo, COLOR_DN_PICK)
autolabel_stack(rects_comp_dn, rects_comp_wo, COLOR_COMP_DN)

# ==============================================================================
# 8. 輸出圖表
# ==============================================================================
plt.subplots_adjust(bottom=MARGIN_BOTTOM, top=MARGIN_TOP, left=MARGIN_LEFT, right=MARGIN_RIGHT)
plt.show()
