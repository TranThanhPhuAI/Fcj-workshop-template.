---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

### Event Information

- **Date:** Friday, October 2, 2026
- **Time:** 8:30 AM – 12:00 PM
- **Location:** Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City
- **Organizer:** AWS Study Group community (livestreamed on YouTube)
- **Format:** Community fireside chat

### Purpose of the Event

- Hear Dr. Werner Vogels, Amazon's CTO and Vice President, speak in a community session
- Learn his perspective on large-scale systems, operational excellence, and the engineer's role in the AI era
- Learn from more than two decades of building global infrastructure at Amazon and AWS
- Connect with students, engineers, and professionals in the community

### Speaker List

- **Dr. Werner Vogels** - Chief Technology Officer and Vice President, Amazon
- **AWS Study Group community** - organized and livestreamed the session

### Key Highlights

#### A Multi-Million-Dollar Outage and the Origin of DynamoDB

- When Dr. Vogels joined Amazon from Cornell University more than two decades ago, he found that no commercial off-the-shelf software could support Amazon's operating scale
- On December 12, the peak shopping day of the holiday season, the relational database cluster (RAC) overloaded and triggered a latent bug. Customer data storage was down for a full day, costing millions of dollars
- The software vendor pointed out that Amazon was pushing the product far beyond its design limits, and Dr. Vogels realized they were right
- Analyzing real usage, engineers found:
  - **70% of queries were simple key-value lookups** (for example, fetching a shopping cart by ID)
  - **20% used a single, unlinked table**
  - Only **10% truly needed relational database capabilities**
- Amazon designed its own distributed key-value store, the foundation of **Dynamo and DynamoDB**
- **Lesson:** at extreme scale, relying on off-the-shelf solutions can become a major operational risk, and leaders must be ready to build their own technology for core problems

#### Four Pillars of Operational Excellence

- **Measure at the 99.9th percentile (P99.9):** tracking median latency is misleading because it ignores the worst experience of many users. Measure and optimize at P99.9 to lift the whole performance curve
- **“Everything fails all the time”:** architectures are designed to survive the loss of one or two data centers without service disruption
- **GameDays:** teams deliberately disconnect production data centers during drills to test automated failover, remove manual intervention, and automate data synchronization on recovery
- **Inverting the IT economic model:** AWS pioneered pay-as-you-go, freeing customers from rigid long-term upfront contracts. The provider must perform every day to keep customers

#### The Renaissance Developer: Five Traits

Addressing fears that AI will replace software engineers, Dr. Vogels said developers stay relevant if they evolve:

- **Curiosity and continuous learning:** languages and frameworks keep changing, and great engineers treat learning as a lifelong commitment
- **Systems thinking:** see the big picture and understand how microservices interact at scale, not just one isolated module
- **Ownership:** AI can generate code, but responsibility for production bugs, security vulnerabilities, and architectural integrity stays with the engineer
- **T-shaped expertise:** besides deep specialization, keep broad knowledge of adjacent areas such as UI, business logic, and databases to optimize end-to-end data flow
- **Communication skills:** often underestimated, but they help uncover the real business problem behind hype-driven requests and explain trade-offs clearly (for example, the cost gap between 99.99% and 99% uptime)

#### AI as a Catalyst, Humans as the Core

- AI compressed prototyping cycles from weeks to hours
- AI works like an imprecise natural-language compiler, so its output still needs careful human review for security risks, edge cases, and code efficiency
- AI excels at repetitive tasks, while judgment, creativity, empathy, and professional pride remain irreplaceable
- Dr. Vogels closed with a quote from Rear Admiral Grace Hopper warning against complacency: “We've always done it this way” is the most dangerous phrase

### What I Learned

#### Design Mindset

- **Design from real usage:** analyze real workloads before choosing technology, as Amazon found that 70% of queries were just key-value
- **Measure the right metrics:** optimize for the worst user experience (P99.9), not just the average
- **Design for failure:** failures will happen, so test recovery regularly

#### Technical Architecture

- Understood why many workloads only need **key-value** storage instead of a full relational database, which is the origin of DynamoDB
- Saw the value of **GameDays** and designs that tolerate data center loss for higher availability
- Understood the trade-off between **cost and availability** (99% versus 99.99%)
- When off-the-shelf solutions can't meet the scale, be willing to adapt or build

#### Personal Growth

- Aim to become a **Renaissance Developer**: keep learning, think in systems, own outcomes, stay broad, and communicate well
- Use AI as an accelerator but **keep humans in the loop**
- Avoid the “we've always done it this way” mindset and focus on continuous learning instead of fearing automation

### Applying to My Work

- **Use AI with control:** always review AI-generated code for security, edge cases, and performance
- **Track P99/P99.9 latency** in labs instead of only looking at averages
- **Try failure-tolerant design:** simulate incidents and check automatic recovery
- **Analyze workloads** before choosing a database, and consider key-value stores like DynamoDB for simple queries
- **Practice communication:** explain technical and cost trade-offs to non-technical people
- **Broaden my T-shaped skills:** learn adjacent areas such as UI, business logic, and databases

### Event Experience

Following the **Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam** was a memorable experience, hearing from one of the most influential leaders in cloud. Some highlights:

#### Learning from a technology leader

- Heard the real story of the peak-day outage and how Amazon turned it into the push to build DynamoDB
- Better understood how to build systems: measure the tail, assume failure, and practice recovery with GameDays

#### Career mindset

- The **Renaissance Developer** idea helped me review the skills I need in the AI era
- The message “AI writes code but engineers stay responsible” made me care more about understanding and checking code
- The Grace Hopper quote reminded me not to get comfortable with old ways

#### Networking and exchange

- The session was organized by the AWS Study Group community, a chance to connect with fellow Cloud and AI learners
- Expanded my network within the community in Ho Chi Minh City

#### Lessons learned

- At scale, operations matter as much as features
- AI is a catalyst, while judgment and responsibility remain with people
- Continuous learning and systems thinking are the foundation for staying valuable

#### Photos from the event
![Fireside Chat with Dr. Werner](/images/4-EventParticipated/event.png)

![Fireside Chat with Dr. Werner](/images/4-EventParticipated/event2-10.png)

![Fireside Chat with Dr. Werner](/images/4-EventParticipated/2-10.png)

![Fireside Chat with Dr. Werner](/images/4-EventParticipated/2-10.1.png.jpg)
> Overall, the session gave me concrete lessons on building reliable systems and growing into a systems-thinking engineer in the AI era.