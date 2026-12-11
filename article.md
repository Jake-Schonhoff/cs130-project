# Does More Protein Mean More Fat?

## Introduction

As a collegiate distance runner, I am very interested in nutrition and how different foods serve different purposes. Protein and fat are both important, especially to athletes, because they are macronutrients that help support energy needs, muscle recovery, and overall health.

I chose to investigate the relationship between protein and fat specifically to see if there were foods that could provide sufficient amounts of both nutrients. Additionally, I wanted to know if foods that are commonly considered sources of protein, such as many meats, were also good sources of fat.

To do this, I used the [CORGIS Food dataset](https://corgis-edu.github.io/corgis/csv/food/) containing 7,083 food entries to help me answer the research question: Is there a relationship between protein and fat content in different foods?


## The Relationship Between Protein and Fat

![Scatter plot showing the relationship between protein and fat](images/protein_fat_scatter.png)

Each dot represents one food entry from the dataset. The x-axis represents protein content, while the y-axis represents fat content. As the visualization displays, many foods are clustered near the origin (bottom left of the graph), indicating that many foods are low in both protein and fat. The correlation coefficient of 0.228 indicates a weak positive linear relationship, meaning that as protein content increases, fat content tends to increase slightly overall. However, many foods with similar protein content have very different amounts of fat. This finding was interesting because it made me question whether I could find foods high in protein but low in fat.

*Note: Nutritional measurements are interpreted as grams per 100 grams of food, based on the assumption documented in my [methodology](methodology.md).*


## Finding High-Protein, Low-Fat Foods

![Bar chart comparing fat content among high-protein foods](images/high_protein_fat.png)

For this visualization and my study alone, I decided to define high-protein foods as containing at least 20 grams of protein and low-fat foods as containing no more than 5 grams of fat per 100 grams of food. Of the 820 high-protein foods, only 178 met my low-fat condition. Approximately 21.71% met both conditions, while 78.29% exceeded the fat threshold. Another interesting finding was that many of the highest-protein foods that met both conditions were nutritional powders and dried seafood. This may be because their nutrients are more concentrated by weight than those of fresh foods. As an endurance athlete, I found these results interesting because they show that there are a variety of options for obtaining protein while also considering how much fat I consume.


## Does Higher Protein Content Mean Higher Fat Content?

![Bar chart comparing average fat content across protein ranges](images/average_fat_by_protein.png)

This bar chart displays four different protein ranges and their corresponding average fat content. The results show a noticeable increase in average fat content between the first and second groups (0 to under 10 grams of protein and 10 to under 20 grams of protein). The average fat content then gradually decreases across the remaining groups. This was a surprising finding because I would have expected fat content to continue increasing rather than decreasing. Instead, the foods with the highest protein content did not have the highest average fat content. These findings are consistent with my original weak positive correlation of 0.228, as fat content does not consistently increase with protein content. Other factors, such as the type of food and its composition, may also play a role, demonstrating that protein content alone is not a reliable indicator of fat content.

## Conclusion

Overall, the results of this investigation indicated that there is a weak positive linear relationship between protein and fat content. These findings differed from my original expectations because I expected the correlation to be stronger, meaning that fat and protein would be more closely linked. Through my findings, I learned that foods high in protein do not necessarily contain high amounts of fat. This is important to me as a collegiate distance runner because it means I should be more conscientious about which foods I consume to meet my nutritional needs. Moving forward, I will pay closer attention to nutritional labels to better understand the nutritional value of different foods.