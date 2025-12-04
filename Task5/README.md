## Task 5: Perceptual Pitfalls

**Instructions:**
- Create two bar plots of average price by cut: one with a truncated y-axis and one with a zero-based y-axis.

**Reflection:**
- How does the y-axis choice affect your perception of the data? Why is this important for ethical data communication?

# Code
_Copy your Python code from the notebook and paste them below:_

```python
import seaborn as sns
import matplotlib.pyplot as plt

diamonds = sns.load_dataset('diamonds')
avg_price_by_cut = diamonds.groupby('cut')['price'].mean().reset_index()

fig, axs = plt.subplots(1, 2, figsize=(14, 5))

axs[0].bar(avg_price_by_cut['cut'], avg_price_by_cut['price'], 
           color='#3498db', edgecolor='black', linewidth=1.2)
axs[0].set_title('Average Diamond Price by Cut\n(Truncated Y-axis)', 
                 fontsize=14, fontweight='bold')
axs[0].set_xlabel('Cut Quality', fontsize=12)
axs[0].set_ylabel('Average Price ($)', fontsize=12)
axs[0].set_ylim(3500, 4100)
axs[0].tick_params(axis='x', rotation=45)
axs[0].grid(axis='y', alpha=0.3)

axs[1].bar(avg_price_by_cut['cut'], avg_price_by_cut['price'], 
           color='#3498db', edgecolor='black', linewidth=1.2)
axs[1].set_title('Average Diamond Price by Cut\n(Zero-based Y-axis)', 
                 fontsize=14, fontweight='bold')
axs[1].set_xlabel('Cut Quality', fontsize=12)
axs[1].set_ylabel('Average Price ($)', fontsize=12)
axs[1].set_ylim(0, max(avg_price_by_cut['price']) * 1.1)  # Start from zero
axs[1].tick_params(axis='x', rotation=45)
axs[1].grid(axis='y', alpha=0.3)

plt.tight_layout()
plt.show()

print("Actual Average Prices:")
for idx, row in avg_price_by_cut.iterrows():
    print(f"{row['cut']:>12}: ${row['price']:,.2f}")
    
print(f"Price Range: ${avg_price_by_cut['price'].min():,.2f} - ${avg_price_by_cut['price'].max():,.2f}")
print(f"Difference: ${avg_price_by_cut['price'].max() - avg_price_by_cut['price'].min():,.2f}")
```

# Reflection
_Tulis ulang refleksi dari notebook ke dalam Bahasa Indonesia di bawah ini:_

Bahkan ketika angka-angka tetap sama, mengubah cara kita menskalakan sumbu y dapat sepenuhnya mengubah cara kita melihat data. Jika grafik dimulai dari angka selain nol, hal ini dapat membuat perbedaan kecil antara kelompok, seperti potongan berlian yang berbeda, terlihat besar dan dramatis. Hal ini bertentangan dengan prinsip proportional ink, yang menyatakan bahwa tinggi batang harus sesuai dengan nilai yang diwakilinya. Misalnya, perbedaan 10% tidak seharusnya terlihat seperti lonjakan 50%. Meskipun sumbu yang dipotong terkadang berguna untuk menyoroti variasi kecil namun berarti dalam data ilmiah, penggunaannya tanpa peringatan yang jelas dapat terasa seperti manipulasi fakta. Sebagai pencerita data, kita memiliki tanggung jawab etis untuk memilih skala yang memberikan pemahaman yang jujur tentang skala dan konteks, memastikan audiens kita memahami data dengan akurat rather than mendapatkan kesan yang terdistorsi.