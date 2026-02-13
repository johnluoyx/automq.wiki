







## Overview

Confluent's flagship event, Current 2025 in Bengaluru, delivered significant product announcements including Tableflow advancements and general availability of Confluent Cloud for Apache Flink. The event, formerly known as Kafka Summit Bangalore, marked the first Current conference in the Asia-Pacific region, highlighting India's growing importance in the global data streaming ecosystem. With 45 speakers across 35\+ sessions, the conference showcased how organizations are leveraging data streaming technologies for real-time applications and generative AI use cases, featuring success stories from companies like Swiggy and announcing strategic partnerships with Databricks and Jio Platforms.

## Event Overview and Significance

Confluent Current 2025 made its debut in Bengaluru, India on March 19, 2025, at the Sheraton Grand Bengaluru Whitefield, marking a significant milestone as the first-ever Current conference in the Asia-Pacific region\[1\]\[2\]. The event, previously known as Kafka Summit Bangalore, brought together 45 speakers who delivered more than 35 dynamic sessions focused on data streaming technologies\[1\]\[3\]. This transformation from Kafka Summit to Current Bengaluru reflects the evolution of Confluent's vision beyond Kafka to encompass a broader data streaming ecosystem.

The conference timing is particularly notable as it represents Confluent's decision to kick off its 2025 global series from India, underscoring the country's strategic importance in the data streaming landscape\[1\]. As Kamal Brar, Senior Vice President, APAC at Confluent, emphasized, India represents "a critical hub for the global data streaming community"\[3\]. The event's location in Bengaluru, often considered India's technology capital, further reinforces this strategic focus on the region's growing technological capabilities and market potential.

The conference featured keynote sessions delivered by Confluent's leadership team, including Jay Kreps, Co-founder and CEO, and Shaun Clowes, Chief Product Officer\[1\]\[2\]. These sessions not only outlined Confluent's product roadmap but also highlighted the company's vision for the future of data streaming technologies in powering real-time applications and AI-driven innovations across various sectors and use cases.

## Major Product Announcements and Innovations

### Tableflow: Bridging Operational and Analytical Data

One of the most significant announcements at Current Bengaluru was the advancement of Tableflow, Confluent's solution for accessing operational data from data lakes and warehouses\[7\]. This technology breakthrough enables streaming data in Confluent Cloud to be accessed in popular open table formats, creating new possibilities for analytics, real-time AI, and next-generation applications\[7\]. The announcement marked a critical step in Confluent's vision to bridge the gap between operational and analytical data systems.

Tableflow's general availability for Apache Iceberg support represents a major milestone, allowing organizations to leverage this open table format for their streaming data needs\[7\]. Additionally, through an expanded partnership with Databricks, Confluent announced an early access program for Delta Lake integration, further extending Tableflow's capabilities\[7\]\[10\]. These developments are complemented by enhanced data storage flexibility and seamless integrations with leading catalog providers, including AWS Glue Data Catalog and Snowflake's managed service for Apache Polaris\[7\].

The strategic importance of Tableflow lies in its ability to continuously update tables used for analytics and AI with the exact same data from business applications connected to Confluent Cloud\[7\]. This ensures that analytical systems and AI applications are powered by the most current, high-quality data, addressing a fundamental challenge in enterprise data architecture where operational and analytical systems are often disconnected or poorly synchronized.

![](https://image.automq.com/wiki/blog/confluent-current-bangaluru-key-takeaways-2025/1.png)



### Confluent Cloud for Apache Flink: Streamlining Real-Time Processing

The general availability announcement of Confluent Cloud for Apache Flink across AWS, Google Cloud, and Microsoft Azure platforms marked another major highlight of the event\[8\]. This fully managed service enables organizations to process data in real-time and create high-quality, reusable data streams without the complexities of infrastructure management\[8\]. With this release, Confluent strengthens its position as a leading provider of cloud-native, serverless Flink services.

Confluent Cloud for Apache Flink enables customers to effortlessly filter, join, and enrich data streams using Flink, which has become the de facto standard for stream processing\[8\]. The service promises high-performance and efficient stream processing at any scale, without the complexities of infrastructure management that traditionally burden organizations implementing such solutions\[8\]. Furthermore, it offers Kafka and Flink as a unified platform with fully integrated monitoring, security, and governance capabilities\[8\].

The significance of this announcement extends to several key use cases highlighted during the conference. These include creating streaming data pipelines for vector databases to support generative AI applications, enabling more accurate real-time alerts for event-driven applications, and powering faster decisions through real-time analytics\[8\]. Organizations across various sectors, from food delivery services to financial institutions, can leverage these capabilities to transform their operations and customer experiences.

## Strategic Partnerships Driving Innovation

### Confluent and Databricks: Powering Real-Time AI

The expansion of Confluent's partnership with Databricks emerged as a central theme at Current Bengaluru 2025, focusing on integrating their respective data streaming and intelligence platforms to enable real-time AI-driven decision-making for enterprises\[10\]. This strategic collaboration directly addresses a critical market gap revealed in their research: only 22% of enterprises currently feel confident that their IT infrastructure can support new AI applications\[10\].

The enhanced partnership introduces new integrations between Confluent's Tableflow and Databricks' Unity Catalog, providing bidirectional integration with Delta Lake\[10\]. This technical architecture offers three key advantages: bidirectional data flow enabling real-time operational data synchronization, unified governance through Unity Catalog integration, and automated metadata management for enhanced data discovery\[10\]. By combining Confluent's expertise in real-time data streaming with Databricks' leadership in data lakehouse architecture, the partnership aims to fundamentally transform how organizations implement and leverage AI capabilities.

This collaboration positions both companies to capture a larger share of the rapidly growing enterprise AI market\[10\]. For Confluent, it extends their reach beyond traditional data streaming into the AI/ML workflow ecosystem, while for Databricks, it strengthens their data lakehouse architecture with robust real-time streaming capabilities essential for modern AI applications\[10\]. The integration fundamentally changes the economics of enterprise AI implementation by eliminating the need for custom integration development and reducing data engineering overhead.

![](https://image.automq.com/wiki/blog/confluent-current-bangaluru-key-takeaways-2025/2.png)



### Expanding Regional Presence Through Key Alliances

Confluent's growing commitment to the Indian market was highlighted through strategic regional partnerships announced at the event. Notably, the company has partnered with Jio Platforms to support Jio Cloud Services, making Confluent Cloud available in the Jio India West region for Indian businesses\[9\]. This partnership enables local organizations to leverage Confluent's data streaming capabilities while meeting regional data sovereignty and performance requirements.

The event also showcased how Confluent is powering India's startup ecosystem, with partnerships featuring prominent companies such as Swiggy, Mobile Premier League \(MPL), Meesho, PhonePe, Dream11, and Shiprocket\[5\]\[9\]. These collaborations demonstrate Confluent's growing influence in India's technology landscape and its role in enabling digital transformation across various sectors of the Indian economy.

## Customer Success Stories: Real-World Impact

### Swiggy: Revolutionizing Food Delivery with Real-Time Data

The most comprehensive customer case study featured at Current Bengaluru was Swiggy, India's leading on-demand convenience platform serving millions across nearly 700 cities\[14\]\[15\]. Swiggy has implemented Confluent's fully managed data streaming platform to manage over 3 billion orders efficiently, requiring instant insights and precise coordination between restaurants, delivery partners, and consumers\[15\].

By transitioning from open-source Apache Kafka to Confluent's managed cloud service, Swiggy achieved several significant improvements in their operations\[14\]. The shift freed their data team from infrastructure maintenance burdens, allowing them to focus on innovation rather than system upkeep\[14\]. One concrete example highlighted was Swiggy's ability to provide precise delivery ETAs in their app by processing live data from restaurants, delivery partners, and traffic conditions using Apache Flink\[14\]. This capability processes data as it streams in—without waiting for batches—providing customers with instant delivery time estimates.

Another key benefit for Swiggy has been elastic scaling during peak demand periods such as festivals\[14\]\[15\]. Confluent's platform automatically adjusts resources to match demand spikes, ensuring no data lags or discrepancies disrupt Swiggy's ecosystem even under extreme load conditions\[15\]. Additionally, improved visibility into data flow helps Swiggy detect and resolve workflow inefficiencies, while Confluent's one-click governance capabilities ensure secure and controlled data management\[15\].

### Broader Ecosystem Impact

Beyond Swiggy, Current Bengaluru showcased how other Indian companies are leveraging Confluent's platform to transform their operations. Representatives from companies including Uber, Dream11, PhonePe, and Shiprocket shared their real-world experiences implementing data streaming solutions\[1\]\[2\]. These sessions provided practical insights into navigating implementation challenges and maximizing the value of data streaming technologies across various industry contexts.

The event highlighted how Confluent is enabling these organizations to meet the evolving expectations of modern consumers in 2025—particularly in fast-moving industries where real-time data processing is crucial for competitive advantage\[14\]. Today's consumers, shaped by a digital-first world, demand more than speed; they expect predictability, clarity, and personalized experiences that can only be delivered through sophisticated real-time data systems\[14\].

## Industry Trends and Future Direction

### The Rise of Real-Time Data for AI Applications

A dominant theme throughout Current Bengaluru was the critical role of data streaming in powering AI applications and innovations. According to Confluent's 2024 Data Streaming Report highlighted at the event, 90% of respondents believe data streaming platforms can lead to more product and service innovation in AI and ML development\[13\]. This represents a significant shift in how organizations view data streaming—no longer as just an operational technology but as a strategic enabler for advanced AI capabilities.

The conference emphasized how data streaming is evolving from a specialized technology to a foundational component of enterprise architecture. With 86% of respondents citing data streaming as a strategic or important priority for IT investments and 91% viewing data streaming platforms as critical for achieving data-related goals, the technology is clearly moving into the mainstream of enterprise data strategy\[13\]. This perspective was reinforced through numerous technical sessions and customer stories demonstrating how organizations are leveraging data streaming to build and deploy AI-powered applications.

Speakers at the event highlighted how traditional batch processing models are undergoing significant changes, with customers eager to adopt cutting-edge technology that enables real-time processing\[11\]. The year 2025 was positioned as potentially being an "inflection year" for this transformation, particularly with the growing demand for real-time processing driven by AI advancements\[11\]. As Jay Kreps noted in his keynote, "We're all about making your data work for you, whenever you need it and in whatever format is required"\[7\].

### Evolving Data Streaming Landscape

Current Bengaluru also provided insights into the broader data streaming ecosystem and its evolution heading into 2025 and beyond. The event highlighted emerging trends such as new startups developing around the Kafka protocol, the growth of streaming databases like Materialize and RisingWave, and the expansion of Stream Processing SaaS providers\[12\]. Traditional data management vendors like MongoDB and Snowflake were also discussed as they attempt to incorporate streaming capabilities into their offerings\[12\].

The conference emphasized how the deployment model for data streaming is evolving from self-managed, partially managed, and fully managed approaches to a more streamlined categorization of self-managed, BYOC \(Bring Your Own Cloud), and cloud-native solutions\[12\]. This reflects the maturing of the market and the increasing importance of cloud-native approaches for modern data architectures.

## Confluent's Growth and Investment in India

### Expanding Regional Presence

Current Bengaluru 2025 showcased Confluent's significant investment and growth in the Indian market. The company announced that it had exceeded its India headcount target for 2024, growing staff by more than 50% against an initial plan of 25%\[9\]. This growth was driven by increasing demand across sectors such as BFSI \(Banking, Financial Services, and Insurance), digital-native firms, and telecom companies\[9\].

Building on this momentum, Confluent announced plans to expand its India workforce by at least another 20% in 2025, with roles spanning engineering, sales, customer solutions, finance, operations, legal, and marketing functions\[9\]. This expansion reflects India's strategic importance to Confluent's global operations, with engineering teams in India fully managing the company's Confluent Platform and Connect portfolio\[9\]. Jay Kreps emphasized this point during the event, noting that "a highly talented team in India" represents "not just engineering but all parts of the company"\[9\].

### Market Expansion and Business Performance

The event highlighted Confluent's growing business presence in India, with customers including prominent companies like Swiggy, Meesho, and MPL\[9\]. The company's recent partnership with Jio Platforms to support Jio Cloud Services further demonstrates its commitment to the Indian market\[9\]. Rubal Sahni, Area Vice President and Country Manager for Confluent India, noted emerging opportunities beyond the company's traditional focus areas: "GCCs, legacy enterprises, manufacturing, and IoT use cases are seeing a surge in adoption. These verticals are becoming key revenue contributors alongside our core focus areas like BFSI, telcos, and digital natives"\[9\].

This regional growth reflects Confluent's strong global business performance, with subscription revenue rising 24% to USD 251 million in the fourth quarter of 2024, while Confluent Cloud revenue increased 38% to USD 138 million\[9\]. The company achieved a non-GAAP operating margin of 5%, marking its third consecutive quarter of positive margin\[9\]. These results underscore the growing market demand for data streaming technologies and Confluent's leadership position in this expanding space.

## Technical Sessions and Community Engagement

### Diverse Learning Opportunities

Current Bengaluru offered attendees a rich array of learning experiences through more than 35 technical sessions delivered by distinguished engineers, architects, and community leaders\[1\]\[2\]. These sessions ranged from short lightning talks to in-depth technical deep dives, providing practical insights and implementation guidance for organizations at various stages of their data streaming journey\[1\]\[3\]. Presentations from tech practitioners at companies like Swiggy, Uber, Dream11, PhonePe, and Shiprocket offered valuable real-world perspectives on implementing and scaling data streaming solutions\[1\]\[2\].

The event featured tailored content streams based on experience levels, job roles, and industries, ensuring relevance for a diverse audience of attendees\[6\]. Technical sessions covered key technologies including Apache Kafka, Apache Flink, and Apache Iceberg, with a particular focus on how these technologies can power real-time applications and generative AI use cases\[1\]\[3\]. Attendees also had the opportunity to explore the latest tools and solutions through an expo hall featuring technology providers across the data streaming ecosystem\[1\]\[2\].

### Community Building and Inclusion Initiatives

Beyond technical content, Current Bengaluru featured several initiatives aimed at fostering community connection and inclusivity. A notable highlight was the Women in Tech Lunch hosted by Confluent's Women's Inclusion Network, offering career and leadership advice from industry leaders\[1\]\[2\]. This event underscores Confluent's commitment to promoting diversity and inclusion within the technology sector and the data streaming community specifically.

The conference also included networking opportunities for attendees to connect with data streaming enthusiasts and discover new ways to leverage data in real-time\[1\]\[2\]. These community-building activities are particularly significant given India's prominence in the global Kafka ecosystem—with more than 30% of the world's Kafka community members located in APAC and India alone being home to the second largest Kafka community globally, after the U.S.\[4\].

## Conclusion: The Future of Data Streaming

Current Bengaluru 2025 showcased Confluent's vision for data streaming as a foundational technology enabling real-time applications, advanced analytics, and AI innovations. The event highlighted how data streaming is evolving from a specialized technology to an essential component of modern data architecture, particularly as organizations seek to deliver more responsive, personalized experiences to their customers.

The product announcements, partnerships, and customer stories presented at the conference demonstrate the growing maturity and business impact of data streaming technologies. As organizations increasingly prioritize real-time data processing to drive decision-making and customer experiences, platforms like Confluent are positioned to play a central role in the next generation of enterprise applications.

With its significant investments in India and strategic focus on emerging technologies like AI, Confluent appears well-positioned to capitalize on the growing demand for data streaming solutions. Current Bengaluru 2025 not only showcased the company's current capabilities but also provided a glimpse into how data streaming will continue to transform businesses and industries in the years ahead.



If you find this content helpful, you might also be interested in our product [AutoMQ](https://automq.com/). AutoMQ is a cloud-native alternative to Kafka by decoupling durability to S3 and EBS. 10x Cost-Effective. No Cross-AZ Traffic Cost. Autoscale in seconds. Single-digit ms latency. AutoMQ now is [source code available](https://github.com/AutoMQ/automq) on github. Big Companies Worldwide are Using AutoMQ. Check the following case studies to learn more:

- [Grab: Driving Efficiency with AutoMQ in DataStreaming Platform](https://www.youtube.com/watch?v=IB8sh639Rsg)

- [Palmpay Uses AutoMQ to Replace Kafka, Optimizing Costs by 50%\+](https://www.automq.com/blog/palmpay-uses-automq-to-replace-kafka)

- [AutoMQ help Geely Auto\(Fortune Global 500) solve the pain points of Kafka elasticity in the V2X scenario](https://www.automq.com/blog/automq-help-geely-auto-solve-the-pain-points-of-kafka-elasticity-in-the-v2x-scenario)

- [How Asia’s Quora Zhihu uses AutoMQ to reduce Kafka cost and maintenance complexity](https://www.automq.com/blog/how-asias-quora-zhihu-use-automq-to-reduce-kafka-cost-and-maintenance-complexity)

- [XPENG Motors Reduces Costs by 50%\+ by Replacing Kafka with AutoMQ](https://www.automq.com/blog/xpeng-motors-reduces-costs-by-50-by-replacing-kafka-with-automq)

- [Asia's GOAT, Poizon uses AutoMQ Kafka to build observability platform for massive data\(30 GB/s)](https://www.automq.com/blog/asiax27s-goat-poizon-uses-automq-kafka-to-build-a-new-generation-observability-platform-for-massive-data)

- [AutoMQ Helps CaoCao Mobility Address Kafka Scalability During Holidays](https://www.automq.com/blog/automq-helps-caocao-mobility-address-kafka-scalability-issues-during-mid-autumn-and-national-day)

- [JD.com](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)[ x AutoMQ x CubeFS: A Cost-Effective Journey at Trillion-Scale Kafka Messaging](https://www.automq.com/blog/jdcom-automq-cubefs-trillion-scale-kafka-messaging)

![](https://image.automq.com/wiki/blog/confluent-current-bangaluru-key-takeaways-2025/3.png)



### References:

1. [Confluent kicks off Current 2025 in Bengaluru](https://www.business-standard.com/content/press-releases-ani/confluent-kicks-off-current-2025-in-bengaluru-125031200681_1.html)

2. [Confluent kicks off Current 2025 in Bengaluru](https://www.tribuneindia.com/news/business/confluent-kicks-off-current-2025-in-bengaluru/)

3. [Confluent kicks off Current 2025 in Bengaluru](https://gazetinternational.com/confluent-kicks-off-current-2025-in-bengaluru/)

4. [Confluent hosts first Kafka Summit in APAC](https://cxotoday.com/press-release/confluent-hosts-first-kafka-summit-in-apac/)

5. [Current 2025 Bangalore - Arsh Goyal's LinkedIn Post](https://www.linkedin.com/posts/arshgoyal_current-data-confluent-activity-7308516580886228993-Hysx)

6. [Current Bengaluru 2025 - Rubal Sahni's LinkedIn Post](https://www.linkedin.com/posts/rubalsahni_current-bengaluru-2025-activity-7299860135626129408-zL9R)

7. [Confluent Announces TableFlow General Availability](https://www.confluent.io/press-release/confluent-announces-tableflow-general-availability/)

8. [Confluent Announces General Availability of Confluent Cloud for Apache Flink](https://www.businesswire.com/news/home/20240319709811/en/Confluent-Announces-General-Availability-of-Confluent-Cloud-for-Apache-Flink%C2%AE-Simplifying-Stream-Processing-to-Power-Next-Gen-Apps)

9. [Confluent grows India workforce by 50% in 2024](https://www.businessworld.in/article/confluent-grows-india-workforce-by-50-in-2024-plans-20-increase-this-year-551152)

10. [Confluent and Databricks Partner to Usher in New Age of Real-time](https://www.stocktitan.net/news/CFLT/confluent-and-databricks-partner-to-usher-in-new-age-of-real-time-83mw8eectqol.html)

11. [Confluent is at an inflection point](https://www.reddit.com/r/stocks/comments/1io3txt/confluent_is_at_an_inflection_point/)

12. [The Data Streaming Landscape 2025](https://www.kai-waehner.de/blog/2024/12/04/the-data-streaming-landscape-2025/)

13. [New Confluent Global Report Finds Data Streaming Accelerates AI Development](https://www.businesswire.com/news/home/20240605852155/en/New-Confluent-Global-Report-Finds-Data-Streaming-Accelerates-AI-Development-and-Cuts-Costs)

14. [Swiggy, Jio and the Push for Instant Data: Confluent's Role](https://www.dqindia.com/interview/swiggy-jio-and-the-push-for-instant-data-confluents-role-in-a-changing-market-8783366)

15. [Confluent & Swiggy: Delivering Real-time Precision](https://www.ciol.com/news/confluent-swiggy-delivering-real-time-precision-in-every-order-8843441)

16. [Best Tech Companies in India - Work/Life Balance](https://www.reddit.com/r/developersIndia/comments/1fuys51/best_tech_companies_in_india_worklife_balance_and/)

17. [Ask Experienced Devs Weekly Thread](https://www.reddit.com/r/ExperiencedDevs/comments/1i5d1nc/ask_experienced_devs_weekly_thread_a_weekly/)

18. [Why Atlassian is Dream Company of Many SWEs](https://www.reddit.com/r/developersIndia/comments/18joclo/why_atlassian_is_dream_company_of_many_swes/)

19. [People Earning 25 Lakh Per Annum - How Did You Do It?](https://www.reddit.com/r/personalfinanceindia/comments/1gqduhn/people_here_earning_25_lakh_per_annumhow_did_you/)

20. [Can India be the Technology Leader?](https://www.reddit.com/r/developersIndia/comments/1cj1oz0/do_you_think_india_can_be_the_technology_leader/)

21. [Let's Help Each Other Crack the Coding Interviews](https://www.reddit.com/r/developersIndia/comments/1gahen2/lets_help_each_other_crack_the_coding_interviews/)

22. [Berlin 95K vs Confluent India 42LPA](https://www.reddit.com/r/developersIndia/comments/1ge0ki4/berlin_95k_vs_confluent_india_42lpa_senio/)

23. [With All of This Twitter Drama Going On](https://www.reddit.com/r/webdev/comments/yybasc/with_all_of_this_twitter_drama_going_on_does/)

24. [Become a Data Engineer in 2025](https://www.reddit.com/r/dataengineering/comments/1hz5ytw/become_a_data_engineer_in_2025_based_on_100_jobs/)

25. [Do You Think UK SWEs Should Be Leetcoding?](https://www.reddit.com/r/cscareerquestionsuk/comments/1g4w053/do_you_think_uk_swes_should_be_leetcoding/)

26. [Need Urgent Information - Manipal Academics](https://www.reddit.com/r/Manipal_Academics/comments/1fp9rl8/need_urgent_information/)

27. [Weekly Suspected/Undiagnosed MS Thread](https://www.reddit.com/r/MultipleSclerosis/comments/1igml2f/weekly_suspectedundiagnosed_ms_thread_february_03/)

28. [Odds of Getting a Remote Tech Job](https://www.reddit.com/r/developersIndia/comments/1hznjkb/what_are_the_odds_of_getting_a_remote_tech_job_in/)

29. [Tell Me Your Favorite Book Quote](https://www.reddit.com/r/books/comments/4y15ho/tell_me_your_favorite_book_quote/)

30. [Best Tech Companies in India Discussion](https://old.reddit.com/r/developersIndia/comments/1fuys51/best_tech_companies_in_india_worklife_balance_and/?sort=qa)

31. [Original-Ad7041's Submissions](https://www.reddit.com/user/Original-Ad7041/submitted/?sort=hot&feedViewType=cardView)

32. [BotJobs Top Posts](https://www.reddit.com/r/BotJobs/top/?after=dDNfMWdheTVqYw%3D%3D&sort=top&t=all)

33. [Daily Discussion - December 28, 2023](https://www.reddit.com/r/thewallstreet/comments/18stde8/daily_discussion_december_28_2023/)

34. [Current Bengaluru - Call for Papers Now Open](https://www.linkedin.com/posts/sandeepshirodkar_current-bengaluru-call-for-papers-now-open-activity-7260246346069127168-Qefr)

35. [Bangalore Streams Meetup Event](https://www.meetup.com/bangalore-streams/events/306274214/)

36. [Current Bengaluru 2025 Updates](https://www.linkedin.com/posts/afoo_current-bengaluru-2025-activity-7305158252353241091-y6mj)

37. [Current Bengaluru 2025 Call for Speakers](https://sessionize.com/current-bengaluru-2025/)

38. [Confluent Investor Relations](https://investors.confluent.io/)

39. [Current 2024 Data Streaming Event](https://www.confluent.io/blog/current-2024-data-streaming-event/)

40. [Current by Confluent](https://current.confluent.io/)

41. [Confluent Inc Presents at Current Bengaluru 2025](https://www.marketscreener.com/quote/stock/CONFLUENT-INC-124047168/news/Transcript-Confluent-Inc-Presents-at-Current-Bengaluru-2025-Mar-18-2025-09-30-PM-49369879/)

42. [Current Bengaluru Homepage](https://current.confluent.io/bengaluru)

43. [Kafka Summit](https://www.kafka-summit.org/)

44. [Ness Digital Engineering](https://www.ness.com/)

45. [Confluent Events](https://events.confluent.io/)

46. [SID Global Solutions Instagram Post](https://www.instagram.com/sidglobalsolutions/p/DHaPdrup3_G/)

47. [Apache Kafka 3.8 General Availability with 17 New KIPs](https://developer.confluent.io/newsletter/apache-kafka-38-is-generally-available-with-17-new-kips/)

48. [Confluent GA's Tableflow, Adds Flink Native Inference in Bengaluru](https://www.bigdatawire.com/2025/03/18/confluent-gas-tableflow-adds-flink-native-inference-in-bengalaru/)

49. [ClickHouse GitHub Repository](https://github.com/ClickHouse/ClickHouse)

50. [Confluent to Open Engineering Hub in Bangalore](https://www.exchange4media.com/digital-news/confluent-to-open-engineering-hub-in-bangalore-121307.html)

51. [US-headquartered Confluent Doubles Down on Talent in India](https://www.newindianexpress.com/business/2025/Mar/21/us-headquartered-confluent-doubles-down-on-talent-in-india)

52. [Confluent to Grow India Workforce by 20%](https://www.techcircle.in/2025/03/19/confluent-to-grow-india-workforce-by-20)

53. [Confluent Announces the General Availability of Tableflow](https://www.businesswire.com/news/home/20250318342911/en/Confluent-Announces-the-General-Availability-of-Tableflow)

54. [Confluent Launches Tableflow to Bridge Real-time Data and AI](https://www.dqindia.com/news/confluent-launches-tableflow-to-bridge-real-time-data-and-ai-8868146)

55. [Data Streaming Technology Tied with AI](https://www.kompas.id/artikel/en-teknologi-data-streaming-bertali-dengan-ai)

56. [Confluent Cloud Apache Flink Capabilities](https://finance.yahoo.com/news/confluent-cloud-apache-flink-capabilities-043000821.html)

57. [Data Centre News Asia x Data Centre World](https://www.linkedin.com/posts/jamessmurphy_data-centre-news-asia-x-data-centre-world-activity-7254648942376755200-GETV)

58. [Confluent YouTube Video](https://www.youtube.com/watch?v=XG7N2C9Ikqk)

59. [Mining Indaba Conference Agenda](https://miningindaba.com/agendas/conference-agenda)

60. [How Confluent Elevates Data Streaming: Insights from CEO Jay Kreps](https://www.ciol.com/news/how-confluent-elevates-data-streaming-insights-from-ceo-jay-kreps-8870789)

61. [Confluent Current 2023: A Journey Around the Data Streaming Universe](https://www.computerweekly.com/blog/Open-Source-Insider/Confluent-Current-2023-A-journey-around-the-data-streaming-universe)

62. [Current Bengaluru 2025 Keynote](https://investors.confluent.io/events/event-details/current-bengaluru-2025-keynote/)

63. [Kafka Summit Bangalore 2024 Recap](https://www.confluent.io/blog/kafka-summit-bangalore-2024-recap/)

64. [Confluent Press Releases](https://www.confluent.io/press-releases/)

65. [Current 2025 in Bengaluru Experience](https://www.linkedin.com/posts/eczachly_current-2025-in-bengaluru-is-amazing-don-activity-7307980477762543620-0cHO)

66. [AI-Driven Businesses Must Rethink Data Handling: Confluent's Jay Kreps](https://www.cioandleader.com/ai-driven-businesses-must-rethink-data-handling-confluents-jay-kreps/)

67. [Confluent Unveils Apache Flink on Confluent Cloud](https://www.businesswire.com/news/home/20230926152351/en/Confluent-Unveils-Apache-Flink-on-Confluent-Cloud-Making-it-Easier-to-Build-Real-Time-Applications-with-Stream-Processing-on-a-Unified-Platform)

68. [Confluent Kicks Off Current 2025 in Bengaluru](https://cxotoday.com/press-release/confluent-kicks-off-current-2025-in-bengaluru/)

69. [Confluent Inc Instagram Post](https://www.instagram.com/confluent_inc/p/BpAEixPj0lG/)

70. [Confluent Kicks Off Current 2025 in Bengaluru - Latest News](https://www.latestly.com/agency-news/business-news-confluent-kicks-off-current-2025-in-bengaluru-6704822.html)

71. [Reddit Data Science Community](https://www.reddit.com/t/data_science/)

72. [How Does the Backend of Apps Like WhatsApp Work?](https://www.reddit.com/r/developersIndia/comments/1g52yjy/how_does_the_backend_of_apps_like_whatsapp_work/)

73. [Career Subreddit Hot Posts](https://www.reddit.com/r/Career/hot/?after=dDNfMWpkY3VjYg%3D%3D&sort=hot&t=MONTH)

74. [Introducing Tableflow](https://www.confluent.io/blog/introducing-tableflow/)

75. [Confluent and Databricks Partnership](https://www.confluent.io/blog/confluent-and-databricks/)


