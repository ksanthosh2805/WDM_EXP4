### EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
### DATE: 18-19-2025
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
#### Program1:
```
import pandas as pd
df=pd.read_csv('/content/clustervisitor.csv')
df

cluster={'Young':(df['Age']<=30),'Middle':((df['Age'])>30 & (df['Age']<=50)),'Old':(df['Age']>50)}
cluster

count=[]
for g,c in cluster.items():
    visitor=df[c]
    count.append(len(visitor))
    print(f"Visitors in {g} group")
    print(visitor)
    print(count)

import matplotlib.pyplot as plt
plt.figure(figsize=(8, 6))
plt.bar(list(cluster.keys()), count, color='skyblue')
plt.xlabel('Age Groups')
plt.ylabel('Number of Visitors')
plt.title('Visitor Distribution Across Age Groups')
plt.show()
```

#### Program2:
```
df2=pd.read_csv('/content/clustervisitor (Salary).csv')
df2

dfs=df2['Salary']
dfa=df2['Age']
df3=pd.concat([dfs,dfa],axis=1)
df3

from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans

kmeans=KMeans(n_clusters=3,random_state=42)
df3['cluster']=kmeans.fit_predict(df3)
df3

plt.scatter(df3['Age'],df3['Salary'],c=df3['cluster'])
plt.xlabel('Age')
plt.ylabel('Salary')
plt.title('Clustered Data')
plt.show()
```

### Output:
#### Program1:

<img width="408" height="707" alt="Screenshot 2025-09-19 113446" src="https://github.com/user-attachments/assets/8b09cba9-f0ea-40ee-8a69-d374082c36e8" />
<br>

<img width="327" height="571" alt="Screenshot 2025-09-19 113523" src="https://github.com/user-attachments/assets/032469b7-5425-4fb2-a9a7-a7ac799ab4ef" />
<br>

<img width="490" height="786" alt="Screenshot 2025-09-19 113634" src="https://github.com/user-attachments/assets/d2e67286-661c-4bf3-b072-9d620b6110ef" />
<br>

<img width="814" height="607" alt="Screenshot 2025-09-19 113722" src="https://github.com/user-attachments/assets/ce96f87a-a0d4-4e6c-b9dd-29dd1597e446" />
<br>

#### Program2:
<img width="200" height="779" alt="Screenshot 2025-09-19 114347" src="https://github.com/user-attachments/assets/4a1e98ff-440a-4de7-93a3-9f5db9e51325" />
<br>

<img width="390" height="594" alt="Screenshot 2025-09-19 114405" src="https://github.com/user-attachments/assets/16b5afe6-8d0e-43da-b0bd-0935ad2d9d28" />
<br>

<img width="279" height="741" alt="Screenshot 2025-09-19 114423" src="https://github.com/user-attachments/assets/ce8c2973-859a-4ce4-896a-27fd663529a9" />
<br>

<img width="725" height="511" alt="Screenshot 2025-09-19 114441" src="https://github.com/user-attachments/assets/1dcbd612-a7ed-47cb-a9de-2fd758c94c69" />
<br>

### Result:

Thus , The implement of Cluster and Visitor Segmentation for Navigation patterns in Python executed Successfully.
