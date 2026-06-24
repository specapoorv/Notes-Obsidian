## basics
1 . remove columns that has single values using pandas nunique() function (zero variance)
```
df = read_csv(path)
print(df.nunique())

then drop using this snippet 

counts = df.nunique()
to_del_list = [i for i,v in enumerate(counts) if v == 1]
print(to_del_list)
df.drop(to_del_list, axis=1, inplace=True)
```

2 . columns with near zero variance 
// confusing how to deal with this see another resource

3 . drop rows with duplicate data 
```
dups = df.duplicated()
print(df[dups])

df = df.drop_duplicates(inplace=True)
```

## Outliers
- simple method for a gaussian kind of distribution is through standard deviation, we will remove the the data 3 standard devations away from mean, if less data than 2 std dev
we can use same aproach for more than 1 variables too 


- **Interquartile range method** 
	 we first calculate IQR = Q3 - Q1 then lower bound we set as LB = Q1 - 1.5 * IQR and UB = Q3 + 1.5 * IQR, we can increase 1.5 to 3 for extreme outliers only
```
import numpy as np

data = [5, 7, 8, 9, 10, 11, 12, 15, 100]  # 100 is probably an outlier

Q1 = np.percentile(data, 25)  # 8.0
Q3 = np.percentile(data, 75)  # 12.0
IQR = Q3 - Q1                 # 4.0

lower_bound = Q1 - 1.5 * IQR  # 2.0
upper_bound = Q3 + 1.5 * IQR  # 18.0

outliers = [x for x in data if x < lower_bound or x > upper_bound]
print(outliers)  # [100]
```

in boxplot 
![[Pasted image 20250706220152.png]]
![[Pasted image 20250706220232.png]]
these box is IQR the line going through the box(called whisker) is accepted range 


- **Automatic outlier detection** = one class classification
this method works well with less features and struggles with more because of curse of dimensionality

we do unsupervised learning on normal dataset such that model learns what normal is 

- **LOF - local outlier factor** 
	unsupervise outlier detection method 
	perfoms density based scoring, similar to KNN 
	we first do K-distance and k- neghbours if we put k = 3 it calculates the distance of the data to the third closest data point 
	- this gives us the radius for local density estimation
	then it calculates Reachability distance (RD) = max distance between 2 points 
	then calculates LRD (local reachability denstiy) = calculates how far we have to go to find next set of point then it used RD here
	local outlier factor is calculated using LRDs 

depending on the dataset remove outliers if its a mediacl dataset keep the outliers use lof scores as another feature it tells us how dens it is if too high it means very less dense and a rare case so we can say its a rare medical guy etc 

for normal datasets usually removing the outliers is the right choice 
then use PCA to visualise and see if its actually outlier 

```import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.neighbors import LocalOutlierFactor
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

# Step 1: Preprocess
df_features = df.select_dtypes(include='number').drop(columns=['id', 'target'], errors='ignore')
X_scaled = StandardScaler().fit_transform(df_features)

# Step 2: LOF
lof = LocalOutlierFactor(n_neighbors=20, contamination=0.002)
labels = lof.fit_predict(X_scaled)
lof_scores = -lof.negative_outlier_factor_
df['LOF_Score'] = lof_scores

# Step 3: PCA
pca = PCA(n_components=2)
X_pca = pca.fit_transform(X_scaled)
df['PCA1'] = X_pca[:, 0]
df['PCA2'] = X_pca[:, 1]

# Step 4: Use direct score threshold
cutoff = 2.0  # ← set this manually
df['Flagged'] = df['LOF_Score'] > cutoff
outliers = df[df['Flagged']]

# Step 5: Plot with circle overlays
plt.figure(figsize=(10, 6))

# Plot all points
plt.scatter(df['PCA1'], df['PCA2'], c='lightgray', s=30, label='Inliers')
plt.scatter(outliers['PCA1'], outliers['PCA2'], c='red', s=40, label='Outliers')

# Add circles
ax = plt.gca()
for _, row in outliers.iterrows():
    circle = plt.Circle(
        (row['PCA1'], row['PCA2']),
        radius=row['LOF_Score'] * 0.1,  # scaling factor
        edgecolor='red',
        fill=False,
        linewidth=1.5,
        alpha=0.7
    )
    ax.add_patch(circle)

plt.title(f'LOF Outliers (Score > {cutoff}) with Circles')
plt.xlabel('PCA Component 1')
plt.ylabel('PCA Component 2')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()

```

this code works well
contamination tells the model what fraction of data we expect to be outlier 
so iif contamination = 0.05 it takes top 5 percent of highest scores and mark them outliers 
but this is bad method better we put cutoff manually
usualy normal lof score is around 1
above 2  strongly outlier and above 3 4 for sure outlier

```
lof = LocalOutlierFactor(n_neighbors=20, contamination='auto')  # Just get the scores
lof_scores = -lof.negative_outlier_factor_

# Then you decide:
cutoff = 2.0
df['is_outlier'] = (lof_scores > cutoff).astype(int)

```
