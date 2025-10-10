## Task 3: Spatial/Geographical Mapping (Categorical Proxy)

**Instructions:**
- Create a heatmap showing the average price of diamonds by cut (rows) and color (columns).

**Reflection:**
- How does this “spatial” arrangement help you see patterns? What would be harder to see in a table?

# Code
_Copy your Python code from the notebook and paste them below:_

```python
import seaborn as sns
import matplotlib.pyplot as plt

diamonds = sns.load_dataset('diamonds')
pivot = diamonds.pivot_table(index='cut', columns='color', values='price', aggfunc='mean')

plt.figure(figsize=(10, 6))
sns.heatmap(pivot, annot=True, fmt='.0f', cmap='YlOrRd', 
            linewidths=0.5, linecolor='gray', 
            cbar_kws={'label': 'Average Price ($)'})

plt.title('Average Diamond Price by Cut and Color\n(Heatmap Visualization)', 
          fontsize=14, fontweight='bold', pad=20)
plt.xlabel('Color Grade', fontsize=12)
plt.ylabel('Cut Quality', fontsize=12)
plt.xticks(rotation=0)
plt.yticks(rotation=0)

plt.tight_layout()
plt.show()

print("Same data in table format:")
print(pivot.round(0))
```

# Reflection
_Tulis ulang refleksi dari notebook ke dalam Bahasa Indonesia di bawah ini:_

Pola spasial pada heatmap mengubah raw number menjadi bentuk landscape visual, sehingga menjadi lebih mudah mengenali pola dari pada menggunakan tabel bentuk tradisional. Dengan pendekatan gradasi warna dari kuning ke merah, bisa mendapat gambaran besarnya, memungkinkan mata kita untuk dengan cepat mengidentifikasi area panas dan dingin tanpa perlu membaca setiap angka. Kedekatan antar sel juga memungkinkan kita mengamati setiap transisi yang ada serta lonjakan antar kategori, dan susunan ini memungkinkan kita membandingkan beberapa dimensions sekaligus, seperti bagaimana warna diamond dan kualitas tiap slice saling berinteraksi untuk memengaruhi harga. Pada akhirnya, pendekatan ini mengurangi upaya kognitif yang diperlukan untuk memahami data, mengubah analisis numerik yang kompleks menjadi proses pengenalan visual yang cepat dan mudah.
