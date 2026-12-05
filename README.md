# Project_Programming_for_DS

Dataset Description The Titanic Dataset contains information about passengers aboard the Titanic, including their personal details, ticket information, and survival status.

The original dataset consists of 891 records and 12 columns: PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, and Embarked.

For this project, five columns were selected: Age, Sex, Pclass, Survived, and Fare. These columns were chosen to examine the relationship between passenger gender and survival. The Sex column represents passenger gender, while Survived indicates whether a passenger survived (1) or did not survive (0). The Age column represents passenger age, Pclass indicates ticket class (1st, 2nd, or 3rd), and Fare represents the ticket price.

Dataset Source: Kaggle ( https://www.kaggle.com/datasets/yasserh/titanic-dataset/data )

Data Dictionary (Selected Columns)

Survived : Survival status (0 = No, 1 = Yes) .
Pclass : Passenger class (1 = First, 2 = Second, 3 = Third) .
Sex : Passenger's gender (Male or Female) .
Age : Passenger's age in years .
Fare : The fare paid by each passenger .

Research question : Do survival rates differ by gender among Titanic passengers?

In this project, I will use Python and the following libraries /
Pandas: for loading and organizing data.
NumPy: for performing calculations.
Matplotlib: for creating graphs.

## Discussion of Findings

1. Key Findings /
 - Gender and Survival : Female passengers had a much higher survival rate (74%) than male passengers (19%). This indicates a clear difference in survival  - rates by gender and answers the research question .
 - Passenger Class and Survival : First-class passengers had the highest survival rate (63%), while third-class passengers had the lowest (24%).
 - Age and Survival : The average age of non-survivors was 30 years, compared to 28 years for survivors. Most passengers were between approximately 20 and 40 years old.
 - Age and Fare : A very weak positive relationship was found (correlation = 0.0967).

2.Limitation /
 Missing Values : The dataset contained missing Age values, which were replaced using the median. However, the imputed values may not fully reflect the passengers' actual ages and may affect the accuracy of age-related findings .

3. Recommendation /
 Future analysis : Future studies could use additional passenger data and different statistical methods to gain deeper insights into the factors associated with survival rates .

4. Patterns /
 The analysis revealed several patterns in Titanic passenger survival :
 - Gender : Female passengers had higher survival rates than male passengers.
 - Passenger Class : Survival rates decreased from first class to third class.
 - Age : Survivors had a slightly lower average age (28 years) than non-survivors (30 years).
 - Age Distribution : Most passengers were between approximately 20 and 40 years old.

5.Relationships /
 The analysis revealed the following relationships between variables :
 - Gender and Survival : Gender was associated with survival outcomes, with a clear difference in survival rates between male and female passengers.
 - Passenger Class and Survival : Passenger class showed an association with survival, as survival rates varied across the three passenger classes.
 - Age and Survival : A slight difference in average age was observed between survivors and non-survivors .
 - Age and Fare : A very weak positive correlation (0.0967) was found between age and fare, indicating almost no linear relationship between these two numerical variables.

6. General Note /
 The findings of this project represent statistical observations based on the available dataset. They show associations between variables but do not prove cause-and-effect relationships .

## Conclusion
In conclusion, the analysis showed a clear difference in survival rates by gender among Titanic passengers. Female passengers had a much higher survival rate (74%) compared to male passengers (19%). These findings indicate that survival rates differed by gender, answering the research question. However, gender was not necessarily the only factor influencing survival rates, as other factors, such as passenger age and class, may have also played a role.


