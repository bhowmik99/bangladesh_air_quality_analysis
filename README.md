# Bangladesh Urban Air Pollutant & AQI Explorer

This is a small data analysis project I built while learning Python (Pandas, NumPy, Matplotlib, Seaborn). I wanted to combine my civil/environmental engineering background with the data skills I'm picking up, so I used a real, publicly available dataset on Bangladesh's air quality and tried to actually dig into it, not just make a few charts.

## What's in here

I looked at 25 years (2000–2025) of hourly air quality data across cities in Bangladesh, and tried to answer a few basic questions:
- Has air quality gotten better or worse over time?
- Which months/seasons are worst?
- Which cities have the cleanest/most polluted air?
- Which pollutant seems to matter most?
- How often is the air actually unhealthy to breathe?

## A thing I didn't expect to find

While looking at Dhaka's long-term trend, something looked off — the data before 2022 was *too* smooth (every pollutant rising in an almost perfect straight line for 22 years straight), and then things broke in a strange way right around 2022 (carbon monoxide jumped by roughly 150-300x, while PM2.5/PM10 suddenly reversed direction). 

I didn't just brush past this — I checked the city IDs, checked the lat/lon coordinates, and compared my numbers against a couple of real published studies on Dhaka's air quality to see which period actually looks trustworthy. I couldn't fully resolve *why* this happens (the dataset doesn't explain it), but I documented what I found honestly instead of ignoring it. That whole investigation is in the notebook, mainly in the trend analysis section.

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn — all inside Jupyter Notebook.

## Data source

[Bangladesh Air Quality Index (AQI) Dataset (2000–2025)](https://data.mendeley.com/datasets/9j447cynb9/2), from Mendeley Data.

The CSV is too big to upload here (~96MB), so if you want to run this yourself:
1. Download it from the link above
2. Drop it into a `data/` folder in this repo
3. Update the file path in the first code cell if needed

## References I used to sanity-check my findings

- Salam, A. et al. (2021). *Long-Term (2003–2019) Air Quality, Climate Variables, and Human Health Consequences in Dhaka, Bangladesh.* Frontiers in Sustainable Cities. [Link](https://www.frontiersin.org/journals/sustainable-cities/articles/10.3389/frsc.2021.681759/full)
- World Bank data, as cited in [this Atlantic Council piece](https://www.atlanticcouncil.org/blogs/energysource/bangladeshs-air-quality-is-among-the-worlds-worst-what-can-be-done/) on Bangladesh's air quality.

## What I'd do next

- Try this same analysis with a bigger version of this dataset that covers more cities
- Add a machine learning model to actually forecast AQI, not just describe past trends
- Maybe bring in health or population data to look at who's most exposed

## Note

This is a learning project, not a peer-reviewed study — I'm still early in learning Python and data analysis, and I tried to be upfront in the notebook about where the data has problems rather than hiding them.
