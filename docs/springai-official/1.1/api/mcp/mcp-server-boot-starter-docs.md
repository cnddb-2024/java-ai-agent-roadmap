MCP Server Boot Starter :: Spring AI Reference 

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
 MCP Server Boot Starters 

 For the latest stable version, please use Spring AI 2.1.0 ! 

 MCP Server Boot Starter 

 Model Context Protocol (MCP) Servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
Each server provides focused functionality for a particular domain. 

 The Spring AI MCP Server Boot Starters provide auto-configuration for setting up MCP Servers in Spring Boot applications.
They enable seamless integration of MCP server capabilities with Spring Boot’s auto-configuration system. 

 The MCP Server Boot Starters offer: 

 Automatic configuration of MCP server components, including tools, resources, and prompts 

 Support for different MCP protocol versions, including STDIO, SSE, Streamable-HTTP, and stateless servers 

 Support for both synchronous and asynchronous operation modes 

 Multiple transport layer options 

 Flexible tool, resource, and prompt specification 

 Change notification capabilities 

 Annotation-based server development with automatic bean scanning and registration 

 MCP Server Boot Starters 

 MCP Servers support multiple protocol and transport mechanisms.
Use the dedicated starter and the correct spring.ai.mcp.server.protocol property to configure your server: 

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

 Stateless WebMVC 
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

 Stateless WebFlux 
 spring-ai-starter-mcp-server-webflux 
 spring.ai.mcp.server.protocol=STATELESS 

 Server Capabilities 

 Depending on the server and transport types, MCP Servers can support various capabilities, such as: 

 Tools - Allows servers to expose tools that can be invoked by language models. Note that all available tools in the application context are published as MCP tools, including tools obtained from MCP clients. 

 Resources - Provides a standardized way for servers to expose resources to clients 

 Prompts - Provides a standardized way for servers to expose prompt templates to clients 

 Utility/Completions - Provides a standardized way for servers to offer argument autocompletion suggestions for prompts and resource URIs 

 Utility/Logging - Provides a standardized way for servers to send structured log messages to clients 

 Utility/Progress - Optional progress tracking for long-running operations through notification messages 

 Utility/Ping - Optional health check mechanism for the server to report its status 

 All capabilities are enabled by default. Disabling a capability will prevent the server from registering and exposing the corresponding features to clients. 

 Server Protocols 

 MCP provides several protocol types including: 

 STDIO - In process (e.g. server runs inside the host application) protocol. Communication is over standard in and standard out. To enable the STDIO set spring.ai.mcp.server.stdio=true . 

 SSE - Server-sent events protocol for real-time updates. The server operates as an independent process that can handle multiple client connections. 

 Streamable-HTTP - The Streamable HTTP transport allows MCP servers to operate as independent processes that can handle multiple client connections using HTTP POST and GET requests, with optional Server-Sent Events (SSE) streaming for multiple server messages. It replaces the SSE transport. To enable the STREAMABLE protocol, set spring.ai.mcp.server.protocol=STREAMABLE . 

 Stateless - Stateless MCP servers are designed for simplified deployments where session state is not maintained between requests.
They are ideal for microservices architectures and cloud-native deployments. To enable the STATELESS protocol, set spring.ai.mcp.server.protocol=STATELESS . 

 Sync/Async Server API Options 

 The MCP Server API supports imperative (i.e. synchronous) and reactive (e.g. asynchronous) programming models. 

 Synchronous Server - The default server type implemented using McpSyncServer .
It is designed for straightforward request-response patterns in your applications.
To enable this server type, set spring.ai.mcp.server.type=SYNC in your configuration.
When activated, it automatically handles the configuration of synchronous tool specifications. 

 NOTE: The SYNC server will register only synchronous MCP annotated methods. Asynchronous methods will be ignored. 

 Asynchronous Server - The asynchronous server implementation uses McpAsyncServer and is optimized for non-blocking operations.
To enable this server type, configure your application with spring.ai.mcp.server.type=ASYNC .
This server type automatically sets up asynchronous tool specifications with built-in Project Reactor support. 

 NOTE: The ASYNC server will register only asynchronous MCP annotated methods. Synchronous methods will be ignored. 

 MCP Server Annotations 

 The MCP Server Boot Starters provide comprehensive support for annotation-based server development, allowing you to create MCP servers using declarative Java annotations instead of manual configuration. 

 Key Annotations 

 @McpTool - Mark methods as MCP tools with automatic JSON schema generation 

 @McpResource - Provide access to resources via URI templates 

 @McpPrompt - Generate prompt messages for AI interactions 

 @McpComplete - Provide auto-completion functionality for prompts 

 Special Parameters 

 The annotation system supports special parameter types that provide additional context: 

 McpMeta - Access metadata from MCP requests 

 @McpProgressToken - Receive progress tokens for long-running operations 

 McpSyncServerExchange / McpAsyncServerExchange - Full server context for advanced operations 

 McpTransportContext - Lightweight context for stateless operations 

 CallToolRequest - Dynamic schema support for flexible tools 

 Simple Example 

 @Component
public class CalculatorTools {

 @McpTool(name = "add", description = "Add two numbers together")
 public int add(
 @McpToolParam(description = "First number", required = true) int a,
 @McpToolParam(description = "Second number", required = true) int b) {
 return a + b;
 }

 @McpResource(uri = "config://{key}", name = "Configuration")
 public String getConfig(String key) {
 return configData.get(key);
 }
} 

 Auto-Configuration 

 With Spring Boot auto-configuration, annotated beans are automatically detected and registered: 

 @SpringBootApplication
public class McpServerApplication {
 public static void main(String[] args) {
 SpringApplication.run(McpServerApplication.class, args);
 }
} 

 The auto-configuration will: 

 Scan for beans with MCP annotations 

 Create appropriate specifications 

 Register them with the MCP server 

 Handle both sync and async implementations based on configuration 

 Configuration Properties 

 Configure the server annotation scanner: 

 spring:
 ai:
 mcp:
 server:
 type: SYNC # or ASYNC
 annotation-scanner:
 enabled: true 

 Additional Resources 

 Server Annotations Reference - Complete guide to server annotations 

 Special Parameters - Advanced parameter injection 

 Examples - Comprehensive examples and use cases 

 Example Applications 

 Weather Server (SSE WebFlux) - Spring AI MCP Server Boot Starter with WebFlux transport 

 Weather Server (STDIO) - Spring AI MCP Server Boot Starter with STDIO transport 

 Weather Server Manual Configuration - Spring AI MCP Server Boot Starter that doesn’t use auto-configuration but uses the Java SDK to configure the server manually 

 Streamable-HTTP WebFlux/WebMVC Example - TODO 

 Stateless WebFlux/WebMVC Example - TODO 

 Additional Resources 

 MCP Server Annotations - Declarative server development with annotations 

 Special Parameters - Advanced parameter injection and context access 

 MCP Annotations Examples - Comprehensive examples and use cases 

 Spring AI Documentation 

 Model Context Protocol Specification 

 Spring Boot Auto-configuration 

 MCP Client Boot Starters 
 STDIO and SSE MCP Servers 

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