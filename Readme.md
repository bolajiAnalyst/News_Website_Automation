# 🧠 Automated News Workflow
---

## 📰 Workflow Description
This workflow intelligently pulls news from multiple sources via **RSS feeds**, then filters and sorts the articles based on specific criteria like **keywords**, **timing**, and **niche**. 

Once filtered, each article is sent to **OpenAI** for content enhancement, ensuring it’s more polished and engaging. From there, it goes through another layer of refinement and cleansing using **JavaScript** before being saved to our **MongoDB** database. 

Finally, the refined content is seamlessly published to **WordPress**, and a **notification email** is sent, eliminating the need for manual content writing and uploading. 
![Workflow Diagram](/images/IMG-20251016-WA0003.jpg)
