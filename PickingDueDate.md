import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# ==============================================================================
# 🛠️ 控制面板 (Control Panel) - 在這裡自由微調圖表外觀
# ==============================================================================
FIGURE_WIDTH = 26           # 畫布寬度
FIGURE_HEIGHT = 7.7         # 畫布高度

FONT_SIZE_AXIS = 35         # X/Y 軸標籤字型大小
FONT_SIZE_VAL = 18          # 柱子內部數字大小
FONT_SIZE_TOTAL = 20        # 柱子頂部總和大小
FONT_SIZE_SUB_LABEL = 17    # 底部 Load / Comp. 文字大小
ROTATION_X = 0              # X軸日期旋轉角度
yLabelFontWeight = 'bold'

# 🎯 圖例 (Legend) 專屬設定
FONT_SIZE_LEGEND = 24       # 圖例文字大小
LEGEND_MARKER_SCALE = 2.0   # 圖例色塊大小

# 顏色設定
COLOR_WO = '#0b1a5c'        # 深藍色 (WO Picking Qty 放上面)
COLOR_DN = '#3498db'        # 淺藍色 (DN Picking Qty 放下面)
COLOR_COMPLETE_DN = "#8bc34a" # 🎯 淺綠色再深一點 (DN Complete 放下面)
COLOR_COMPLETE_WO = '#2e7d32' # 深綠色 (WO Complete 放上面)

# 畫布邊距
MARGIN_BOTTOM = 0.1         # 底部留白
# ==============================================================================

# ==========================================
# 1. 接收資料與前處理
# ==========================================
df = dataset.copy()

# 🎯 動態尋找欄位：尋找 Item 或 Quantity (支援你圖中的 "item 的總和")
col_item = None
for c in df.columns:
    if 'Item' in c or 'item' in c or 'Quantity' in c:
        col_item = c
        break
if col_item is None:
    col_item = 'Item' # 預設值

# 動態尋找日期欄位 (可能是 PickedDate 或 Planissue)
col_date = None
for c in df.columns:
    if 'date' in c.lower() or '日期' in c:
        col_date = c
        break
if col_date is None:
    col_date = 'PickedDate'

# 轉換型態
df[col_item] = pd.to_numeric(df[col_item], errors='coerce').fillna(0)
df[col_date] = pd.to_datetime(df[col_date], errors='coerce')

df['DateStr_Sort'] = df[col_date].dt.strftime('%Y-%m-%d')
df['DateStr_Label'] = df[col_date].dt.strftime('%d') 

# ==========================================
# 2. 資料聚合 (Groupby 每日)
# ==========================================
# 🎯 左側：計算 Picking 狀態
df_pivot = df.groupby(['DateStr_Sort', 'Status'])[col_item].sum().unstack(fill_value=0)

for col in ['WO Picking', 'DN Picking']:
    if col not in df_pivot.columns:
        df_pivot[col] = 0

# 🎯 右側：計算 CompletedStatus 狀態 (區分 DN 和 WO)
if 'CompletedStatus' in df.columns:
    df_comp_pivot = df.groupby(['DateStr_Sort', 'CompletedStatus'])[col_item].sum().unstack(fill_value=0)
else:
    # 如果沒有該欄位，給予空值避免報錯
    df_comp_pivot = pd.DataFrame(index=df['DateStr_Sort'].unique())

for col in ['DN Complete', 'WO Complete']:
    if col not in df_comp_pivot.columns:
        df_comp_pivot[col] = 0

# 合併資料
df_plot = pd.DataFrame({
    'WO Qty': df_pivot['WO Picking'],
    'DN Qty': df_pivot['DN Picking'],
    'Comp DN': df_comp_pivot['DN Complete'],
    'Comp WO': df_comp_pivot['WO Complete']
}).fillna(0)

df_plot = df_plot.sort_index()
x_labels = [d.split('-')[-1] for d in df_plot.index]

# ==========================================
# 3. 開始畫圖
# ==========================================
fig, ax = plt.subplots(figsize=(FIGURE_WIDTH, FIGURE_HEIGHT), dpi=120)
x = np.arange(len(df_plot)) 
width = 0.38  # 🎯 將寬度改成與第一個附件相同的 0.38

# 左邊堆疊柱
ax.bar(x - width/2, df_plot['DN Qty'], width, label='DN Picking', color=COLOR_DN, edgecolor='none')
ax.bar(x - width/2, df_plot['WO Qty'], width, bottom=df_plot['DN Qty'], label='WO Picking', color=COLOR_WO, edgecolor='none')

# 右邊綠色堆疊柱 (先畫下面的 DN，再畫上面的 WO)
ax.bar(x + width/2, df_plot['Comp DN'], width, label='DN Complete', color=COLOR_COMPLETE_DN, edgecolor='none')
ax.bar(x + width/2, df_plot['Comp WO'], width, bottom=df_plot['Comp DN'], label='WO Complete', color=COLOR_COMPLETE_WO, edgecolor='none')

# ==========================================
# 4. 加上文字標籤
# ==========================================
max_left = (df_plot['WO Qty'] + df_plot['DN Qty']).max()
max_right = (df_plot['Comp WO'] + df_plot['Comp DN']).max()
max_y = max(max_left, max_right)

offset = max_y * 0.03 if max_y > 0 else 1

for i in range(len(df_plot)):
    wo_val = df_plot['WO Qty'].iloc[i]
    dn_val = df_plot['DN Qty'].iloc[i]
    total_left = wo_val + dn_val
    
    comp_dn = df_plot['Comp DN'].iloc[i]
    comp_wo = df_plot['Comp WO'].iloc[i]
    total_right = comp_dn + comp_wo
    
    # --- 左邊柱子 (Load) ---
    if total_left > 0:
        ax.text(x[i] - width/2, total_left + (offset * 2.0), f"{int(total_left):,}", 
                ha='center', va='bottom', fontsize=FONT_SIZE_TOTAL, fontweight='bold', color='black')
        
        ax.text(x[i] - width/2, 0, "Load", 
                ha='center', va='top', fontsize=FONT_SIZE_SUB_LABEL, color='#333333')
        
    if dn_val > 0:
        ax.text(x[i] - width/2, dn_val / 2, f"{int(dn_val):,}", 
                ha='center', va='center', fontsize=FONT_SIZE_VAL, color='white')
    if wo_val > 0:
        ax.text(x[i] - width/2, dn_val + (wo_val / 2), f"{int(wo_val):,}", 
                ha='center', va='center', fontsize=FONT_SIZE_VAL, color='white')
        
    # --- 右邊柱子 (Complete) ---
    if total_right > 0:
        ax.text(x[i] + width/2, total_right + (offset * 1.0), f"{int(total_right):,}", 
                ha='center', va='bottom', fontsize=FONT_SIZE_TOTAL, fontweight='bold', color='black')
        
        ax.text(x[i] + width/2, 0, "Comp.", 
                ha='center', va='top', fontsize=FONT_SIZE_SUB_LABEL, color='#333333')

    # 右邊內部數字
    if comp_dn > 0:
        ax.text(x[i] + width/2, comp_dn / 2, f"{int(comp_dn):,}", 
                ha='center', va='center', fontsize=FONT_SIZE_VAL, color='black') 
    if comp_wo > 0:
        ax.text(x[i] + width/2, comp_dn + (comp_wo / 2), f"{int(comp_wo):,}", 
                ha='center', va='center', fontsize=FONT_SIZE_VAL, color='white') 

# ==========================================
# 5. 圖表美化與格式設定
# ==========================================
ax.set_xticks(x)
ax.set_xticklabels(x_labels, fontsize=FONT_SIZE_AXIS, color='black', rotation=ROTATION_X)
ax.tick_params(axis='x', pad=30) 

ax.tick_params(axis='y', labelsize=FONT_SIZE_AXIS, colors='black')
# 🎯 Y 軸標題改為 Quantity
ax.set_ylabel('Quantity', fontsize=FONT_SIZE_AXIS, color='black',fontweight=yLabelFontWeight) 
ax.yaxis.grid(True, linestyle='-', alpha=0.2, color='black')
ax.set_axisbelow(True)

# 邊框設定
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(True)                
ax.spines['left'].set_color('#cccccc')             
ax.spines['bottom'].set_color('#cccccc')

# 圖例設定
ax.legend(loc='upper right', bbox_to_anchor=(1.0, 1.1), ncol=5, frameon=False, 
          fontsize=FONT_SIZE_LEGEND, markerscale=LEGEND_MARKER_SCALE)

ax.set_ylim(0, max_y * 1.25 if max_y > 0 else 100)

plt.subplots_adjust(bottom=0.12, top=0.92, left=0.10, right=0.95)
plt.show()
