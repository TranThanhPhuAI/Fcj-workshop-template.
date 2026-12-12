---
title: "Event 5"
date: 2026-12-12
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Event Report: “FCAJ CloudOps Workshop”

### Event Information

- **Date:** Saturday, 12/12/2026
- **Time:** 9:00 – 12:00
- **Location:** Floor 26, Bitexco Financial Tower, 2 Hai Trieu, Ho Chi Minh City
- **Organizer:** First Cloud AI Journey (FCAJ) community, in collaboration with Cloud Mastery FPT
- **Format:** In person, with a workshop and an interactive game

### Event Objectives

- Introduce modern CloudOps on AWS, beyond traditional operations
- Understand how to design fault-tolerant systems: does the architecture survive when a whole Availability Zone is lost?
- Learn how to connect multiple VPCs using VPC Peering and Transit Gateway
- Learn the path from secure code to safe release in an enterprise
- Connect with the FCAJ community and engineers working in the field

### Speakers

- **Phuc Khang** – FCAJ x Cloud Mastery FPT
- **Nguyen Van Duy Khiem** – DevSecOps Engineer, STYL Solutions
- **Le Tan Luc** – Cloud Native Engineer, LPC Corporation

### Highlights

#### Build, Break, Heal: Beyond Traditional CloudOps on AWS

- A three-step approach to CloudOps: **build** the system, **deliberately break** it to test it, then let it **heal**
- Interactive game: each round shows an architecture running across 2 AZs, the incident is usually the loss of the entire AZ-a, and players have 3 seconds to choose whether the architecture survives or fails (raise the left hand for ALIVE, the right hand for DOWN)
- Tip from the game: read each question carefully, because not every round is the same

#### VPC Peering & Transit Gateway: Connecting the Sky

- How to connect multiple VPCs on AWS
- Comparing VPC Peering (direct pair-to-pair links) with Transit Gateway (a central hub for many VPCs)
- Practical perspectives from a DevSecOps engineer and a Cloud Native engineer

#### Workshop CloudOps: From secure code to safe release

- Theme: **CloudOps: Enterprise in Action**, how enterprises operate in practice
- Walks through the chain from secure code to safe release, covering security and governance

### What I Learned

#### Design Mindset

- **Design for failure:** treat incidents as certain to happen, not as exceptions
- **One AZ is not enough:** an architecture across 2 or more AZs survives the loss of AZ-a
- **Test by breaking things:** controlled failure injection exposes weaknesses before users find them
- **Security travels with the release:** safety must be part of the process from the moment code is written

#### Technical Architecture

- **Multi-AZ:** spread resources across AZs so one AZ failure does not take down the whole system
- **VPC Peering:** simple, a direct link between two VPCs, suitable when there are few VPCs
- **Transit Gateway:** brings many VPC connections into one hub, easier to scale and manage in larger systems
- **Safe release process:** combines security checks, governance and automation before going to production

#### Personal Development

- Saw that CloudOps is worth investing in for a Cloud and DevOps career
- Practiced reading requirements carefully and deciding quickly under pressure through the game

### Applying to My Work

- **Review architecture:** check whether my projects run on at least 2 AZs
- **Simulate incidents:** shut down a resource in a lab and observe how the system recovers
- **Practice networking:** build a two-VPC lab with Peering, then redo it with Transit Gateway to compare
- **Standardize the process:** add a security check step to the CI/CD pipeline
- **Stay connected:** keep joining the FCAJ community to learn from seniors

### Event Experience

Joining this event was a useful morning, with technical knowledge and an interactive game that kept it from feeling dry. Some highlights:

#### Learning from experts

- Listened to working engineers share about CloudOps, networking and safe release
- Better understood how a system is designed to tolerate failure

#### Interactive game

- The “lose AZ-a” game made Multi-AZ easier to remember and more fun
- Deciding within 3 seconds forced me to know the fundamentals well

#### Connecting and networking

- Met fellow Cloud and AI learners in the FCAJ community in Ho Chi Minh City
- Expanded my network with mentors and seniors

#### Lessons learned

- A good system is one that keeps running when something fails
- Choosing the right network connection makes a system easier to scale
- Security should be built into the process from the start, not added at the end

#### Some photos from the event
![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.1.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.2.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.3.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.4.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.5.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.6.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.7.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.8.jpg)
> Overall, the workshop helped me better understand how to design, connect and release systems safely on AWS, and gave me new connections in the community.
