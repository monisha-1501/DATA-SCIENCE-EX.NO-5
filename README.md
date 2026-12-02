# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
import pandas as pd 
import numpy as np 
import seaborn as sns 
import matplotlib.pyplot as plt
```

# Line Plot:
```
marks=[13,45,63,78] 
student=['ABC','QOR','EFB','TOB'] 
plt.plot(marks,student) 
plt.xlabel('Marks') 
plt.ylabel('Student name')
plt.show()
```
<img width="765" height="660" alt="image" src="https://github.com/user-attachments/assets/de3afdf0-1df0-4a3d-a90b-4c2548897308" />

```
student=['A','B','C','D'] 
attendence=[90,85,73,88] 
plt.plot(attendence,student) 
plt.xlabel('Attendence') 
plt.ylabel('Student name') 
plt.show()
```
<img width="770" height="557" alt="image" src="https://github.com/user-attachments/assets/348581dd-57c2-4c5f-bca7-2cc39bdb85ee" />


# Scatter Plot:
```
x=[10,20,30,40,50] 
y=[100,200,300,400,500] 
plt.scatter(x,y,label='stars',color='green',marker='*',s=30) 
plt.show()
```
<img width="773" height="506" alt="image" src="https://github.com/user-attachments/assets/81aa0f95-caa0-46b6-82bb-4b28d6a3e3ba" />

```
x=np.arange(0,15) 
y=np.arange(0,15) 
x
y
plt.scatter(x,y,c='r')
plt.xlabel('X axis')
plt.ylabel('y axis')
plt.title('Scatter plot')
plt.show()
```
<img width="768" height="626" alt="image" src="https://github.com/user-attachments/assets/c5f94806-510e-47bf-9f9f-13c799055cbc" />


# Pie Chart:
```
act=['eat','sleep','work','play'] 
slices=[3,7,8,6] 
color=['r','y','g','b'] 
plt.pie(slices,labels=act,colors=color,startangle=90,shadow=True,explode=(0.1,0.1,0.1,0.1),radius=1.2,autopct='%1.1f%%') 
plt.legend() 
plt.show()
```
<img width="734" height="566" alt="image" src="https://github.com/user-attachments/assets/bded0e86-7601-4604-b8e0-7d2dc5141c8e" />

```
feedback=['Good','excellent','Perfect','Ok'] 
slices=[4,10,3,8] 
color=['y','r','b','g'] 
plt.pie(slices,labels=feedback,colors=color,startangle=90,shadow=True,explode=(0.1,0.1,0.1,0.1),radius=1.2,autopct='%1.1f%%') 
plt.legend()
plt.show()
```
<img width="740" height="547" alt="image" src="https://github.com/user-attachments/assets/5dca9135-3fb1-4e0a-afce-f1a05e5a83ea" />

# Area Chart:
```
x = [1, 2, 3, 4, 5] 
y1 = [10, 12, 14, 16, 18] 
y2 = [5, 7, 9, 11, 13] 
y3 = [2, 4, 6, 8, 10]
plt.fill_between(x, y1, color='blue') 
plt.fill_between(x, y2, color='green')
plt.plot(x, y1, color='red')
plt.plot(x, y2, color='black')
plt.legend(['y1','y2']) 
plt.show()
```
<img width="740" height="617" alt="image" src="https://github.com/user-attachments/assets/d22ca311-f234-48ec-8f9a-5b67566ddac9" />

# Bar Chart:
```
height = [10, 24, 36, 40, 5]
names = ['one', 'two', 'three', 'four', 'five'] 
c1=['red', 'green'] 
c2=['b', 'g']
plt.bar (names, height, width=0.8, color=c1) 
plt.xlabel('x - axis')
plt.ylabel('y - axis') 
plt.title('My bar chart!') 
plt.show()
```
<img width="742" height="637" alt="image" src="https://github.com/user-attachments/assets/2f8ef870-7488-4b18-9d10-5569b2c024b5" />

# Histogram:
```
x = [2,1,6,4,2,4,8,9,4,2,4,10,6,4,5,7,7,3,2,7,5,3,5,9,2,1] 
plt.hist(x, bins = 10, color='blue', alpha=0.5)
plt.show()
```

<img width="776" height="481" alt="image" src="https://github.com/user-attachments/assets/d9262ea1-5428-41b3-a2e8-05ef6cf8c5a4" />


# Box Plot:
```
np.random.seed(0)
data=np.random.normal(loc=0, scale=1, size=100)
data
```
<img width="762" height="420" alt="image" src="https://github.com/user-attachments/assets/347c5b0e-e53b-432e-9da9-b05149dd046d" />


```
fig, ax= plt.subplots() 
ax.boxplot(data) 
ax.set_xlabel('Data')
ax.set_ylabel('Values') 
ax.set_title('Box Plot')
```

<img width="747" height="597" alt="image" src="https://github.com/user-attachments/assets/e6f63a6a-65e8-4602-a06c-b38e06ea6843" />

# Summary:
This program uses the Matplotlib library in Python to perform different data visualization techniques. It creates various plots to represent data graphically and understand patterns, trends and distributions.

The following visualizations are implemented:
1. Line Plot: Shows changes in data using lines.
2. Scatter Plot: Displays the relationship between two variables.
3. Pie Chart: Represents data as percentages or proportions.
4. Area Chart: Shows trends using filled areas.
5. Bar Chart: Compares values across different categories.
6. Histogram: Displays the frequency distribution of data.
7. Box Plot: Shows data distribution, median, quartiles and outliers.

# Result:
Thus, all the data visualization techniques of matplotlib has been implemented.
