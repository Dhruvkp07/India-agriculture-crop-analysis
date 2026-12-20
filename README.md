# India Agriculture Crop Production Analysis

I've always been curious about India's agricultural diversity, so I used Python and pandas in Google Colab to explore crop records by state, district, and year.

## Take a Look at the Analysis

- [View the notebook and its saved outputs on GitHub](./Project_2.ipynb)
- [Open the repository notebook in Google Colab](https://colab.research.google.com/github/Dhruvkp07/India-agriculture-crop-analysis/blob/main/Project_2.ipynb)

## Run the Notebook

The source CSV is not included in this repository. To rerun the analysis in Colab, obtain a copy of the dataset, put `India Agriculture Crop Production.csv` in your own Google Drive under **My Drive**, and run the notebook cells in order. The Drive mount cell asks for access to your account. If the CSV is stored elsewhere, update the path in `pd.read_csv`.

## What the Analysis Shows

- The saved maize table ranks Karnataka, Andhra Pradesh, and Bihar highest in the dataset. The notebook filters to rows labeled `Maize` before summing its derived production column by state.
- The district cell counts distinct labels in the CSV's `District` column. That count describes the dataset's labels and does not establish how many administrative districts are represented.
- The CSV records production in tonnes, bales, and nuts. The notebook applies conversion assumptions to create `New Production` without documenting a source for those assumptions. Treat the cross-crop sums by state and year as exploratory outputs until the conversions are validated. The notebook also does not establish why the 2020–21 sum is lower.

## Future Ideas

This analysis got me thinking about so many questions - seasonal patterns, climate impact on yields, crop diversification strategies. Might dive deeper into predictive modeling next, or explore how weather data correlates with these production trends.

## Contact

Dhruvkp07 - [LinkedIn](https://www.linkedin.com/in/dhruv-kumar-463b27290/) | [Email](kdk751666@gmail.com)
