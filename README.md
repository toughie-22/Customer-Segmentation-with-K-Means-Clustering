# Customer-Segmentation-with-K-Means-Clustering
This project applies K-Means Clustering to a customer dataset to uncover meaningful customer groups based on their annual income and spending score.
The analysis helps identify customer segments that businesses can target with tailored strategies, making it a classic example of unsupervised learning in marketing analytics.

🚀 Key Highlights:

i.Used Annual Income and Spending Score as clustering features.

ii.Applied the Elbow Method to find the optimal number of clusters.

iii.Built a 5-cluster KMeans model with k-means++ initialization.

iv.Visualized customer groups with clear scatter plots.

v.Interpreted cluster characteristics (e.g., high earners/low spenders, low earners/high spenders, etc.).

🛠️ Tech Stack:

i.Python

ii.Pandas, NumPy – data wrangling

iii.Matplotlib, Seaborn – visualization

iv.Scikit-learn – clustering (KMeans)

📂 Project Structure
├── kmeans clustering.ipynb   # Main notebook
├── customers.csv             # Dataset
└── README.md                 # Documentation

⚡ Workflow:

i.Load the dataset (customers.csv).

ii.Explore and clean the data.

iii.Select relevant features (Annual Income, Spending Score).

iv.Use the Elbow Method to determine k.

v.Train KMeans clustering with k=5.

vi.Visualize and interpret the clusters.

📊 Example Results:

i.Cluster 1 (Red): High income, low spending

ii.Cluster 2 (Blue): Average income & spending

iii.Cluster 3 (Green): High income, high spending (target segment)

iv.Cluster 4 (Cyan): Low income, high spending

v.Cluster 5 (Magenta): Low income, low spending

▶️ Getting Started:
1. Clone the repo
git clone https://github.com/your-username/kmeans-customer-segmentation.git
cd kmeans-customer-segmentation

2. Install dependencies
pip install -r requirements.txt

3. Run the notebook
jupyter notebook "kmeans clustering.ipynb"

🎯 Future Work:

i.Extend clustering with more features (e.g., age, gender, product preferences).

ii.Deploy as an interactive dashboard with Streamlit/Flask.

iii.Compare results with other clustering algorithms (DBSCAN, Agglomerative).
