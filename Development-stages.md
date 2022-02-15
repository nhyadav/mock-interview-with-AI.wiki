# **Development Life Cycle Machine Learning Model**

***
1. **_EDA (Exploratory Data Analysis):_**
EDA is the first stage of the Machine Learning model development, in this stage developers are going to explore the data and remove the noise data from the raw data. the main task of this stage is to visualize the data that can make an understanding of the data, which will help developers to make a decision for the next steps.
collected data is called raw data that contains more noisy data that we need to remove. in the raw data, there are 24 categories of resumes. that is mentioned in below with visualization.
> - HR
![HR](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_HR.png)
![HR](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_HR.png)
> - DESIGNER
![DESINER](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_DESIGNER.png)
![DESIGNER](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_DESIGNER.png)
> - INFORMATION_TECHNOLOGY
![INFORMATION TECHNOLOGY](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_INFORMATION_TECHNOLOGY.png)
![INFORMATION TECHNOLOGY](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_INFORMATION_TECHNOLOGY.png)
> - TEACHER
![TEACHER](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_TEACHER.png)
![TEACHER](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_TEACHER.png)
> - ADVOCATE
![ADVOCATE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_ADVOCATE.png)
![ADVOCATE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_ADVOCATE.png)
> - BUSINESS_DEVELOPMENT
![BUSINESS_DEVELOPMENT](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_BUSINESS_DEVELOPMENT.png)
![BUSINESS_DEVELOPMENT](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_BUSINESS_DEVELOPMENT.png)
> - HEALTHCARE
![HEALTHCARE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_HEALTHCARE.png)
![HEALTHCARE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_HEALTHCARE.png)
> - FITNESS
![FITNESS](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_FITNESS.png)
![FITNESS](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_FITNESS.png)
> - AGRICULTURE
![AGRICULTURE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_AGRICULTURE.png)
![AGRICULTURE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_AGRICULTURE.png)
> - BPO
![BPO](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_BPO.png)
![BPO](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_BPO.png)
> - SALES
![SALES](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_SALES.png)
![SALES](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_SALES.png)
> - CONSULTANT
![CONSULTANT](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_CONSULTANT.png)
![CONSULTANT](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_CONSULTANT.png)
> - DIGITAL_MEDIA
![DIGITAL_MEDIA](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_DIGITAL_MEDIA.png)
![DIGITAL_MEDIA](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_DIGITAL_MEDIA.png)
> - AUTOMOBILE
![AUTOMOBILE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_AUTOMOBILE.png)
![AUTOMOBILE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_AUTOMOBILE.png)
> - CHEF
![CHEF](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_CHEF.png)
![CHEF](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_CHEF.png)
> - FINANCE
![FINANCE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_FINANCE.png)
![FINANCE](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_FINANCE.png)
> - APPAREL
![APPAREL](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_APPAREL.png)
![APPAREL](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_APPAREL.png)
> - ENGINEERING
![ENGINEERING](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_ENGINEERING.png)
![ENGINEERING](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_ENGINEERING.png)
> - ACCOUNTANT
![ACCOUNTANT](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_ACCOUNTANT.png)
![ACCOUNTANT](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_ACCOUNTANT.png)
> - CONSTRUCTION
![CONSTRUCTION](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_CONSTRUCTION.png)
![CONSTRUCTION](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_CONSTRUCTION.png)
> - PUBLIC_RELATIONS
![PUBLIC_RELATIONS](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_PUBLIC_RELATIONS.png)
![PUBLIC_RELATIONS](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_PUBLIC_RELATIONS.png)
> - BANKING
![BANKING](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_BANKING.png)
![BANKING](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_BANKING.png)
> - ARTS
![ARTS](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_ARTS.png)
![ARTS](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_ARTS.png)
> - AVIATION
![AVIATION](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_wordcloud_AVIATION.png)
![AVIATION](https://github.com/nhyadav/mock-interview-with-AI/blob/main/plots/eda_frequency_distribution_AVIATION.png)