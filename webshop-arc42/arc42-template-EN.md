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

<figure>
<img src="images/architecture.drawio.png" alt="Building Block View Level 1" />
</figure>


</div>

## Whitebox Overall System

<div class="sidebar">

<div class="title">

</div>

Here you describe the decomposition of the overall system using the
following white box template. It contains

- an overview diagram

- a motivation for the decomposition

- black box descriptions of the contained building blocks. For these we
  offer you alternatives:

  - use *one* table for a short and pragmatic overview of all contained
    building blocks and their interfaces

  - use a list of black box descriptions of the building blocks
    according to the black box template (see below). Depending on your
    choice of tool this list could be sub-chapters (in text files),
    sub-pages (in a Wiki) or nested elements (in a modeling tool).

- (optional:) important interfaces, that are not explained in the black
  box templates of a building block, but are very important for
  understanding the white box. Since there are so many ways to specify
  interfaces, we do not provide a specific template for them. In the
  worst case you have to specify and describe syntax, semantics,
  protocols, error handling, restrictions, versions, qualities,
  necessary compatibilities and many things more. In the best case you
  will get away with examples or simple signatures.

</div>

***\<Overview Diagram\>***

Motivation  
*\<text explanation\>*

Contained Building Blocks  
*\<Description of contained building block (black boxes)\>*

Important Interfaces  
*\<Description of important interfaces\>*

<div class="sidebar">

<div class="title">

</div>

Insert your explanations of black boxes from level 1:

If you use tabular form you will only describe your black boxes with
name and responsibility according to the following schema:

| **Name**          | **Responsibility** |
|-------------------|--------------------|
| *\<black box 1\>* |  *\<Text\>*        |
| *\<black box 2\>* |  *\<Text\>*        |

If you use a list of black box descriptions then you fill in a separate
black box template for every important building block . Its headline is
the name of the black box.

</div>

### \<Name black box 1\>

<div class="sidebar">

<div class="title">

</div>

Here you describe \<black box 1\> according the the following black box
template:

- Purpose/Responsibility

- Interface(s), when they are not extracted as separate paragraphs. This
  interfaces may include qualities and performance characteristics.

- (Optional) Quality-/Performance characteristics of the black box,
  e.g.availability, run time behavior, …​.

- (Optional) directory/file location

- (Optional) Fulfilled requirements (if you need traceability to
  requirements).

- (Optional) Open issues/problems/risks

</div>

*\<Purpose/Responsibility\>*

*\<Interface(s)\>*

*\<(Optional) Quality/Performance Characteristics\>*

*\<(Optional) Directory/File Location\>*

*\<(Optional) Fulfilled Requirements\>*

*\<(optional) Open Issues/Problems/Risks\>*

### \<Name black box 2\>

*\<black box template\>*

### \<Name black box n\>

*\<black box template\>*

### \<Name interface 1\>

…​

### \<Name interface m\>

## Level 2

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

## Level 3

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
