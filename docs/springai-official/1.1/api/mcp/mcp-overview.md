Model Context Protocol (MCP) :: Spring AI Reference 

 Why Spring 

 Overview 
 Microservices 
 Reactive 
 Event
 Driven 
 Cloud 
 Web
 Applications 
 Serverless 
 Batch 

 Learn 

 Overview 
 Quickstart 
 Guides 
 Blog 

 Projects 

 Overview 
 Spring Boot 
 Spring Framework 
 Spring Cloud 
 Spring Cloud Data Flow 
 Spring Data 
 Spring Integration 
 Spring Batch 
 Spring Security 
 View all projects 
 DEVELOPMENT TOOLS 
 Spring Tools 4 
 Spring Initializr

 Academy 

 Courses 
 Get Certified 

 Solutions 

 Overview 
 Spring Runtime 
 Spring Consulting 
 Spring Academy For Teams 
 Security Advisories 

 Community 

 Overview 
 Events 
 Team 

 light 

 Spring AI 
 1.1.8 

 Search 

 Overview 

 AI Concepts 

 Getting Started 

 Reference 

 Chat Client API 

 Advisors 

 Recursive Advisors 

 Prompts 

 Structured Output 

 Multimodality 

 Models 

 Chat Models 

 Chat Models Comparison 

 Amazon Bedrock Converse 

 Anthropic 

 Azure OpenAI 

 DeepSeek 

 Docker Model Runner 

 Google 

 Google GenAI 

 Google VertexAI 

 VertexAI Gemini 

 Groq 

 Hugging Face 

 Mistral AI 

 MiniMax 

 Moonshot AI 

 NVIDIA 

 Ollama 

 Perplexity AI 

 OCI Generative AI 

 Cohere 

 OpenAI SDK (Official) 

 OpenAI 

 QianFan 

 ZhiPu AI 

 Embedding Models 

 Amazon Bedrock 

 Cohere 

 Titan 

 Azure OpenAI 

 Google 

 Google GenAI Text Embedding 

 Mistral AI 

 MiniMax 

 OCI GenAI 

 Ollama 

 (ONNX) Transformers 

 OpenAI SDK (Official) 

 OpenAI 

 PostgresML 

 QianFan 

 VertexAI 

 Text Embedding 

 Multimodal Embedding 

 ZhiPu AI 

 Image Models 

 Azure OpenAI 

 OpenAI SDK (Official) 

 OpenAI 

 Stability 

 ZhiPuAI 

 QianFan 

 Audio Models 

 Transcription API 

 Azure OpenAI 

 OpenAI 

 Text-To-Speech (TTS) API 

 OpenAI 

 ElevenLabs 

 Moderation Models 

 OpenAI 

 Mistral AI 

 Chat Memory 

 Tool Calling 

 Model Context Protocol (MCP) 

 MCP Client Boot Starters 

 MCP Server Boot Starters 

 STDIO and SSE MCP Servers 

 Streamable-HTTP MCP Servers 

 Stateless Streamable-HTTP MCP Servers 

 MCP Security (WIP) 

 MCP Annotations 

 Client Annotations 

 Server Annotations 

 Special Parameters 

 MCP Annotations Examples 

 Retrieval Augmented Generation (RAG) 

 ETL Pipeline 

 Model Evaluation 

 Vector Databases 

 Azure AI Service 

 Azure Cosmos DB 

 Apache Cassandra Vector Store 

 Chroma 

 Couchbase 

 Elasticsearch 

 GemFire 

 MariaDB Vector Store 

 Milvus 

 MongoDB Atlas 

 Neo4j 

 OpenSearch 

 Oracle 

 PGvector 

 Pinecone 

 Qdrant 

 Redis 

 SAP Hana 

 Typesense 

 Weaviate 

 Observability 

 Development-time Services 

 Testing 

 Testcontainers 

 Guides 

 Awesome Spring AI 

 Getting Started with MCP 

 Dynamic Tool Discovery 

 LLM-as-a-Judge Evaluation 

 Prompt Engineering Patterns 

 Building Effective Agents 

 Deploying to the Cloud 

 Upgrade Notes 

 Migrating FunctionCallback to ToolCallback API 

 Search 

 Edit this Page

 GitHub Project

 Stack Overflow

 Spring AI 
 Reference 
 Model Context Protocol (MCP) 

 For the latest stable version, please use Spring AI 2.1.0 ! 

 Model Context Protocol (MCP) 

 New to MCP? Start with our Getting Started with MCP guide for a quick introduction and hands-on examples.

 The Model Context Protocol (MCP) is a standardized protocol that enables AI models to interact with external tools and resources in a structured way.
Think of it as a bridge between your AI models and the real world - allowing them to access databases, APIs, file systems, and other external services through a consistent interface.
It supports multiple transport mechanisms to provide flexibility across different environments. 

 The MCP Java SDK provides a Java implementation of the Model Context Protocol, enabling standardized interaction with AI models and tools through both synchronous and asynchronous communication patterns. 

 Spring AI embraces MCP with comprehensive support through dedicated Boot Starters and MCP Java Annotations, making it easier than ever to build sophisticated AI-powered applications that can seamlessly connect to external systems.
This means Spring developers can participate in both sides of the MCP ecosystem - building AI applications that consume MCP servers and creating MCP servers that expose Spring-based services to the wider AI community.
Bootstrap your AI applications with MCP support using Spring Initializer . 

 MCP Java SDK Architecture 

This section provides an overview for the MCP Java SDK architecture .
For the Spring AI MCP integration, refer to the Spring AI MCP Boot Starters documentation.

 The Java MCP implementation follows a three-layer architecture that separates concerns for maintainability and flexibility: 

 Figure 1. MCP Stack Architecture 

 Client/Server Layer (Top) 

 The top layer handles the main application logic and protocol operations: 

 McpClient - Manages client-side operations and server connections 

 McpServer - Handles server-side protocol operations and client requests 

 Both components utilize the session layer below for communication management 

 Session Layer (Middle) 

 The middle layer manages communication patterns and maintains connection state: 

 McpSession - Core session management interface 

 McpClientSession - Client-specific session implementation 

 McpServerSession - Server-specific session implementation 

 Transport Layer (Bottom) 

 The bottom layer handles the actual message transport and serialization: 

 McpTransport - Manages JSON-RPC message serialization and deserialization 

 Supports multiple transport implementations (STDIO, HTTP/SSE, Streamable-HTTP, etc.) 

 Provides the foundation for all higher-level communication 

 MCP Client 

 The MCP Client is a key component in the Model Context Protocol (MCP) architecture, responsible for establishing and managing connections with MCP servers. It implements the client-side of the protocol, handling: 

 Protocol version negotiation to ensure compatibility with servers 

 Capability negotiation to determine available features 

 Message transport and JSON-RPC communication 

 Tool discovery and execution 

 Resource access and management 

 Prompt system interactions 

 Optional features: 

 Roots management 

 Sampling support 

 Synchronous and asynchronous operations 

 Transport options: 

 Stdio-based transport for process-based communication 

 Java HttpClient-based SSE client transport 

 WebFlux SSE client transport for reactive HTTP streaming 

 MCP Server 

 The MCP Server is a foundational component in the Model Context Protocol (MCP) architecture that provides tools, resources, and capabilities to clients. It implements the server-side of the protocol, responsible for: 

 Server-side protocol operations implementation 

 Tool exposure and discovery 

 Resource management with URI-based access 

 Prompt template provision and handling 

 Capability negotiation with clients 

 Structured logging and notifications 

 Concurrent client connection management 

 Synchronous and Asynchronous API support 

 Transport implementations: 

 Stdio, Streamable-HTTP, Stateless Streamable-HTTP, SSE 

 For detailed implementation guidance, using the low-level MCP Client/Server APIs, refer to the MCP Java SDK documentation .
For simplified setup using Spring Boot, use the MCP Boot Starters described below. 

 Spring AI MCP Integration 

 Spring AI provides MCP integration through the following Spring Boot starters: 

 Client Starters 

 spring-ai-starter-mcp-client - Core starter providing STDIO , Servlet-based Streamable-HTTP , Stateless Streamable-HTTP and SSE support 

 spring-ai-starter-mcp-client-webflux - WebFlux-based Streamable-HTTP , Stateless Streamable-HTTP and SSE transport implementation 

 Server Starters 

 STDIO 

 Server Type 
 Dependency 
 Property 

 Standard Input/Output (STDIO) 
 spring-ai-starter-mcp-server 
 spring.ai.mcp.server.stdio=true 

 WebMVC 

 Server Type 
 Dependency 
 Property 

 SSE WebMVC 
 spring-ai-starter-mcp-server-webmvc 
 spring.ai.mcp.server.protocol=SSE or empty 

 Streamable-HTTP WebMVC 
 spring-ai-starter-mcp-server-webmvc 
 spring.ai.mcp.server.protocol=STREAMABLE 

 Stateless Streamable-HTTP WebMVC 
 spring-ai-starter-mcp-server-webmvc 
 spring.ai.mcp.server.protocol=STATELESS 

 WebFlux (Reactive) 

 Server Type 
 Dependency 
 Property 

 SSE WebFlux 
 spring-ai-starter-mcp-server-webflux 
 spring.ai.mcp.server.protocol=SSE or empty 

 Streamable-HTTP WebFlux 
 spring-ai-starter-mcp-server-webflux 
 spring.ai.mcp.server.protocol=STREAMABLE 

 Stateless Streamable-HTTP WebFlux 
 spring-ai-starter-mcp-server-webflux 
 spring.ai.mcp.server.protocol=STATELESS 

 Spring AI MCP Annotations 

 In addition to the programmatic MCP client & server configuration, Spring AI provides annotation-based method handling for MCP servers and clients through the MCP Annotations module.
This approach simplifies the creation and registration of MCP operations using a clean, declarative programming model with Java annotations. 

 The MCP Annotations module enables developers to: 

 Create MCP tools, resources, and prompts using simple annotations 

 Handle client-side notifications and requests declaratively 

 Reduce boilerplate code and improve maintainability 

 Automatically generate JSON schemas for tool parameters 

 Access special parameters and context information 

 Key features include: 

 Server Annotations : @McpTool , @McpResource , @McpPrompt , @McpComplete 

 Client Annotations : @McpLogging , @McpSampling , @McpElicitation , @McpProgress 

 Special Parameters : McpSyncServerExchange , McpAsyncServerExchange , McpTransportContext , McpMeta 

 Automatic Discovery : Annotation scanning with configurable package inclusion/exclusion 

 Spring Boot Integration : Seamless integration with MCP Boot Starters 

 Additional Resources 

 MCP Annotations Documentation 

 MCP Client Boot Starters Documentation 

 MCP Server Boot Starters Documentation 

 MCP Utilities Documentation 

 Model Context Protocol Specification 

 Tool Calling 
 MCP Client Boot Starters 

 Spring AI 

 Stable

 2.1.0

 2.0.2

 1.1.8

 1.0.9

 Preview

 2.0.0-RC2

 Snapshot

 2.1.1-SNAPSHOT

 2.0.4-SNAPSHOT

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