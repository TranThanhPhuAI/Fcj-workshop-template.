---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Report: “AWS Cloud and AI Day Hanoi 2026 – Ho Chi Minh City Watch Party”

### Event Information

- **Date:** Tuesday, September 29, 2026
- **Time:** 8:00 AM – 5:00 PM (Watch Party)
- **Location:** 36th Floor, Bitexco Financial Tower, 2 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City
- **Main event:** AWS Cloud and AI Day Hanoi, JW Marriott Hotel Hanoi (registration and expo 7:30 AM, keynote 9:00 AM, closing 5:00 PM)
- **Format:** Free; livestream of the Hanoi event at the Ho Chi Minh City Watch Party

### Purpose of the Event

- Catch up on cloud and AI trends, especially agentic AI
- Learn how to move AI from demo stage to real-world production
- Learn about new infrastructure in Vietnam: AWS Direct Connect in Hanoi and the Hanoi AWS Local Zone
- Connect with learners, engineers, and builders across Vietnam

### Speaker List

- **Eric Yeo** - Country General Manager (Malaysia, Vietnam, Indochina), AWS
- **Dr. Werner Vogels** - CTO, Amazon.com
- **Mai Le** - Director of Product Management, Katalon
- **Dr. Jens Lottner** - CEO, Techcombank
- AWS engineers and partner representatives (VPBank, Cloud Kinetics, Katalon)

### Key Highlights

#### Keynote: “Why not make every idea possible?”

- **Dr. Werner Vogels** shared AWS's vision of giving builders the tools and resources to make every idea possible
- Emphasized that agentic AI is redefining what builders can achieve
- Featured real stories from AWS customers who reached major milestones with the cloud

#### Customer Stories

- **TCBS (Techcom Securities)**: fully adopted **Kiro**, AWS's agentic AI software development environment. More than 460 employees use Kiro, development time dropped by nearly 25%, and 70% of AI-generated code passed the first review
- **Techcombank (CEO Dr. Jens Lottner)**: presented “Building the AI-First Bank.” The bank has invested for years in three foundations (digitalization, data, and talent) so that AI becomes a new operating foundation, not just a tool
- **Katalon (Mai Le)**: shared on building a globally competitive product from Vietnam and the challenges of taking agentic AI into real deployment

#### Agentic AI - From Demo to Deployment

- **Building software like never before with agentic AI**: building software with agent support (replayed at the HCMC Watch Party)
- **From Demo to Deployment**: the toughest challenges of running agentic AI in production
- **Migration at Scale with Agentic AI**: AWS Transform and large-scale migration with agents
- **Governance note**: agents that call APIs, access internal data, or trigger deployments need controls for identity, authorization, approval, and auditing

#### Data Foundation and Platform Engineering

- **Build an AI-ready data foundation**: prepare data before applying AI
- **Platform Engineering at Scale (EKS)**: building an Internal Developer Platform, shared by VPBank
- **Don't use a Ferrari to Get Phở**: choose a solution that fits the problem, shared by Cloud Kinetics
- **Guardrails**: consistent deployment patterns, secure defaults, identity boundaries, observability

#### Infrastructure in Vietnam

- **AWS Direct Connect in Hanoi**: private, dedicated network connectivity to AWS infrastructure
- **Hanoi AWS Local Zone** (launched June 19, 2026, ap-southeast-1-han-1a): the first Local Zone in Vietnam, with single-digit millisecond latency
  - Supports EC2 (C7i, M7i, R7i), EBS, ECS, EKS, VPC, and Application Load Balancer
  - One of the first Local Zones in Asia Pacific to support **S3 One Zone-IA** and **EBS Local Snapshots**, helping meet data residency requirements
  - Serves financial services, healthcare, telecom, gaming, media, and government; supports VMware migration and hybrid cloud
  - Operates as an extension of the Singapore Region, so it uses the same APIs and tools
- Architecture decisions must weigh latency, resilience, compliance, security, and cost

#### Builder Community

- More than 157,000 people trained in cloud and AI in Vietnam
- More than 54,000 AWS Study Group members
- More than 15,000 people in the First Cloud and AI Journey ecosystem

### What I Learned

#### Design Mindset

- **From “should we adopt it” to “how do we run it”**: a PoC is easy, but production needs clear ownership, monitoring, security, and cost control
- **Choose the right-sized technology**: the problem should drive the solution
- **Measure outcomes**: AI adoption should tie to concrete metrics such as delivery speed, efficiency, and reduced risk

#### Technical Architecture

- **Agentic AI** changes how we build, migrate, and operate systems
- **Workload and agent identities** need short-lived credentials and tight authorization
- **Platform engineering** lets teams move fast while staying safe through secure defaults and shared standards
- **Local Zone and Direct Connect** are new options for low-latency and data-residency needs

#### Modernization Strategy

- **AI-ready data first, AI second**: a strong data foundation determines results
- **Phased approach**: move step by step with a roadmap and metrics
- **Governance from the start**: security, identity, and auditing should not come last

### Applying to My Work

- **Build a small agent**: define access, action scope, and logging clearly
- **Apply least privilege**: use temporary credentials for workloads in my projects
- **Choose right-sized solutions**: weigh complexity before picking a service
- **Measure AI experiments**: track time, cost, and errors
- **Keep learning**: practice more with agents, identity security, and platform engineering on AWS

### Event Experience

Attending **AWS Cloud and AI Day Hanoi** through the Watch Party in Ho Chi Minh City was a very useful experience that gave me a clearer view of where cloud and AI are heading in Vietnam. Some highlights:

#### Learning from speakers and real customers

- Followed the keynote and sessions live from the main event in Hanoi
- Through the **TCBS** story with Kiro and **Techcombank**'s AI-First strategy, I better understood how companies move AI from experiments to real operations with measurable results

#### Hands-on technical insight

- Understood how **agentic AI** can support software development and system migration, along with the identity and authorization issues to watch
- Realized the importance of a **data foundation** and **platform engineering** as AI speeds up development
- Learned more about **Direct Connect** and the **Hanoi Local Zone** for low-latency and data-residency needs
- Saw how **tools like Kiro** can shorten development time when used across an organization

#### Networking and exchange

- The Watch Party gave me the chance to meet and talk with people in the AWS community and fellow learners
- Meeting in person helped me pick up practical experience and expand my network

#### Lessons learned

- AI is moving into production fast, so platforms, identity, governance, and observability matter more and more
- The more we automate, the more we need clear boundaries and consistent controls
- Community is an effective way to turn new technology into practical knowledge

#### Photos from the event
![AWS Cloud and AI Day](/images/4-EventParticipated/event2-29-10.1.png)

![AWS Cloud and AI Day](/images/4-EventParticipated/event2-29-10.2.png)

![AWS Cloud and AI Day](/images/4-EventParticipated/event2-29-10.3.png)

![AWS Cloud and AI Day](/images/4-EventParticipated/event2-29-10.4.png)

![AWS Cloud and AI Day](/images/4-EventParticipated/29.10.png)
> Overall, the event gave me cloud and AI knowledge and also changed how I think: new technology only has value when it becomes a safe, reliable, and governable system.
