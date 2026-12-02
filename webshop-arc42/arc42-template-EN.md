---
date: October 2026
title: "![arc42](images/arc42-logo.png) Template"
---

# Solution Strategy
<div class="sidebar">

| **Goal/Requirements**          | **Architectural Approach** |
|-------------------|--------------------|
| Start with a modern, strong and scalable approach to microservices and work further from there. | Backend: Java, Spring Boot, Eureka for microservices (https://www.baeldung.com/spring-cloud-netflix-eureka) <br> Frontend: React + MUI <br> Message Queue: RabbitMQ <br>Database: Each service has its own PostgreSQL database. <br> Cache: Redis       |
| Fast global application |  Cloud Deployment in AWS to various Availability Zones        |
| Continuous Deployment | Testing Strategies: TDD, E2E-Tests |
| Organization | Kanban with a 2 week sprint cycle |

</div>

# Building Block View

<div class="sidebar">

## Level 1 WebShop
<figure>
<img src="images/architecture.drawio.png" alt="Building Block View Level 1" />
</figure>


</div>

### Motivation
We used functional decomposition to separate responsibilities of the various services and connected them via Eureka to enjoy the various benefits of a microservices architecture such as retry mechanisms as a circuit breaker. The communication from the Product and Order Management is done through RabbitMQ.

### Contained Building Blocks

| **Building block** | **Description** |
|-----|----|
| BB_1_Productmanagement | Search & retrieve Product information |
| BB_2_Usermanagement | Provides various features related to the management of accounts. Also includes tools related to the administration of the users. |
| BB_3_Ordermanagement | Provides various features related to ordering and buying products. | 
| BB_4_Caching | To cache the result of a product search for a certain amount of time. |
| BB_5_MessageQueue | For the communication of the product stock updates of the product management service and the order management service. |

### Important Interfaces

| **Interface** | **Description** |
|-----|----|
| Authentication | Used to handle multiple login-methods like third-party-login and 2FA. |
| Payment | Handles the payments for subscriptions. |

## Level 2 TODO

<div class="sidebar">

<div class="title">

</div>

Here you can specify the inner structure of (some) building blocks from
level 1 as white boxes.

You have to decide which building blocks of your system are important
enough to justify such a detailed description. Please prefer relevance
over completeness. Specify important, surprising, risky, complex or
volatile building blocks. Leave out normal, simple, boring or
standardized parts of your system

</div>

### White Box *\<building block 1\>*

<div class="sidebar">

<div class="title">

</div>

…​describes the internal structure of *building block 1*.

</div>

*\<white box template\>*

### White Box *\<building block 2\>*

*\<white box template\>*

…​

### White Box *\<building block m\>*

*\<white box template\>*

## Level 3 TODO

<div class="sidebar">

<div class="title">

</div>

Here you can specify the inner structure of (some) building blocks from
level 2 as white boxes.

When you need more detailed levels of your architecture please copy this
part of arc42 for additional levels.

</div>

### White Box \<\_building block x.1\_\>

<div class="sidebar">

<div class="title">

</div>

Specifies the internal structure of *building block x.1*.

</div>

*\<white box template\>*

### White Box \<\_building block x.2\_\>

*\<white box template\>*

### White Box \<\_building block y.1\_\>

*\<white box template\>*

# Architecture Decisions

<div class="sidebar">

| **Context**          | **Decision** | **Consequences** |
|-------------------|--------------------|------------------|
| Handling communication between the various services. | We will be using Eureka for our service discovery. | + services register each other and no further service discovery is required <br> - might be unneeded when migrating to certain container orchestrators |
| New Services should be cost-effective and quick to deploy. | We will be using AWS to deploy the microservices. | Lower upfront costs and faster setup, but creates dependency on the provider. |
| The microservices should be easily scalable, in case of usage spikes | We will create containers for each service and deploy them. This is going to be the standard platform. | This results in: <br>+ better scalability and resilience <br> + automated deployment easier <br> + Resource optimization <br> - more complex initial setup <br>  - requires specific tools (image scanning, orchestration) |
| Use a message broker to handle important communications between services. | We will be using RabbitMQ as our message broker. | This results in: <br> + fairly easy setup <br> + good fault-tolerance <br> - fairly resource intensive <br> - fairly low throughput |



</div>

# Glossary

<div class="sidebar">

<div class="title">

</div>

<div class="formalpara">

<div class="title">

Contents

</div>

The most important domain and technical terms that your stakeholders use
when discussing the system.

</div>

You can also see the glossary as source for translations if you work in
multi-language teams.

<div class="formalpara">

<div class="title">

Motivation

</div>

You should clearly define your terms, so that all stakeholders

</div>

- have an identical understanding of these terms

- do not use synonyms and homonyms

<div class="formalpara">

<div class="title">

Form

</div>

A table with columns \<Term\> and \<Definition\>.

</div>

Potentially more columns in case you need translations.

<div class="formalpara">

<div class="title">

Further Information

</div>

See [Glossary](https://docs.arc42.org/section-12/) in the arc42
documentation.

</div>

</div>

| Term         | Definition         |
|--------------|--------------------|
| *\<Term-1\>* | *\<definition-1\>* |
| *\<Term-2\>* | *\<definition-2\>* |
