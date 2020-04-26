# KDM
## ICP 12
### ROHITA GOPARAJU - 7

### OBJECTIVE 1: The data in spam.csv file has a class imbalance issue. 
Usually there are various techniques to handle class imbalance in the data, but the two widely used one are:
a. Random Oversampling: Randomly duplicate examples in the minority class.
b. Random Undersampling: Randomly delete examples in the majority class.

### STEPS FOLLOWED:

* First, I read the data by storing it in My Drive.

![Screen Shot 2020-04-26 at 6 22 26 PM](https://user-images.githubusercontent.com/22124420/80322786-ee674b80-87ec-11ea-934b-08b257825daf.png)

* Let's see how the original data looks.

![Screen Shot 2020-04-26 at 6 33 42 PM](https://user-images.githubusercontent.com/22124420/80322787-eeffe200-87ec-11ea-9fcd-b177eff2a514.png)

* After applying undersampling, i.e. duplicating the data in the minority class, the change looks like this:

![Screen Shot 2020-04-26 at 6 34 15 PM](https://user-images.githubusercontent.com/22124420/80322788-ef987880-87ec-11ea-929d-66ce8de90794.png)

* Before oversampling:

![Screen Shot 2020-04-26 at 6 34 36 PM](https://user-images.githubusercontent.com/22124420/80322790-f0310f00-87ec-11ea-8595-8a0202952a1b.png)

* Oversampling of the data, i.e. removing random data in the majority class, makes it look like:

![Screen Shot 2020-04-26 at 6 35 36 PM](https://user-images.githubusercontent.com/22124420/80322791-f0310f00-87ec-11ea-8287-16db69f23d9e.png)

### OBJECTIVE 2: 
ICP Tasks

### STEPS FOLLOWED:
* Solve the data imbalance issue with either random Undersampling or random oversampling.

**Before Up/Down Sampling**

![Screen Shot 2020-04-26 at 6 33 42 PM](https://user-images.githubusercontent.com/22124420/80322787-eeffe200-87ec-11ea-9fcd-b177eff2a514.png)

**Up Sampling**

![Screen Shot 2020-04-26 at 6 35 36 PM](https://user-images.githubusercontent.com/22124420/80322791-f0310f00-87ec-11ea-8287-16db69f23d9e.png)

**Down Sampling**

![Screen Shot 2020-04-26 at 6 34 15 PM](https://user-images.githubusercontent.com/22124420/80322788-ef987880-87ec-11ea-929d-66ce8de90794.png)

* Report on new class ratio
**After under sampling:** the class ratio is 25% for spam and 75% for ham i.e., 747 for spam and 1494 for ham
![Screen Shot 2020-04-26 at 6 51 09 PM](https://user-images.githubusercontent.com/22124420/80323147-2cfe0580-87ef-11ea-9639-7c47c4d5d09a.png)

**After over sampling:** the class ratio is 50% each for ham and spam i.e., 4825 for ham and 4825 for spam
![Screen Shot 2020-04-26 at 6 51 26 PM](https://user-images.githubusercontent.com/22124420/80323148-2d969c00-87ef-11ea-9240-9b74feb660c0.png)

* Compare the model performance on this modified data. 

![Screen Shot 2020-04-19 at 6 28 10 PM](https://user-images.githubusercontent.com/22124420/80323137-240d3400-87ef-11ea-83f4-c4fd7794e2b0.png)
![Screen Shot 2020-04-19 at 6 52 52 PM](https://user-images.githubusercontent.com/22124420/80323138-253e6100-87ef-11ea-952b-456c417ae254.png)
![Screen Shot 2020-04-26 at 6 49 16 PM](https://user-images.githubusercontent.com/22124420/80323140-25d6f780-87ef-11ea-9e97-0a7a2f510dd5.png)
![Screen Shot 2020-04-26 at 6 49 43 PM](https://user-images.githubusercontent.com/22124420/80323141-266f8e00-87ef-11ea-9381-60931d59ba09.png)