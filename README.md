### EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
### DATE: 24-10-2026
### AIM: To implement Cluster and Visitor Segmentation for Navigation patterns in Python.
### Description:
<div align= "justify">Cluster visitor segmentation refers to the process of grouping or categorizing visitors to a website, 
  application, or physical location into distinct clusters or segments based on various characteristics or behaviors they exhibit. 
  This segmentation allows businesses or organizations to better understand their audience and tailor their strategies, marketing efforts, 
  or services to meet the specific needs and preferences of each cluster.</div>
  
### Procedure:
1) Read the CSV file: Use pd.read_csv to load the CSV file into a pandas DataFrame.
2) Define Age Groups by creating a dictionary containing age group conditions using Boolean conditions.
3) Segment Visitors by iterating through the dictionary and filter the visitors into respective age groups.
4) Visualize the result using matplotlib.

### Program:
```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("clustervisitor.csv")

X = df["Age"].values
k = 3

centroids = list(X[:k])

while True:
    clusters = [[] for _ in range(k)]
    labels = []

    for value in X:
        distances = [abs(value - c) for c in centroids]
        cluster = distances.index(min(distances))
        clusters[cluster].append(value)
        labels.append(cluster)

    new_centroids = []

    for cluster in clusters:
        if len(cluster) > 0:
            new_centroids.append(sum(cluster) / len(cluster))
        else:
            new_centroids.append(0)

    if new_centroids == centroids:
        break

    centroids = new_centroids

df["Cluster"] = labels

print("\nComplete Dataset\n")
print(df)

for i in range(k):
    print(f"\nCluster {i}\n")
    print(df[df["Cluster"] == i])



```
### Output:
<img width="791" height="752" alt="image" src="https://github.com/user-attachments/assets/fabcc0f0-2cfc-40ba-a76e-3f8da1f7ea1e" />

<img width="762" height="641" alt="image" src="https://github.com/user-attachments/assets/48febe43-7b1e-4f1c-9ba6-f77b39afbb30" />

<img width="852" height="278" alt="image" src="https://github.com/user-attachments/assets/b2d972af-72d3-4cb3-b028-8aed6c3aca2e" />


### Visualization:
```python
colors = ["red", "blue", "green"]

plt.figure(figsize=(8,5))

for i in range(3):
    cluster_data = df[df["Cluster"] == i]
    plt.scatter(cluster_data["Age"],
                [i] * len(cluster_data),
                color=colors[i],
                s=80,
                label=f"Cluster {i}")

plt.scatter(centroids,
            range(3),
            color="black",
            marker="X",
            s=200,
            label="Centroids")

plt.xlabel("Age")
plt.ylabel("Cluster")
plt.title("Visitor Segmentation using K-Means")
plt.yticks([0, 1, 2], ["Cluster 0", "Cluster 1", "Cluster 2"])
plt.legend()
plt.grid(True)
plt.show()
```
### Output:
<img width="788" height="485" alt="image" src="https://github.com/user-attachments/assets/623a47a1-cba7-4f0d-a14d-4c1e0718b345" />


### Result:
Thus, the K-Means clustering algorithm was successfully implemented, and the visitors were grouped into different clusters and visualized using a scatter plot.
