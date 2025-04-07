# Ideate

### Ideas Addressing Problems

This section covers the problems identified in the problem statement, as well as corresponding ideas that can be used to solve them.

**Problem 1: Scattered News sources**
- Aggregate news from multiple sources (e.g., Bloomberg, Reuters, social media platforms) into one centralized platform
- Daily Digest - send users a curated, personalized summary of top news based on their preferences

**Problem 2: Political Biases, Polarization of Opinion**
- Bias Slider/Filter: tool that adjusts the political spectrum of the news shown (e.g., left, centre, right), this could be determined by NLP.
- Identify and flag bias based on the source (Fox News = right wing; The Guardian = left wing)
- Multiple Source Comparison: Show multiple articles on the same topic from different sources and highlight varying viewpoints
- Neutral Summaries: Use AI to generate unbiased summaries of articles for quick, objective insight

**Problem 3: Misinformation and Lack of Transparency**
- Keep track of aggregation sources to allow news from multiple sources to combat misinformation from one source
- Foster open discussion and characterization/categories of news sources
- Provide a reliability check based on the news source

**Problem 4: Low Incentive, Motivation, and Connection**
- Social component - adding friends onto the app, seeing their reading activity and recommendations
- Implementing gamification - rewards, streaks, medals

**Problem 5: Low Individual Customization Features Available**
- High personalization - custom themes, preset theme options, topic choices
- Algorithm that adjusts what articles are pushed onto feed based on previously explored articles/topics

**Proposed Solution**

The solution proposed is as follows: one, comprehensive, intuitive news app that will act as a centralized source for users to receive news. 
- To solve the first problem, the news aggregation idea will be implemented, which involves the news feed containing articles from a wide variety of sources and perspectives. This solves the first problem better than the daily digest since, from a logistical point of view, news aggregation APIs exist that we can leverage to develop the app. Daily digest requires greater customization which is more nuanced, harder to execute, and does not allow the user to explore the articles as much as news aggregation does. 
- To solve the second problem, a flag will be added to the articles to flag bias based on the source of the article. Filtering out articles will hide articles from certain sources and increase polarization. Multiple source comparison and neutral summaries may be too complex for the scope of this app. So, the bias flag best reduces problem #2 by ensuring that the user can see all articles from different sources and is made aware of the inherent biases within them. This will promote them to form more well-rounded, less biased opinions. 
- To solve the third problem, a reliability check will be used to combat misinformation. An article that is verified means that its source is a reliable. For example, CNN is a reliable news source, whereas Daily Mail is not. The aggregation of news already inherently helps remediate the problem of misinformation. However, the reliability check ensures that users can identify trustworthy information easily, which solves their concern of the amount of misinformation online. 
- To solve the fourth problem, both the social component and gamification component will be used. The social component will foster more engagement on the app from the user's perspective. They will have more incentive to read the news since their friends on the app are reading the news/commenting on articles. The gamification component will motivate the user to follow the news regularly, since doing so will earn them streaks, badges, and awards. Both these solutions solve the fourth problem. 
- To solve the fifth problem, high personalization, such as custom themes, preset themes, and topic choices, will be integrated. Even seemingly small adjustments, such as adjusting the colours and themes, can change the user's experience with the app. Such features will allow the user to customize the app to how they prefer. The algorithm solution may be too complex for this app, and may unintentionally restrict the article topics that appear most frequently on the user's feed. However, the high personalization option should solve the fifth problem.

This combination of ideas is most suitable because, as aforementioned, each idea mitigates or solves the problem it is intended to, while also remaining in the scope of the app. Since each idea chosen solves its respective problem, the culmination of these ideas should solve the entire problem described in the problem statement. Along with this, from a technical point of view, one feature tends to overlap and solve multiple problems. For example, the news aggregation feature will solve problems #1, #2, and #3. There is high synergy between all of the chosen ideas. From a design point of view, these ideas can be easily grouped into three different sections of the app: the home section (news aggregation section), social section, and gamification section. The proposed solution makes it easy to achieve separation of concerns which promotes low coupling. Lastly, from a logistical point of view, one of the main tasks of actually retrieving/aggregating the information can be done using preexisting APIs, making it logistically easier to collect and organize the information.


List of Features
- News aggregation feature: aggregate news
- Read article feature: read the articles that show up on the news feed
- Filter feature: such as filtering by keyword, date, reading time, and category
- Achievements feature: display user's achievements based on their stats
- Social feature: adding friends, seeing friend activity
- Reaction feature: user can like articles/comment on articles (for their friends to see on their friend activity pages)

# Prototype

![image](uploads/985572d6f43c35488a41bd9c5be1e4ab/image.png){width=608 height=356}

![image](uploads/3fdacda173d815294c9f4ad97cbe458f/image.png){width=584 height=383}

# Revisions

**Overall**
- Nearly no deviations made from original design proposal

**Delivered On**

- Aggregating news from multiple news sources, done using the NewsApi
- Developing a political bias flag tagged onto each article for users to identify the bias associated with the source
- Developed a social component allowing users to add friends and view their reactions
- Developed a gamification component by creating a Streaks feature, as well as different missions that the user can work towards.

**Deviations**
- Did not provide a reliability check/verified article feature. This was due to limitations of information provided by the API. However, the API does provide information from a variety of news sources, many of which are reliable or mainstream
- Within the social component, did not include commenting on articles. Users can only react to articles, which their friends can see
- Did not add high personalization in terms of themes/colours on the app. 