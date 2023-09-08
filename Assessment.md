## The following assessment criteria are adopted to evaluate the fulfillment of the learning outcomes: 

|Assessment Aspect | Percentage 100 %|
|:-|:-|
|Accuracy |20 %|
|Quality of the polygons|30%|
|Understanding  |30%|
|Practical skills |20%|

### Accuracy
The accuracy can be measured from the confusion matrix using the following equation:

 _ACC =number of samples in the diagonal / number of all samples._

The accuracy enhances as it approaches the value "1". Refer to the [code](https://github.com/Amira-AlSamawi/LearningUnit-speciesDistributionPrediction/blob/main/Module3_code.r) of module 3 for the implementation using R.

### Quality of the polygons
As the accuracy highly depends on the polygons, and high accuracy might be misleading if there were only a few polygons or they were chosen from only a few classes, the quality of the polygons must be considered. For this, the following questions must be answered to assess the quality of the polygons:

1- How many polygons are constructed? A reasonable number would be between 20 and 80

2- Are the polygons equally distributed between different land cover classes(number and size of polygons for each class)? There must be sufficient polygons from each class.

3- What is the range of the size of the polygons? Too small polygons will not contain sufficient sample points, and too big polygons might be noisy. The polygons on the ocean might be big as no other classes are expected in that region.

### Understanding  
A discussion with students might be conducted to evaluate their understanding. The following questions might be asked during the discussion:

1- What is the effect of the radius size around the settlement?

2- If you have a low classification accuracy, what are some possible ways to enhance it?


### Practical skills
Students gained skills can be evaluated in terms of their ability to use platforms, train models, and write clean code.

|Dimension of performance |Not acceptable| Pass| Satisfactory| Highly Satisfactory| Best expectable outcome|
|:-|:-|:-|:-|:-|:-|
|R studio||||||				
QGIS	||||||					
Machine learning ||||||						
