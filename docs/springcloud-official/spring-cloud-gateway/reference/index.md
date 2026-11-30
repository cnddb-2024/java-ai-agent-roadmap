Spring Cloud Gateway :: Spring Cloud Gateway 

 Why Spring 

 Overview 
 Trending 
 Generative AI 
 Cloud 
 Architecture Patterns 
 Microservices 
 Reactive 
 Event Driven 
 Application Types 
 Web Applications 
 Serverless 
 Batch 

 Learn 

 Getting Started 
 Quickstart 
 Guides 
 Academy 
 Courses

 Get Certified

 Projects 

 Overview 
 Projects 
 Spring Boot 
 Spring Framework 
 Spring Cloud 
 Spring AI 
 Spring Data 
 Spring Integration 
 Spring Batch 
 Spring Security 
 Foundational Projects 
 Micrometer

 Reactor

 Development Tools 
 Spring Tools 
 Spring Initializr

 Resources 

 Blog 
 Release Calendar 
 Version Mappings 
 Release Highlights 
 Security Advisories 
 GitHub Orgs 
 Spring Projects

 Spring Cloud

 Community 

 Overview 
 Events 
 Authors 

 Enterprise 

 Overview 
 Long-term Support 
 Automated Upgrades 
 Governance and Compliance 
 Modern App Development 

 light 

 Spring Cloud Gateway 
 5.1.0 

 Search 

 Introduction 

 Spring Cloud Gateway Server WebFlux 

 How to Include Spring Cloud Gateway 

 Glossary 

 How It Works 

 Configuring Route Predicate Factories and Gateway Filter Factories 

 Route Predicate Factories 

 GatewayFilter Factories 

 AddRequestHeader GatewayFilter Factory 

 AddRequestHeadersIfNotPresent GatewayFilter Factory 

 AddRequestParameter GatewayFilter Factory 

 AddResponseHeader GatewayFilter Factory 

 CircuitBreaker GatewayFilter Factory 

 CacheRequestBody GatewayFilter Factory 

 DedupeResponseHeader GatewayFilter Factory 

 FallbackHeaders GatewayFilter Factory 

 JsonToGrpc GatewayFilter Factory 

 LocalResponseCache GatewayFilter Factory 

 MapRequestHeader GatewayFilter Factory 

 ModifyRequestBody GatewayFilter Factory 

 ModifyResponseBody GatewayFilter Factory 

 PrefixPath GatewayFilter Factory 

 PreserveHostHeader GatewayFilter Factory 

 RedirectTo GatewayFilter Factory 

 RemoveJsonAttributesResponseBody GatewayFilter Factory 

 RemoveRequestHeader GatewayFilter Factory 

 RemoveRequestParameter GatewayFilter Factory 

 RemoveResponseHeader GatewayFilter Factory 

 RequestHeaderSize GatewayFilter Factory 

 RequestHeaderToRequestUri GatewayFilter Factory 

 RequestRateLimiter GatewayFilter Factory 

 RewriteLocationResponseHeader GatewayFilter Factory 

 RewritePath GatewayFilter Factory 

 RewriteRequestParameter GatewayFilter Factory 

 RewriteResponseHeader GatewayFilter Factory 

 SaveSession GatewayFilter Factory 

 SecureHeaders GatewayFilter Factory 

 SetPath GatewayFilter Factory 

 SetRequestHeader GatewayFilter Factory 

 SetResponseHeader GatewayFilter Factory 

 SetStatus GatewayFilter Factory 

 StripPrefix GatewayFilter Factory 

 Retry GatewayFilter Factory 

 RequestSize GatewayFilter Factory 

 SetRequestHostHeader GatewayFilter Factory 

 TokenRelay GatewayFilter Factory 

 Default Filters 

 Global Filters 

 HttpHeadersFilters 

 TLS and SSL 

 Spring Security Integration 

 The HttpClientCustomizer 

 Configuration 

 Route Metadata Configuration 

 Http timeouts configuration 

 Fluent Java Routes API 

 DiscoveryClient Route Definition Locator 

 Reactor Netty Access Logs 

 CORS Configuration 

 Actuator API 

 Sharing Routes between multiple Gateway instances 

 Troubleshooting 

 Developer Guide 

 AOT and Native Image Support 

 Configuration properties 

 Spring Cloud Gateway Server Web MVC 

 How to Include Spring Cloud Gateway Server Web MVC 

 Glossary 

 How It Works 

 Java Routes API 

 Gateway Request Predicates 

 Gateway Handler Filter Functions 

 AdaptCachedBody Filter 

 AddRequestHeader Filter 

 AddRequestHeadersIfNotPresent Filter 

 AddRequestParameter Filter 

 AddResponseHeader Filter 

 CircuitBreaker Filter 

 DedupeResponseHeader Filter 

 FallbackHeaders Filter 

 LoadBalancer Filter 

 LocalResponseCache Filter 

 MapRequestHeader Filter 

 ModifyRequestBody Filter 

 ModifyResponseBody Filter 

 PrefixPath Filter 

 PreserveHostHeader Filter 

 RedirectTo Filter 

 RemoveRequestHeader GatewayFilter Factory 

 RemoveRequestParameter Filter 

 RemoveResponseHeader Filter 

 RequestHeaderSize Filter 

 RateLimiter Filter 

 RewriteLocationResponseHeader Filter 

 RewritePath Filter 

 RewriteResponseHeader Filter 

 SetPath Filter 

 SetRequestHeader Filter 

 SetResponseHeader Filter 

 SetStatus Filter 

 StripContextPath Filter 

 StripPrefix Filter 

 Retry Filter 

 RequestSize Filter 

 SetRequestHostHeader Filter 

 TokenRelay Filter 

 HttpHeadersFilters 

 Writing Custom Predicates and Filters 

 Working with Servlets and Servlet Filters 

 TLS and SSL 

 WebSockets 

 Spring Security Integration 

 Proxy Exchange Gateway with Spring Web MVC or WebFlux 

 Common application properties 

 Search 

 Edit this Page

 GitHub Project

 Stack Overflow

 Spring Cloud Gateway 
 Introduction 

 Spring Cloud Gateway 

 This project provides an API Gateway built on top of the Spring Ecosystem, including: Spring Framework 7, Spring Boot 4, and Project Reactor. Spring Cloud Gateway aims to provide a simple, yet effective way to route to APIs and provide cross cutting concerns to them such as: security, monitoring/metrics, and resiliency. 

 There are two distinct flavors of Spring Cloud Gateway: Server and Proxy Exchange . Each flavor offers WebFlux and Web MVC compatibility. 

 The Server variant is a full-featured API gateway that can be standalone or embedded in a Spring Boot application. 

 The Proxy Exchange variant is exclusively for use in annotation based WebFlux or Web MVC applications and allows the use of a special ProxyExchange object as a parameter to a web handler method. 

 Spring Cloud Gateway Server WebFlux 

 Spring Cloud Gateway 

 Stable

 5.1.0

 5.0.5

 4.3.5

 4.2.7

 4.1.9

 Snapshot

 5.1.1-SNAPSHOT

 5.0.6-SNAPSHOT

 Related Spring Documentation

 Spring Boot

 Spring Framework

 Spring Cloud

 Spring Cloud Build

 Spring Cloud Bus

 Spring Cloud Circuit Breaker

 Spring Cloud Commons

 Spring Cloud Config

 Spring Cloud Consul

 Spring Cloud Contract

 Spring Cloud Function

 Spring Cloud Gateway

 Spring Cloud Kubernetes

 Spring Cloud Netflix

 Spring Cloud OpenFeign

 Spring Cloud Stream

 Spring Cloud Task

 Spring Cloud Vault

 Spring Cloud Zookeeper

 Spring Data

 Spring Data Cassandra

 Spring Data Commons

 Spring Data Couchbase

 Spring Data Elasticsearch

 Spring Data JPA

 Spring Data KeyValue

 Spring Data LDAP

 Spring Data MongoDB

 Spring Data Neo4j

 Spring Data Redis

 Spring Data JDBC & R2DBC

 Spring Data REST

 Spring Integration

 Spring Batch

 Spring Security

 Spring Authorization Server

 Spring LDAP

 Spring Security Kerberos

 Spring Session

 Spring Vault

 Spring AI

 Spring AMQP

 Spring CLI

 Spring GraphQL

 Spring for Apache Kafka

 Spring Modulith

 Spring for Apache Pulsar

 Spring Shell

 All Docs... 

 Copyright © 2005 - Broadcom. All Rights Reserved. The term "Broadcom" refers to Broadcom Inc. and/or its subsidiaries. Terms of Use • Privacy • Trademark Guidelines • Thank you • Your California Privacy Rights • Cookie Settings 
 Apache®, Apache Tomcat®, Apache Kafka®, Apache Cassandra™, and Apache Geode™ are trademarks or registered trademarks of the Apache Software Foundation in the United States and/or other countries. Java™, Java™ SE, Java™ EE, and OpenJDK™ are trademarks of Oracle and/or its affiliates. Kubernetes® is a registered trademark of the Linux Foundation in the United States and other countries. Linux® is the registered trademark of Linus Torvalds in the United States and other countries. Windows® and Microsoft® Azure are registered trademarks of Microsoft Corporation. “AWS” and “Amazon Web Services” are trademarks or registered trademarks of Amazon.com Inc. or its affiliates. All other trademarks and copyrights are property of their respective owners and are only mentioned for informative purposes. Other names may be trademarks of their respective owners. 

 Search in all Spring Docs