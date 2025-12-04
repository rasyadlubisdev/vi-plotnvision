## Task 4: Interactivity (Optional Bonus)

**Instructions:**
- Use Plotly (or another interactive library) to create an interactive scatter plot of carat vs. price, colored by cut.

**Reflection:**
- What insights can you gain from interacting with the plot that you might miss in a static plot?

# Code
_Copy your Python code from the notebook and paste them below:_

```python
import plotly.express as px
import seaborn as sns

diamonds = sns.load_dataset('diamonds')
sample = diamonds.sample(1000, random_state=2)

fig = px.scatter(sample, 
                 x='carat', 
                 y='price', 
                 color='cut',
                 title='Interactive Diamond Price vs. Carat by Cut Quality',
                 labels={'carat': 'Carat', 'price': 'Price ($)', 'cut': 'Cut Quality'},
                 hover_data=['color', 'clarity', 'depth', 'table'],
                 color_discrete_sequence=px.colors.qualitative.Set2,
                 opacity=0.7)

fig.update_layout(
    title_font_size=16,
    title_x=0.5,
    hovermode='closest',
    template='plotly_white',
    legend=dict(
        title=dict(text='Cut Quality'),
        yanchor="top",
        y=0.99,
        xanchor="left",
        x=0.01
    )
)

fig.update_traces(marker=dict(size=8, line=dict(width=0.5, color='DarkSlateGrey')))

fig.show()

print(f"Dataset contains {len(sample)} diamonds")
print(f"Cut categories: {sample['cut'].unique().tolist()}")
```

# Reflection
_Tulis ulang refleksi dari notebook ke dalam Bahasa Indonesia di bawah ini:_

Dengan fitur seperti detail-on-demand, grafik interaktif mengubah data dari gambar statis menjadi percakapan aktif yang memungkinkan pengguna menemukan wawasan yang lebih mendalam. Mengarahkan kursor ke grafik interaktif menampilkan nilai harga dan karat yang tepat, serta dimensi tambahan seperti kejernihan dan kedalaman, sehingga memudahkan untuk menganalisis nilai yang menyimpang tanpa kehilangan konteks, sementara grafik statis hanya menampilkan posisi umum titik-titik. Sementara penyaringan legenda memungkinkan kita untuk mengisolasi kategori tertentu dan menghilangkan kebisingan untuk perbandingan yang lebih jelas, fitur seperti zoom dan pan membantu membersihkan area yang padat di mana titik-titik tumpang tindih. Pada akhirnya, interaktivitas ini memungkinkan pengguna untuk mengikuti rasa ingin tahu mereka dan menemukan pola yang sebaliknya akan tetap tersembunyi dalam visualisasi statis, mengubah pengalaman dari pemantauan pasif menjadi eksplorasi aktif.
