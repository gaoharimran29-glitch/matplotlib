# Matplotlib

This is a guide to create some graph to visualize the datasets and for better data preprocessing in machine learning.

## 1. Line Plot

```python
# Import matplotlib library
import matplotlib.pyplot as plt  

# Data for months and sales
months = [1, 2, 3, 4]  
sales = [1000 , 1500 , 1200 , 1800]  

# Create a line plot
plt.plot(months, sales , 
         color='blue' ,          # line color
         linestyle='--' ,        # dashed line
         linewidth=2 ,           # thickness of line
         marker='o' ,            # round markers at each data point
         label='2025 sales data' # legend label
        )

# Add X and Y axis labels
plt.xlabel("Months")  
plt.ylabel("sales")  

# Add title
plt.title('Monthly sales data report')  

# Show legend in upper left with fontsize
plt.legend(loc='upper left' , fontsize=12)  

# Add grid lines
plt.grid(color='gray' , linestyle=':' , linewidth=1)  

# Set axis limits
plt.xlim(1 , 5)  
plt.ylim(0 , 2000)  

# Save plot as image file
plt.savefig('line_plot.png' , dpi=300 , bbox_inches='tight')  

# Show the plot
plt.show()
```
**Output:**

![Line_plot](/matplotimages/line_plot.png)

---
## 2. Bar Graph

```python
import matplotlib.pyplot as plt  

# Data
months = [1, 2, 3, 4]  
sales = [1000 , 1500 , 1200 , 1800]  

# Create bar chart
plt.bar(months, sales , 
        color='orange' ,          # bar color
        label='2025 sales data'   # legend label
       )

# Axis labels and title
plt.xlabel("Months")  
plt.ylabel("sales")  
plt.title('Monthly sales data report')  

# Legend + grid + axis limits
plt.legend(loc='upper left' , fontsize=12)  
plt.grid(color='gray' , linestyle=':' , linewidth=1)  
plt.xlim(1 , 5)  
plt.ylim(0 , 2000)  

# Show plot
plt.show()
```
**Output:**

![Bar Graph](/matplotimages/bar_graph.png)

---
## 3. Pie Chart

```python
import matplotlib.pyplot as plt  

# Data
months = ['M1' , 'M2' , 'M3' , 'M4']  
sales = [1000 , 1500 , 1200 , 1800]  

# Create pie chart
plt.pie(sales , 
        labels=months ,                       # labels for slices
        autopct='%1.1f%%' ,                   # show percentage with 1 decimal
        colors=['gold' , 'skyblue' , 'lightgreen' , 'coral'] # custom colors
       )

# Add legend and title
plt.legend()  
plt.title('Revenue Contribution By region')  

# Show chart
plt.show()
```
**Output:**

![Pie Chart](/matplotimages/pie_chart.png)

---
## 4. Histogram
```python
import matplotlib.pyplot as plt  

# Data
scores=[45,67,89,56,78,88,92,60,74,81,59,66,75,82,90,85,70,73,68,77]  

# Create histogram
plt.hist(scores , 
         bins=5 ,         # divide data into 5 ranges
         color='purple'   # histogram color
        )

# Labels and title
plt.xlabel('Scores Ranges')  
plt.ylabel('Number of Students')  
plt.title('Score distribution of Students')  

# Add legend (optional but empty here)
plt.legend()  

# Show plot
plt.show()
```
**Output:**

![Histogram](/matplotimages/histogram.png)

---
## 5. Scatter Plot

```python
import matplotlib.pyplot as plt  

# Data
hours_studied = [1,2,3,4,5,6,7,8]  
exam_scores = [50,55,60,65,70,75,80,85]  

# Create scatter plot
plt.scatter(hours_studied , exam_scores , 
            color='green' ,      # dot color
            marker='o' ,         # marker style
            label='Student Data' # legend label
           )

# Axis labels and title
plt.xlabel('Hours Studied')  
plt.ylabel('Exam Scores')  
plt.title('Relationship between study and time')  

# Add legend + grid
plt.legend()  
plt.grid(True)  

# Show plot
plt.show()
```
**Output:**

![Scatter Plot](/matplotimages/scatter_plot.png)

---
