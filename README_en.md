# Work History (Curriculum Vitae)

## Basic Information

|key|value|
|---|-----|
|Name|Keisuke FURUYA|
|X (Twitter)|[@saramune](https://twitter.com/saramune)|
|LinkedIn|[https://www.linkedin.com/in/keisuke-furuya-30a853198/](https://www.linkedin.com/in/keisuke-furuya-30a853198/)|

## What I Have Done

- Technical
  - Provided platforms that improve developer experience on top of cloud infrastructure and Kubernetes
    - Supported a self-service platform for developers, including temporary per-PR test environments, while keeping the infrastructure stable for applications that release multiple times a day
  - Joined development teams to improve their security and infrastructure operations
    - Built a security culture in the team and strengthened the baseline of the cloud infrastructure at the same time
      - Ran security workshops several times a year and added missing security measures such as SAST
      - Resolved infrastructure debt that had existed since the early days of the service and carried security risks
  - Introduced an AI-assisted development lifecycle
    - Brought AI-DLC to the team, led its adoption, and improved the development process
      - Changed the development process itself through trial and error suited to the AI era
- Non-technical
  - Resolving pain points of team members and development teams
    - I have no formal management experience, but as a team leader I acted to remove blockers from members' work
- Tech PR
  - Spoke at various conferences and promoted my company's technology
  - Organized a summer engineering internship and attracted students
- Community
  - Organized JAWS-UG events and shared knowledge as an AWS Community Builder
  - Held study sessions in collaboration with engineers from other companies

My strength is being a hub between technology and communication.

## What I Want to Do

I prefer taking things from 1 to 10 over 0 to 1. Recently I have focused on how the people around me (team members and collaborators) can enjoy their work, and how end users can use the service comfortably. That does not change in the AI era. At heart, I think like an SRE.
I want to solve problems with technology where technology can solve them. Building something is not always the right answer, because whatever you build has to be operated, so I also look for solutions that do not require building anything.

## Work Experience

### January 2025 - present: SaaS company

Security engineer embedded in a development team. I work on development, building a security culture, and improving the infrastructure.

#### Responsibilities

- Development
- Security
  - Communicating measures from the company-wide security organization
  - Planning and promoting security improvements that can be run alongside development
  - Running security workshops
- Infrastructure improvement
  - Resolving infrastructure debt
  - AWS cost control
  - Maintaining infrastructure dashboards and holding regular dashboard review sessions
  - Improving incident response and running drills

### November 2022 - December 2025: Side job

Infrastructure engineer. I built, operated, and improved cloud environments.

#### Responsibilities

- Migrated a web application from GAE to Cloud Run and managed it with Terraform
- Migrated batch processing from GCE to Cloud Run and managed it with Terraform
- Built an infrastructure platform for image processing with Batch and set up its CD
- Built an infrastructure platform for machine learning with Batch and GPUs
- Tested a Cloud SQL major version upgrade

### February 2022 - December 2024: SaaS company

Infrastructure engineer. I built, operated, monitored, and improved cloud environments.

#### Responsibilities

- As team leader
  - Acted as the contact point between teams
  - Resolved members' pain points
- AWS cost control
- Promoted SRE practices to development teams
- Managed the SRE roadmap from a Platform Engineering perspective
- Improved test environments and built PR environments
- Migrated from Elasticsearch to OpenSearch
- Managed EKS with helmfile and Argo CD (cluster upgrades and various improvements)

### July 2018 - January 2022: Cloud integrator

Infrastructure engineer. I built cloud environments and developed systems on them. I handled many small projects. Most were web systems on EC2 and RDS. I also provided consulting for application development on ECS and supported builds following the AWS Well-Architected Framework.

#### Responsibilities

- Requirements definition, infrastructure design, infrastructure build, incident response

### January 2016 - June 2018: Cram school search media company

Web application engineer. I developed the front end and server side of the company's own media service.

#### In-house Data Management Platform development (April - October 2017)

Developed a Data Management Platform for the recommendation system used by the company's media. I introduced Elasticsearch as the recommendation database, the first use of it in the company, and handled the technical research, design, and API development. The language was Node.js (Express), and everything ran on AWS (EC2, API Gateway, Lambda).

#### Responsibilities

- Requirements definition, basic design, detailed design
- Implementation, testing, release, incident response

#### Company media development (January 2016 - June 2018)

Web application engineer. I was mainly responsible for requirements definition, design, development, and release. The language was PHP (CakePHP 2.x), and the development environment used Subversion, Jenkins, Vagrant, and MySQL.

#### Responsibilities

- Requirements definition, basic design, detailed design
- Implementation, testing, release, incident response
- Development environment improvement (sped up the Selenium environment)

### April 2011 - December 2015: Major SIer in Kansai

Programmer. I developed enterprise systems and negotiated with customers.

#### Printer control software development on a customer site (October 2013 - December 2015)

Worked on site at a major printer manufacturer, developing software and managing members. There was little hands-on development. Most of my role was management: coordinating junior members and partner companies, and liaising with the customer and offshore teams.

#### Responsibilities

- Member schedule management
- Negotiation with the customer and offshore teams

## Hard Skills

### Professional experience

- AWS: 10 years
- Google Cloud: 3 years
- Kubernetes: 3 years
- IaC (Terraform): 7 years

### Other

- English: conversational

## Talks and Writing

- Talks (slides and titles are in Japanese)
  - What is EKS Auto Mode, and is it any good?: https://speakerdeck.com/saramune/eks-auto-modenanisoreoisiino
  - Can self-hosted runners reduce AWS costs?: https://speakerdeck.com/saramune/self-hosted-runnersdeawskosutoxue-jian
  - Security from an infrastructure perspective, following the 4C model: https://speakerdeck.com/saramune/inhuraguan-dian-dejian-rusekiyuritei-4cmoderunifang-tute
  - Half of our SRE department may actually be a Platform Engineering department: https://speakerdeck.com/saramune/chatworknosrebu-tuteshi-ha-ban-fen-kuraiplatform-engineeringbu-kamosirenai
  - Containerizing everything is not always right, but containerizing everything cleaned things up: https://speakerdeck.com/saramune/nandemokandemokontenahua-surebaiitutemondemonaikedo-nandemokandemokontenahua-sitarasutukirisimasita
  - Building disposable AWS test environments with ACK: https://speakerdeck.com/saramune/ackwohuo-yong-site-shi-ishe-teawsjian-zheng-huan-jing-wogou-zhu-siteiruhua
  - Committee for improving Kubernetes and Terraform security and governance with OPA: https://speakerdeck.com/saramune/gabanansuxiang-shang-wei-yuan-hui-with-opa
  - Summer AWS Kubernetes Festival: https://pages.awscloud.com/JAPAN-event-OE-EIB22-WWSO-Compute-Container-20220804-reg-event.html?trk=aws_event_page
  - Lessons from failures on AWS (Shikujiri Sensei): https://www.youtube.com/watch?v=IQvduOpgF5E
- Blog
  - https://dev.to/saramune
  - Cutting batch wait time to 1/30 or less with Google Cloud Batch (Japanese): https://tech.delm0.jp/entry/2023/04/11/110000
  - Sending messages to Chatwork with Amazon EventBridge (Japanese): https://creators-note.chatwork.com/entry/2022/09/20/111123

## Education

Master of Computer Science, Kyoto Institute of Technology, Kyoto (2011)

## Certifications

- AWS Certified
  - AWS Certified DevOps Engineer - Professional
  - AWS Certified Security - Specialty

## Affiliations

- AWS Community Builder: Containers (2023 - present)
- JAWS-UG SRE chapter organizer (2022 - present)
- Japan Datadog User Group organizer (2026 - present)
