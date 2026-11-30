# AWS Global Infrastructure

## AWS Solutions Architect Associate (SAA-C03) --- Study Notes

> **Quick memory trick:** Region = Location · Availability Zone (AZ) =
> Resilience/Availability · Edge Location = Speed

------------------------------------------------------------------------

## 1. What is AWS Global Infrastructure?

AWS Global Infrastructure is the worldwide network of AWS Regions,
Availability Zones, and edge locations that AWS uses to deliver cloud
services.

It is designed to help customers build applications that are: - **Highly
available** --- services can continue operating when part of the
infrastructure fails. - **Fault tolerant** --- applications can
withstand certain failures. - **Low latency** --- users can access
applications and content quickly. - **Secure and compliant** ---
customers can choose locations that help meet data residency and
regulatory requirements. - **Scalable** --- applications can grow to
serve more users and workloads.

The three core concepts in this topic are: 1. AWS Regions 2.
Availability Zones (AZs) 3. Edge Locations and the AWS edge network

------------------------------------------------------------------------

## 2. AWS Regions

### Definition

An **AWS Region** is a separate geographical area in which AWS operates
infrastructure.

A Region is made up of multiple, isolated Availability Zones. Regions
are geographically separate from one another.

### Important points

-   A Region is a geographical location, not a single data center.
-   Each Region contains multiple Availability Zones.
-   Resources are generally created in a selected Region.
-   Services, features, and prices may vary by Region.
-   Choose a Region based on latency, cost, service availability,
    compliance, and data residency requirements.
-   Data does not automatically replicate between Regions. Cross-Region
    replication or another architecture must be configured when
    required.

### Example Region names and codes

  Region name                Region code
  -------------------------- ------------------
  US East (N. Virginia)      `us-east-1`
  US West (Oregon)           `us-west-2`
  Asia Pacific (Mumbai)      `ap-south-1`
  Asia Pacific (Hyderabad)   `ap-south-2`
  Asia Pacific (Singapore)   `ap-southeast-1`

*Note: Region codes and service availability should be checked in the
AWS documentation when planning a real deployment.*

### Example

If most application users are in India, a company may choose the Mumbai
Region (`ap-south-1`) to provide a nearby deployment location. The final
choice should also consider the required AWS services, compliance, cost,
and resilience design.

### When should you use another Region?

A company may deploy in more than one Region for: - Disaster recovery
(DR). - Business continuity. - Serving users in different geographical
areas. - Meeting data residency or regulatory requirements. - Reducing
the impact of a Region-wide disruption.

------------------------------------------------------------------------

## 3. Availability Zones (AZs)

### Definition

An **Availability Zone** is one or more discrete data centers with
independent power, networking, and connectivity within an AWS Region.

Each AZ is designed to be isolated from failures in other AZs. AZs in a
Region are connected through high-bandwidth, low-latency networking.

### Important points

-   Every AZ belongs to a Region.
-   A Region contains multiple AZs.
-   AZs are designed for isolation from failures in other AZs.
-   Deploying application resources across multiple AZs can improve
    availability.
-   Multi-AZ deployment does not automatically make every application
    highly available; the application must be designed to use the
    additional AZs and handle failures.

### Simple architecture example

``` text
                 AWS Region
              (Example: Mumbai)
                       |
          +------------+------------+
          |            |            |
        AZ 1          AZ 2          AZ 3
          |            |            |
       EC2/App       EC2/App       Standby/
       instance      instance      other tier
```

This is an illustrative diagram. The number of AZs available and their
names vary by Region and account.

### Real-time example: Application high availability

Suppose an e-commerce application runs on two EC2 instances: - EC2
instance 1 is deployed in AZ 1. - EC2 instance 2 is deployed in AZ 2. -
An Elastic Load Balancing load balancer distributes traffic across
healthy targets.

If AZ 1 becomes unavailable, the load balancer can send traffic to
healthy targets in AZ 2, provided the application and its dependencies
are designed for this failure scenario.

### Multi-AZ benefits

-   Reduces dependence on a single AZ.
-   Helps improve application availability.
-   Supports fault isolation.
-   Can be used with services such as Elastic Load Balancing and Amazon
    RDS Multi-AZ.

### Important exam distinction

**Multi-AZ is primarily about availability and resilience.** It is not
the same as scaling an application to handle more traffic. Scaling is a
separate design concern.

------------------------------------------------------------------------

## 4. Edge Locations

### Definition

**Edge Locations** are sites in the AWS edge network that help deliver
content and network services closer to end users.

They are commonly associated with Amazon CloudFront, AWS's content
delivery network (CDN).

### Important points

-   Edge Locations are distributed across many geographical locations.
-   They help reduce latency by serving cached content closer to users.
-   They are not the same thing as Availability Zones.
-   They are not where you normally choose to deploy your main EC2
    application servers.
-   CloudFront can retrieve content from an origin, cache eligible
    content, and serve it to users from an edge location.

### Real-time example

Suppose a website is hosted in the Mumbai Region, but users access it
from India, the USA, and Europe.

Without a CDN, users may need to retrieve website content directly from
the origin in Mumbai.

With CloudFront: 1. A user requests website content. 2. CloudFront
directs the request through its edge network. 3. If the requested
content is cached at a suitable edge location, CloudFront can serve it
from cache. 4. If it is not cached, CloudFront retrieves it from the
origin and may cache it according to the cache settings.

This can reduce latency and reduce repeated requests to the origin.

### Main service

-   **Amazon CloudFront** --- content delivery network (CDN) used to
    deliver content with low latency.

Other AWS edge services and features include Route 53 and AWS Shield,
but they have different purposes. Do not assume that every Route 53 or
Shield function is performed by a CloudFront Edge Location.

------------------------------------------------------------------------

## 5. Region vs Availability Zone vs Edge Location

  -----------------------------------------------------------------------
  Feature           Region            Availability Zone Edge Location
  ----------------- ----------------- ----------------- -----------------
  Meaning           Separate          Isolated          Site in the AWS
                    geographical area infrastructure    edge network
                                      location within a 
                                      Region            

  Main purpose      Geographic        Availability and  Low-latency
                    deployment choice fault isolation   content delivery

  Relationship      Contains multiple Belongs to one    Part of the
                    AZs               Region            global edge
                                                        network

  Common example    Mumbai            An AZ in Mumbai   A CloudFront edge
                    (`ap-south-1`)                      site

  Key idea          Location          Resilience        Speed
  -----------------------------------------------------------------------

### Remember

-   **Region = Where you deploy.**
-   **AZ = How you improve availability within a Region.**
-   **Edge Location = How you deliver content closer to users.**

------------------------------------------------------------------------

## 6. Important AWS Services Related to This Topic

  -----------------------------------------------------------------------
  AWS service             Main purpose            Connection to global
                                                  infrastructure
  ----------------------- ----------------------- -----------------------
  Amazon EC2              Virtual servers         Instances are launched
                                                  in a selected Region
                                                  and subnet/AZ.

  Amazon CloudFront       Content delivery        Uses the AWS edge
                          network                 network to deliver
                                                  content closer to
                                                  users.

  Amazon Route 53         DNS and domain routing  Helps route users to
                                                  application endpoints.

  Elastic Load Balancing  Distributes incoming    Can distribute traffic
  (ELB)                   traffic                 across targets in
                                                  multiple AZs.

  Amazon RDS Multi-AZ     Managed relational      Maintains a standby in
                          database availability   another AZ for
                                                  supported
                                                  configurations.

  Amazon S3               Object storage          Data is stored
                                                  redundantly across
                                                  multiple AZs within an
                                                  AWS Region by default
                                                  for standard regional
                                                  storage classes;
                                                  storage-class behavior
                                                  varies.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 7. Practical Architecture: Highly Available Web Application

### Requirement

A company wants to host an e-commerce website in AWS. The application
should continue serving users if one AZ becomes unavailable, and users
around the world should receive website content quickly.

### Example architecture

``` text
                 Global users
                      |
                 Amazon Route 53
                      |
                Amazon CloudFront
                      |
             Application Load Balancer
                  /         \
                 /           \
             AZ 1              AZ 2
          EC2 instance      EC2 instance
                 \           /
                  \         /
                 Application tier
                      |
                Amazon RDS
                 Multi-AZ
```

### Component responsibilities

1.  **Route 53:** Resolves the website domain name and supports DNS
    routing.
2.  **CloudFront:** Delivers cacheable content through the AWS edge
    network.
3.  **Application Load Balancer:** Distributes application requests
    across healthy targets.
4.  **EC2 in multiple AZs:** Runs the application in more than one AZ.
5.  **RDS Multi-AZ:** Supports database availability through a standby
    deployment in another AZ for supported configurations.

### Why this design?

-   Multiple AZs reduce the risk of a single-AZ failure taking down the
    whole application.
-   A load balancer can route requests to healthy application targets.
-   CloudFront can reduce latency for cacheable content.
-   RDS Multi-AZ supports database availability.

**Important:** This is a simplified reference architecture. Production
systems also need health checks, backups, security controls, monitoring,
capacity planning, and application-level failure handling.

------------------------------------------------------------------------

## 8. High Availability vs Fault Tolerance vs Disaster Recovery

These terms are related, but they do not mean exactly the same thing.

  -----------------------------------------------------------------------
  Term                    Meaning                 Example
  ----------------------- ----------------------- -----------------------
  High Availability (HA)  Designed to minimize    Application instances
                          downtime                across multiple AZs

  Fault Tolerance         Designed to continue    A system with redundant
                          operating despite       components and
                          specified component     automatic failover
                          failures                

  Disaster Recovery (DR)  Process and             Recovery in another
                          architecture to recover Region
                          after a major           
                          disruption              
  -----------------------------------------------------------------------

### Exam tip

-   **Multi-AZ** commonly supports high availability within a Region.
-   **Multi-Region** can support disaster recovery and geographic
    resilience.
-   A second Region does not provide automatic disaster recovery unless
    replication, failover, and recovery procedures are configured.

------------------------------------------------------------------------

## 9. AWS SAA-C03 Exam Points

Remember these concepts:

1.  A Region is a separate geographical area.
2.  An Availability Zone is one or more isolated data centers within a
    Region.
3.  A Region contains multiple Availability Zones.
4.  AZs are connected with high-bandwidth, low-latency networking.
5.  Deploying across multiple AZs can improve availability.
6.  Edge Locations help deliver content closer to users.
7.  CloudFront is AWS's CDN.
8.  Multi-AZ and Multi-Region are different architecture choices.
9.  Data is not automatically replicated across Regions just because two
    Regions exist.
10. Choose Regions by considering latency, compliance, service
    availability, and cost.

------------------------------------------------------------------------

## 10. Interview Questions and Short Answers

### Q1. What is AWS Global Infrastructure?

AWS Global Infrastructure is the worldwide network of AWS Regions,
Availability Zones, and edge locations used to provide secure, reliable,
scalable, and low-latency cloud services.

### Q2. What is an AWS Region?

A Region is a separate geographical area where AWS operates
infrastructure. Each Region contains multiple Availability Zones.

### Q3. What is an Availability Zone?

An Availability Zone is one or more isolated data centers within an AWS
Region, with independent power, networking, and connectivity.

### Q4. What is an Edge Location?

An Edge Location is a site in the AWS edge network that helps deliver
content closer to users, commonly through Amazon CloudFront.

### Q5. What is the difference between a Region and an AZ?

A Region is a geographical area. An AZ is an isolated infrastructure
location within that Region. A Region contains multiple AZs.

### Q6. Why do we deploy applications across multiple AZs?

To reduce dependence on one AZ and improve availability. If one AZ has a
failure, application resources in another AZ may continue serving
traffic.

### Q7. What is CloudFront?

Amazon CloudFront is AWS's content delivery network. It uses the AWS
edge network to deliver content to users with low latency.

### Q8. What is the difference between Multi-AZ and Multi-Region?

Multi-AZ deploys resources across multiple Availability Zones within one
Region. Multi-Region uses more than one geographical Region and can
support disaster recovery or geographic distribution.

------------------------------------------------------------------------

## 11. Quick Revision Sheet

  -----------------------------------------------------------------------
  Question                            Answer
  ----------------------------------- -----------------------------------
  What is a Region?                   Geographical area

  What is an AZ?                      Isolated infrastructure location
                                      within a Region

  What does Multi-AZ improve?         High availability

  What is an Edge Location?           AWS edge-network site

  Which service uses Edge Locations   CloudFront
  for CDN?                            

  What is `ap-south-1`?               Mumbai Region

  What is `ap-south-2`?               Hyderabad Region

  What is Route 53?                   DNS service

  What distributes traffic across     Elastic Load Balancing
  targets?                            

  What is Multi-Region commonly used  Geographic resilience and disaster
  for?                                recovery
  -----------------------------------------------------------------------

### Final memory trick

-   **Region = Location**
-   **AZ = Availability**
-   **Edge = Speed**
-   **CloudFront = CDN**
-   **Multi-AZ = High Availability**
-   **Multi-Region = Disaster Recovery (when configured)**

------------------------------------------------------------------------

## 12. Practice Questions

Try answering these without checking the notes.

1.  What is the difference between an AWS Region and an Availability
    Zone?
2.  Can one Region contain multiple Availability Zones?
3.  Which AWS service delivers cached content from edge locations?
4.  Why do companies deploy EC2 instances in multiple AZs?
5.  Does creating resources in two Regions automatically replicate
    application data?
6.  Which architecture choice is commonly used for high availability
    within a Region?
7.  Which architecture choice can support disaster recovery across
    geographical areas?

**Suggested hands-on exercise:** Open the AWS Management Console, select
the Mumbai Region (`ap-south-1`), and inspect the Region and
Availability Zone options while creating a VPC or EC2 instance. Do not
launch paid resources unless needed; you can inspect the options and
cancel before creation.

------------------------------------------------------------------------

## Official AWS References

-   [AWS Global
    Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
-   [AWS Regions and Availability
    Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html)
-   [Amazon CloudFront](https://aws.amazon.com/cloudfront/)
-   [AWS Well-Architected
    Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
------------------------------------------------------------------------
![AWS Global Infrastructure](images/day01_a_clean_colorful_infographic_poster_in_portrait_a.png)
