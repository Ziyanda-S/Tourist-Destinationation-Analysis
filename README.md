Tourism Data Analysis in Iran
Project Overview
This project focuses on analyzing tourism-related data in Iran using Python in Google Colab. The dataset contains information about provinces, climate, tourist attractions, natural landmarks, and tourism statistics from 2015 to 2021. The objective is to extract insights from the data and visualize trends that can be useful for tourism planning and development.

Data Sourcing
The dataset used in this analysis was uploaded manually into Google Colab using the google.colab library with the command:

from google.colab import files
uploaded = files.upload()
This allows users to upload local CSV files for processing. The dataset provides information about different provinces in Iran, their climates, locations, historical sites, and other tourism-related attributes.

Data Preprocessing and Exploration
After loading the dataset into a Pandas DataFrame, I performed various preprocessing steps such as:

Checking for missing values
Renaming columns for better readability
Converting categorical data to numerical values for easier analysis
Load the dataset
file_path = 'iran_tourism_data.csv' df = pd.read_csv(file_path)

Display basic dataset information
df.info() df.head()

Analysis and Visualization
I generated multiple visualizations to explore the dataset and identify trends in tourism across different provinces.

1. Distribution of Tourism Attractions in Different Provinces
To visualize the number of historical sites, museums, and natural attractions in different provinces:

Select relevant columns
tourism_features = ['Museum', 'Historical mosque', 'Church', 'Castle', 'Lake', 'waterfall', 'River'] province_tourism = df.groupby('province')[tourism_features].sum()

Heat map
Interpretation:

The heatmap helps identify which provinces have the highest concentration of tourism-related attractions.
Certain provinces have more historical and cultural sites, while others are rich in natural attractions like lakes and waterfalls.
Components of the Graph X-Axis (Horizontal) & Y-Axis (Vertical):
Both axes represent the same two time periods:

2015-2018 (Before COVID-19)

2019-2021 (During COVID-19 and its impact)

Color Gradient (Color Bar on the Right):

Red (Closer to 1): Strong positive correlation (very similar patterns).

Blue (Closer to 0): Weak correlation (less similarity).

The values in this graph range from 0.92 to 1.

Numerical Values Inside Squares:

These are correlation coefficients ranging from -1 to 1.

1.00 (Perfect correlation, meaning identical patterns).

0.92 (Strong correlation, but with some differences).

What This Graph Shows This heatmap measures how similar tourism numbers were across the two time periods.
Interpretation of Values: 2015-2018 vs. 2015-2018: Correlation is 1 (perfect correlation).

This makes sense because it's the same data compared to itself.

2019-2021 vs. 2019-2021: Correlation is 1 (perfect correlation).

Again, expected because it's the same dataset.

2015-2018 vs. 2019-2021: Correlation is 0.92

This means there is still a strong relationship between tourism before and after 2019, but it's not a perfect match.

Some provinces may have experienced greater declines than others, leading to a small variation.

2019-2021 vs. 2015-2018: Correlation is 0.92

This reinforces the idea that, while tourism trends before 2019 still influenced 2019-2021, the numbers were lower.

What This Means in Context The high correlation (0.92) suggests that tourism trends from 2015-2018 still influenced the trends in 2019-2021, but with some decreases.
The drop from 1.00 to 0.92 means that COVID-19 reduced tourism numbers, but not randomly.

Provinces that were popular before 2019 (like Khorasan Razavi and Tehran) likely remained relatively popular, but with fewer visitors.

If the correlation had been much lower (e.g., 0.5 or less), it would indicate a total shift in travel patterns, meaning some provinces lost tourism much more than others.

Final Summary This heatmap shows a strong correlation (0.92) between tourism before and after COVID-19.
Tourism trends remained similar, but total numbers declined.

Provinces that were top tourist destinations before 2019 likely remained relatively strong even during the decline.

The impact of COVID-19 was uniform, meaning no drastic shifts in the most visited provinces.

2. Tourism Growth Over Time
To analyze the change in tourist visits from 2015-2018 compared to 2019-2021:

Bar chart to show tourism growth
This bar graph visualizes the number of tourists that visited various provinces in Iran between 2015 and 2018. Let’s break it down in detail:

Components of the Graph Title: The title of the graph, "Number of Tourists per Province (2015 - 2018)," indicates that this data represents tourist numbers in each Iranian province over four years (2015–2018).
X-Axis (Horizontal Axis): The X-axis represents the different provinces in Iran.

Each label corresponds to a specific province, such as Tehran, Esfahan, Fars, Khorasan Razavi, and Mazandaran.

The names are rotated to fit within the graph, making them more readable.

Y-Axis (Vertical Axis): The Y-axis represents the number of tourists visiting each province.

The scale is in millions (10^7), meaning that a value of 1.0 represents 10 million tourists.

Bars: Each bar represents the total number of tourists who visited a province from 2015 to 2018.

The height of the bars shows the magnitude: taller bars indicate more tourists, while shorter bars indicate fewer tourists.

Key Observations from the Data Provinces with the Highest Tourist Numbers (Tallest Bars) Khorasan Razavi has the tallest bar, indicating that it had the highest number of tourists (over 18 million).
This is expected because Khorasan Razavi is home to Mashhad, the most important religious city in Iran, attracting millions of pilgrims annually.

Tehran also has a very high number of tourists (over 12 million).

Being the capital city of Iran, Tehran attracts tourists for its historical sites, museums, and business opportunities.

Mazandaran and Fars have significant tourist numbers (both over 9 million).

Mazandaran is known for its coastal attractions by the Caspian Sea.

Fars is home to Shiraz and Persepolis, which are major cultural and historical landmarks.

Provinces with Moderate Tourist Numbers Esfahan, Golestan, and Gilan also attract a high number of visitors (5-10 million range).

Esfahan is famous for its Persian architecture, bridges, and mosques.

Gilan and Golestan are known for their forests, mountains, and Caspian Sea resorts.

Provinces with the Lowest Tourist Numbers (Shortest Bars) Some provinces, such as Zanjan, Ilam, Yazd, and Qazvin, have the shortest bars.

These provinces receive fewer tourists, possibly due to geographical challenges, fewer historical attractions, or lack of infrastructure.

Ilam and Zanjan are more remote and mountainous, which may limit tourist access.

Yazd is historically significant but has a desert climate, which may discourage some tourists.

Understanding the Trend and What It Means Religious Tourism is a Major Factor: Khorasan Razavi (Mashhad) dominates due to religious tourism.
Capital Cities and Economic Hubs Attract More Tourists: Tehran, Esfahan, and Fars are popular due to business, history, and culture.

Nature and Coastal Regions Are Popular: Provinces along the Caspian Sea (Mazandaran, Gilan, Golestan) have a high number of visitors due to their natural beauty.

Desert and Remote Provinces Have Fewer Visitors: Desert regions such as Yazd and Ilam attract fewer tourists compared to cities with historical sites and coastal attractions.

Conclusion This graph provides insight into Iran’s tourism landscape between 2015 and 2018. It highlights how:

Religious, historical, and coastal tourism are the primary drivers of tourist numbers.

Remote and desert regions receive fewer visitors.

Major cities with developed infrastructure attract significantly more tourists.

This analysis can be useful for tourism development, investment in infrastructure, and promoting less-visited provinces to balance the flow of visitors across the country. 🚀

Interpretation:

This bar chart allows us to see which provinces experienced growth or decline in tourism.
The impact of global events, such as the COVID-19 pandemic, can be observed in the data.
3. The Relationship Between Climate and Tourism
To determine if certain climates attract more tourists:

# Count plot for climate types
plt.figure(figsize=(8, 5))
sns.countplot(x='climate', data=df, palette='coolwarm')
plt.title('Distribution of Tourism Based on Climate')
plt.xlabel('Climate')
plt.ylabel('Number of Provinces')
plt.xticks(rotation=45)
plt.show()
Interpretation:

Certain climates may have more tourism potential due to favorable weather conditions.
Mountainous and tropical regions may be more attractive for tourism activities.
4. Impact of UNESCO Heritage Sites on Tourism
To see if UNESCO registration affects tourism numbers:

Box plot for UNESCO heritage sites vs tourism
Tourism Distribution Per Province (2015 - 2018) This graph is a box plot (or a similar type of distribution plot) that represents the distribution of tourist numbers across different Iranian provinces from 2015 to 2018. Below is a detailed breakdown of each component and its significance.

Components of the Graph Title "Tourism Distribution Per Province (2015 - 2018)"
This indicates that the graph displays how the number of tourists varies across different provinces in Iran over the four-year period.

X-Axis (Horizontal Axis) Provinces of Iran are labeled along the X-axis.

Each name represents a specific province that was analyzed in terms of its tourism numbers.

Some notable provinces include:

Tehran (capital city)

Esfahan and Fars (historically and culturally significant)

Mazandaran and Gilan (coastal provinces)

Khorasan Razavi (home to Mashhad, a religious center)

Y-Axis (Vertical Axis) This axis represents the number of tourists who visited each province between 2015 and 2018.

The scale is in millions (10^7), meaning a value of 1.0 = 10 million tourists.

Box Plot Components (Or Similar Distribution Markers) Each province has a small horizontal line or marker, which shows the spread of tourist numbers in that province.

Unlike bar graphs, which display absolute totals, box plots or distribution plots show the variation in data.

Key Observations from the Data Provinces with the Highest Tourism Numbers Khorasan Razavi has the highest number of tourists (over 18 million).
This aligns with expectations since Mashhad, located in this province, is a major religious pilgrimage site.

Tehran follows with around 12 million tourists, likely due to its status as the capital, business hub, and cultural center.

Mazandaran and Gilan also attract a large number of visitors due to their Caspian Sea resorts and natural landscapes.

Provinces with Moderate Tourist Numbers Esfahan, Fars, and Golestan receive between 5 to 10 million tourists.

Esfahan and Fars are known for their historical landmarks, including Persepolis and Naqsh-e Jahan Square.

Golestan is a nature-rich province with forests and scenic spots.

Provinces with the Lowest Tourist Numbers Provinces such as Zanjan, Ilam, Yazd, and Qazvin have the shortest horizontal lines, indicating low tourist numbers.

Possible reasons:

Zanjan and Ilam are remote and have difficult access.

Yazd, despite its historical significance, is located in a desert and may not be a prime choice for mass tourism.

What This Graph Tells Us Tourism is not evenly distributed across provinces. Some areas receive millions of visitors, while others receive far fewer.
Religious tourism is a dominant factor, as seen with Khorasan Razavi (Mashhad).

Natural attractions (Caspian Sea provinces) and historical sites (Esfahan, Fars) are also key tourism drivers.

More remote and desert provinces see lower numbers, likely due to accessibility and climate.

Conclusion This graph provides insight into tourism trends in Iran between 2015-2018, showing how religious sites, nature, and historical landmarks drive tourist numbers. It also highlights the regional imbalances in tourism, which could be useful for future tourism development plans
Interpretation:

The presence of UNESCO heritage sites may significantly impact the number of tourists visiting a province.
Provinces with UNESCO-listed sites tend to have higher tourist numbers on average.
Conclusion
This project provided an in-depth analysis of tourism trends in Iran based on provincial data. We explored:

The distribution of attractions across different provinces.
Changes in tourism numbers over time.
The impact of climate and UNESCO heritage sites on tourism.
These insights can help policymakers and tourism planners enhance strategies to promote tourism growth in Iran.
