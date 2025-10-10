# Task 1: Contrast & Color

**Instructions:**
- Create a bar plot showing the average price of diamonds by cut using a low-contrast color scheme.
- Create the same plot using a high-contrast color palette.

**Reflection:**
- Which plot is easier to interpret? Why? Relate your answer to human visual perception.

# Code
```python
import seaborn as sns
import matplotlib.pyplot as plt

diamonds = sns.load_dataset('diamonds')
avg_price_by_cut = diamonds.groupby('cut')['price'].mean().reset_index()

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(14, 5))

low_contrast_colors = ["#F3BBBB", "#D1EAB6", "#A8B0DC", "#DDDFAC", "#DCA8DC"]
ax1.bar(avg_price_by_cut['cut'], avg_price_by_cut['price'], color=low_contrast_colors)
ax1.set_title('Average Diamond Price by Cut\n(Low Contrast - Soft Pastels)', fontsize=14, fontweight='bold')
ax1.set_xlabel('Cut Quality', fontsize=12)
ax1.set_ylabel('Average Price ($)', fontsize=12)
ax1.tick_params(axis='x', rotation=45)
ax1.grid(axis='y', alpha=0.3)

high_contrast_colors = ['#FF0000', '#00FF00', '#0000FF', '#FFFF00', '#FF00FF']
ax2.bar(avg_price_by_cut['cut'], avg_price_by_cut['price'], color=high_contrast_colors)
ax2.set_title('Average Diamond Price by Cut\n(High Contrast - Vibrant Colors)', fontsize=14, fontweight='bold')
ax2.set_xlabel('Cut Quality', fontsize=12)
ax2.set_ylabel('Average Price ($)', fontsize=12)
ax2.tick_params(axis='x', rotation=45)
ax2.grid(axis='y', alpha=0.3)

plt.tight_layout()
plt.show()

print("Average Price by Cut:")
print(avg_price_by_cut)
```

# Reflection

Kontras yang tinggi pada grafik tersebut membuat lebih mudah dilirik atau mencuri perhatian dari mata kita. Kita tidak perlu pusing untuk mengenali pola ketika sudah jelas terkait pola, warna, dan sebagainya. Sehingga, otak juga memproses dengan lebih cepat. Di sisi lain, warna pastel lembut memiliki warna yang sama dan terlihat lebih pudar, sehingga lebih sering membuat kebingungan dalam membedakan antara batang-batang diagram tersebut. Tapi, warna yang lembut tidak menjadikan mata kita sakit saat melihatnya.
