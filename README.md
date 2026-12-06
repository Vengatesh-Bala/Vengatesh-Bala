<p align="center">
  <img src="./header.svg" alt="Vengatesh Balasubramanian – Cloud & DevOps Engineer" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=720&lines=AWS+Certified+Solutions+Architect+%26+CloudOps+Engineer;Automating+cloud+operations+with+Python;Serverless+%7C+CI%2FCD+%7C+Multi-account+AWS;Open+to+Cloud+%26+DevOps+roles+and+freelance+work" alt="Typing intro"/>
</p>

<p align="center">
  <a href="https://vengat.netlify.app"><img src="https://img.shields.io/badge/Portfolio-vengat.netlify.app-0A66C2?style=for-the-badge&logo=netlify&logoColor=white"></a>
  <a href="https://bit.ly/m/vengatesh-bala"><img src="https://img.shields.io/badge/All_my_links-bit.ly-EE6123?style=for-the-badge&logo=bitly&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/vengatesh-bala/"><img src="https://img.shields.io/badge/LinkedIn-vengatesh--bala-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:vengataws@gmail.com"><img src="https://img.shields.io/badge/Email-vengataws@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

## 👋 About me

I'm Vengatesh, a Cloud and DevOps Engineer with 2+ years of experience, AWS Certified as a Solutions Architect and CloudOps Engineer (Associate).

I work mainly on AWS, with hands-on experience on Azure and GCP. My day-to-day is keeping production cloud environments secure, automated and cost-efficient: patching and monitoring servers at scale, managing access across many AWS accounts, and replacing manual checks with Python automation.

I like to start with the problem, not the tool. What's the risk, what does it cost, and who is blocked? Then I pick the design, build it and measure the result. And I document everything, so the next person never has to guess.

## 🏅 Certifications

<p>
<a href="https://www.credly.com/badges/ff1c53a1-d6ca-46bf-8980-7df507f2c9b0"><img src="https://images.credly.com/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="110" alt="AWS Certified Solutions Architect – Associate"></a>
<a href="https://www.credly.com/badges/c6ea93ce-e7ee-46ff-8131-4b0c84985e45"><img src="https://images.credly.com/images/88a6405e-0f26-442a-95ed-f9b9db4c857e/blob" width="110" alt="AWS Certified CloudOps Engineer – Associate"></a>
<a href="https://learn.microsoft.com/en-us/users/vengateshbala-8468/credentials/ce24c30abbdac56a"><img src="https://learn.microsoft.com/en-us/media/learn/certification/badges/microsoft-certified-fundamentals-badge.svg" width="110" alt="Microsoft Certified: Azure Fundamentals"></a>
<a href="https://www.credly.com/users/vengatesh-balasubramanian"><img src="https://images.credly.com/images/024d0122-724d-4c5a-bd83-cfe3c4b7a073/image.png" width="110" alt="GitHub Foundations"></a>
</p>


## 🌐 Freelance work: live client websites

I design, build, host and maintain websites for small businesses in India and the UK, with domains, DNS, business email and GitHub → Netlify auto-deploy.

| Website | What I did |
|---|---|
| [masterworkrealtors.com](https://masterworkrealtors.com) | Real-estate website with project pages, floor plans and EmailJS contact forms; hosted on Netlify, revamped in 2026 |
| [ndspectra.co.uk](https://ndspectra.co.uk) | Business website for a UK client, with GitHub → Netlify automated deployment and business email |
| [northernfujilift.in](https://northernfujilift.in) | Moved hosting from Hostinger to Netlify to cut cost, set up business email with Netlify DNS, and designed a 45+ page product catalogue |
| [vbasystems.in](https://vbasystems.in) | Business website with EmailJS contact forms, hosted on Netlify |
| [jaikosha.com](https://www.jaikosha.com) | Foundation website with animations, Netlify hosting, DNS and business email |
| [israthetailor.in](https://israthetailor.in) | One-page website for a custom garment manufacturer in Chennai |

I also built a Shopify store with Razorpay payments and Shiprocket shipping, and gave part-time cloud setup and development support to a drone startup.

## 🔭 What I'm doing now

- ☁️ **Cloud & DevOps Engineer at an AWS partner**, supporting a 33-account enterprise AWS environment
- 🩹 Running **monthly security patching** for ~140 Linux and Windows servers with AWS Systems Manager
- 🤖 Building **Python (boto3) automation** that replaces manual daily checks across 47 AWS accounts
- 🌱 Learning **Terraform** and **Kubernetes (EKS/AKS)** more deeply

## 🚀 Things I've built

### Serverless document pipeline (AWS)
A single EC2 script processed insurer PDFs one at a time and took **7–10 days** per monthly run. I replaced it with an event-driven serverless pipeline (**S3 → Lambda → SQS → Lambda → OCR → RDS**) that processes **60,000+ PDFs a month** in parallel, with dead-letter queues and streamed downloads. Estimated cost dropped from $200–500+ to about $20–50 a month.

### Multi-account cloud operations automation
Python automation (boto3, pandas, openpyxl) that checks **47 AWS accounts** every day: inventory, IAM key audits, CloudWatch agent and alarm coverage, and whether a real AWS Backup recovery point exists, not just a backup tag. One credentials sheet drives every check, so adding an account is one row and no code change.

### Certificate-expiry alerting
Imported SSL certificates can expire silently. I built alerting with **ACM, EventBridge, Lambda and SNS** that warns days ahead, rolled out across **11 accounts and 13 regions**.

### Secure CI/CD
Jenkins pipelines that build and deploy containers to dev, QA and production, with secrets moved into Jenkins Credentials, instance profiles instead of static AWS keys, a **mandatory Trivy scan** before every deploy, and **Traefik** for automatic SSL.

### Cross-cloud identity
Set up **GCP Workforce Identity Federation with Azure AD**, so developers sign in to GCP with their existing work accounts.

## 🛠️ Tech stack

**Cloud**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

**DevOps**
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)

**Scripting and OS**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white)

**Monitoring**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white)

**Web**
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify-7AB55C?style=flat-square&logo=shopify&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

## 📚 Projects and write-ups

**Data and cloud projects**

| Project | Link |
|---|---|
| Real-time stock market analysis with Kafka | [Read](https://vengat.notion.site/Stock-Market-Real-Time-Data-Analysis-Using-Kafka-18b524c9a46480ae871cc3601bead569) |
| AWS ETL pipeline with Glue (YouTube data) | [Read](https://vengat.notion.site/AWS-ETL-Pipeline-using-Glue-youtube-analysis-151524c9a4648010b3d4dd31ade25fb4) |
| Azure real-time data ETL and visualisation | [Read](https://vengat.notion.site/Azure-Real-Time-Data-ETL-and-Visualization-16d524c9a46480e092d1ff7ae5c1803c) |
| Tableau dashboards | [View](https://public.tableau.com/app/profile/vengatesh.balasubramanian/vizzes) |

**Cloud and DevOps guides I wrote**

| Guide | Link |
|---|---|
| AWS 3-tier architecture | [Read](PASTE-LINK) |
| AWS multi-account setup and billing | [Read](PASTE-LINK) |
| Recovering access to an EC2 instance | [Read](PASTE-LINK) |
| Hosting Jellyfin on EC2 | [Read](PASTE-LINK) |
| Deploying a static app on EC2 | [Read](PASTE-LINK) |
| Docker vs virtual machines | [Read](PASTE-LINK) |
| Infrastructure as Code in depth | [Read](PASTE-LINK) |
| Terraform interview questions | [Read](PASTE-LINK) |
| DevOps guide | [Read](PASTE-LINK) |
| Cloud service models (IaaS, PaaS, SaaS) | [Read](PASTE-LINK) |
| Networking devices explained | [Read](PASTE-LINK) |
| Web hosting and business email setup | [Read](PASTE-LINK) |
| Hosting with EmailJS and Netlify | [Read](PASTE-LINK) |

## 🤝 Work with me

- 💼 Open to **Cloud Engineer** and **DevOps Engineer** roles, in India or remote
- 🛠️ Available for **freelance** work: AWS/Azure setup, CI/CD pipelines, website build, hosting and deployment
- 🔗 All my links: [bit.ly/m/vengatesh-bala](https://bit.ly/m/vengatesh-bala)
- 📫 Email **vengataws@gmail.com** or message me on [LinkedIn](https://www.linkedin.com/in/vengatesh-bala/)

<p align="center">
  <img src="./footer.svg" width="100%"/>
</p>
