
# Final Report and Reflection

## Introduction

Throughout this project, we wanted to understand the different factors that influence compensation in the software development industry. Our dataset consisted of **30,903 respondents and 212 variables**. We focused on work settings, programming languages, education, professional experience, and job responsibilities. We wanted to understand which of these factors are associated with higher compensation and how our findings could help someone who is starting or advancing their career in software development.

---

## Guided Investigation I: Remote Work and Compensation

From our first investigation, we found that remote workers had the highest average compensation at **$114,563**, followed by hybrid workers at **$103,950** and in-person workers at **$93,419**. However, we realized that looking only at the average could give someone unrealistic expectations because extremely high salaries can increase the average.

We also looked at the relationship between professional experience and compensation. Remote workers had a stronger correlation of **0.162** compared to in-person workers, who had a correlation of **0.033**. However, both correlations were weak. This suggests that professional experience alone does not explain much of the difference in compensation within these groups. Other factors, such as job position, country, and education, could also influence compensation.

---

## Guided Investigation II: Programming Languages and Compensation

In our second investigation, we wanted to see if developers who work with Rust or Go earn more than developers who work with Python or Java. We found a difference in average compensation of approximately **$14,475** in favor of Rust and Go. However, our permutation test gave us a p-value of **0.18508**, meaning that we did not have enough statistical evidence to reject our null hypothesis.

After receiving feedback from Professor Mullins, we decided to investigate why our permutation test produced this result. We found that some respondents reported extremely high compensation, including values as high as $30 million. These values increased the spread of our permutation distribution.

After removing the highest 1% of compensation values, our p-value decreased from **0.18508 to 0.00010**. The standard deviation of our permutation distribution also decreased by approximately 84%. This helped us understand how much extreme values can influence statistical results, especially when using the mean.

However, we decided to keep our original results because we cannot confirm whether those extremely high compensation values were incorrect. We used this additional analysis to understand how sensitive our results were to extreme values.

---

## Original Research Question 1: Education and Compensation

For our first original research question, we wanted to understand if developers with a master's degree earn more than developers with a bachelor's degree at the beginning of their careers.

We decided to focus on working developers in the United States with zero to five years of professional experience. We did this because compensation can vary significantly between countries, and we wanted to compare people at similar stages of their careers.

Since we are testing two original hypotheses, we decided to use a **significance level of 0.025** for each test. We divided 0.05 by two to reduce the chances of getting a false positive across our two tests.

We also decided to use the median instead of the mean because the median is less affected by extremely high compensation values, as we saw in our previous investigations.

Our results showed that developers with a master's degree had a median annual compensation of **$109,750**, compared to **$99,000** for developers with a bachelor's degree. This represents a difference of **$10,750**, or approximately **10.9%**.

Even though master's degree holders earned more in our sample, our permutation test gave us a p-value of **0.03180**, which was higher than our significance level of 0.025. Therefore, we **failed to reject our null hypothesis**. We also removed the highest 1% of compensation values to see if extreme values were influencing our results, but our conclusion remained the same.

Based on our findings, getting a master's degree could be associated with higher compensation, but we do not have enough statistical evidence to support this conclusion at our chosen significance level. Someone considering graduate school should also consider the cost of education, the time it takes to complete the degree, and the professional experience they could gain during that time.

---

## Original Research Question 2: Management and Compensation

For our second original research question, we wanted to understand if developers who combine management and coding responsibilities earn more than developers who focus on senior technical positions.

For this investigation, we focused on working developers in the United States with more than five and up to fifteen years of professional experience. We expected developers with management responsibilities to earn more because they have additional responsibilities.

However, our results showed the opposite of what we expected. Developers who combined management and coding had a median compensation of **$167,500**, while senior or staff-level individual contributors had a median compensation of **$180,000**. This represents a difference of **$12,500** in favor of senior technical contributors.

Our permutation test gave us a p-value of **0.87401**, which was higher than our significance level of 0.025. Therefore, we **failed to reject our null hypothesis**. After removing the highest 1% of compensation values, our conclusion remained the same.

We found these results interesting because we initially assumed that having management responsibilities would lead to higher compensation. However, our results did not support this assumption. Based on our sample, developers do not necessarily need to move into management to have a well-paying career. Continuing to develop their technical skills and specializing in a particular area could also be a good career path.

---

## Reflection

One of the biggest challenges we faced throughout this project was dealing with missing values. We found that **179 out of our 212 variables** had more than 50% of their values missing. Specifically, **56.29% of respondents** did not report their annual compensation. We decided not to replace these missing values with zero because not reporting a salary does not mean that someone earns nothing.

Another challenge was dealing with extreme values. Some respondents reported compensation above $30 million in our overall dataset, and we also found unrealistic values in the number of AI tools used. This helped us understand why the mean is not always the best way to represent a dataset. Because of this, we decided to use the median for our original research questions.

We also realized that comparing developers from different countries was not necessarily the best approach because compensation and labor markets are different around the world. Our dataset included respondents from **169 countries**, which is why we decided to focus on the United States for our final investigations. Even though this reduced our sample size, it allowed us to make more meaningful comparisons.

When working with the programming language data, we also had to consider that developers could use multiple programming languages. We had to create groups carefully to avoid counting the same respondent in both groups. We also encountered some coding errors throughout the project, such as trying to use our cleaned dataset before running the cells that created it. This helped us understand the importance of keeping our code organized and making sure the notebook runs in the correct order.

One of the most important things we learned was that **having a large difference between two groups does not necessarily mean that the difference is statistically significant**. This was something we experienced in our programming language investigation and our education investigation. We also learned that our results will not always support what we initially expected, as we saw in our management investigation.

Overall, this project helped us understand how important data cleaning, visualization, and statistical testing are when making conclusions from a dataset. We learned that understanding the data and explaining the results are just as important as writing the code.

---

## Conclusion

Based on our findings, there is not one specific factor that guarantees higher compensation in the software development industry. Remote work, higher education, programming languages, and professional responsibilities can all be associated with compensation, but there are many other factors that need to be considered.

One limitation of our project is that our data is based on survey responses, meaning that some information could be missing or inaccurate. Since more than half of our respondents did not report their compensation, our results may not represent all developers. We also did not account for every factor that could influence compensation, such as company size, location within the United States, or industry. Another limitation is that our analysis shows relationships between different variables and compensation, but it does not prove that one factor directly causes someone to earn more.

Overall, our project helped us better understand the software development industry and how different career decisions could be related to compensation. Most importantly, we learned to question our initial assumptions and use statistical evidence to support our conclusions instead of relying only on averages or personal expectations.
