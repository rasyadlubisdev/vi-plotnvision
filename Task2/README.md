## Task 2: Preattentive Features

**Instructions:**
- Make a scatter plot of carat vs. price for a random sample of 500 diamonds.
- Highlight diamonds with the “Ideal” cut in a distinct color, and all others in a neutral color.

**Reflection:**
- How quickly can you spot the “Ideal” cut diamonds? Why is this important in visualization?

# Code
_Copy your Python code from the notebook and paste them below:_

```python
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

diamonds = sns.load_dataset('diamonds')
sample = diamonds.sample(500, random_state=1)
sample['highlight'] = np.where(sample['cut'] == 'Ideal', 'Ideal', 'Other')

plt.figure(figsize=(10, 6))

other_diamonds = sample[sample['highlight'] == 'Other']
plt.scatter(other_diamonds['carat'], other_diamonds['price'], 
            c='lightgray', alpha=0.5, s=30, label='Other Cuts', edgecolors='none')

ideal_diamonds = sample[sample['highlight'] == 'Ideal']
plt.scatter(ideal_diamonds['carat'], ideal_diamonds['price'], 
            c='#FF4500', alpha=0.8, s=40, label='Ideal Cut', edgecolors='black', linewidths=0.5)

plt.title('Diamond Price vs. Carat\n(Highlighting Ideal Cut)', fontsize=14, fontweight='bold')
plt.xlabel('Carat', fontsize=12)
plt.ylabel('Price ($)', fontsize=12)
plt.legend(loc='upper left', frameon=True, shadow=True)
plt.grid(True, alpha=0.3, linestyle='--')

plt.tight_layout()
plt.show()

print(f"Total diamonds in sample: {len(sample)}")
print(f"Ideal cut diamonds: {len(ideal_diamonds)} ({len(ideal_diamonds)/len(sample)*100:.1f}%)")
print(f"Other cut diamonds: {len(other_diamonds)} ({len(other_diamonds)/len(sample)*100:.1f}%)")
```

# Reflection
_Tulis ulang refleksi dari notebook ke dalam Bahasa Indonesia di bawah ini:_

Sistem visual kita secara otomatis mendeteksi warna yang unik dalam waktu kurang dari 250 milidetik, sebelum kita bahkan menyadarinya. Penggunaan warna sebagai saluran visual utama, desian ini secara signifikan mengurangi beban kognitif, artinya penonton tidak perlu memerika sabel atau mencari data poin satu per satu. Efisiensi ini sangat penting untuk eksplorasi data, karena memungkinkan kita untuk mengenali pola, kluster, dan penyimpangan dalam kategori Ideal dengan sekilas. Pada akhirnya, memanfaatkan pemicu visual alami ini merupakan bagian fundamental dari visualisasi yang efektif karena membuat informasi kompleks terasa intuitif dan mudah dipahami dalam sekejap.
