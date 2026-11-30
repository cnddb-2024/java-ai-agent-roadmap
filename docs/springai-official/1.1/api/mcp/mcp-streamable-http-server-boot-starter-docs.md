Untitled :: Spring AI Reference 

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
 Streamable-HTTP MCP Servers 

 For the latest stable version, please use Spring AI 2.1.0 ! 

 Streamable-HTTP MCP Servers 

 The Streamable HTTP transport allows MCP servers to operate as independent processes that can handle multiple client connections using HTTP POST and GET requests, with optional Server-Sent Events (SSE) streaming for multiple server messages. It replaces the SSE transport. 

 These servers, introduced with spec version 2025-03-26 , are ideal for applications that need to notify clients about dynamic changes to tools, resources, or prompts. 

Set the spring.ai.mcp.server.protocol=STREAMABLE property

Use the Streamable-HTTP clients to connect to the Streamable-HTTP servers.

 Streamable-HTTP WebMVC Server 

 Use the spring-ai-starter-mcp-server-webmvc dependency: 

 <dependency>
 <groupId>org.springframework.ai</groupId>
 <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency> 

 and set the spring.ai.mcp.server.protocol property to STREAMABLE . 

 Full MCP server capabilities with Spring MVC Streamable transport 

 Support for tools, resources, prompts, completion, logging, progression, ping, root-changes capabilities 

 Persistent connection management 

 Streamable-HTTP WebFlux Server 

 Use the spring-ai-starter-mcp-server-webflux dependency: 

 <dependency>
 <groupId>org.springframework.ai</groupId>
 <artifactId>spring-ai-starter-mcp-server-webflux</artifactId>
</dependency> 

 and set the spring.ai.mcp.server.protocol property to STREAMABLE . 

 Reactive MCP server with WebFlux Streamable transport 

 Support for tools, resources, prompts, completion, logging, progression, ping, root-changes capabilities 

 Non-blocking, persistent connection management 

 Configuration Properties 

 Common Properties 

 All common properties are prefixed with spring.ai.mcp.server : 

 Property 
 Description 
 Default 

 enabled 
 Enable/disable the streamable MCP server 
 true 

 protocol 
 MCP server protocol 
 Must be set to STREAMABLE to enable the streamable server 

 tool-callback-converter 
 Enable/disable the conversion of Spring AI ToolCallbacks into MCP Tool specs 
 true 

 name 
 Server name for identification 
 mcp-server 

 version 
 Server version 
 1.0.0 

 instructions 
 Optional instructions for client interaction 
 null 

 type 
 Server type (SYNC/ASYNC) 
 SYNC 

 capabilities.resource 
 Enable/disable resource capabilities 
 true 

 capabilities.tool 
 Enable/disable tool capabilities 
 true 

 capabilities.prompt 
 Enable/disable prompt capabilities 
 true 

 capabilities.completion 
 Enable/disable completion capabilities 
 true 

 resource-change-notification 
 Enable resource change notifications 
 true 

 prompt-change-notification 
 Enable prompt change notifications 
 true 

 tool-change-notification 
 Enable tool change notifications 
 true 

 tool-response-mime-type 
 Response MIME type per tool name 
 - 

 request-timeout 
 Request timeout duration 
 20 seconds 

 MCP Annotations Properties 

 MCP Server Annotations provide a declarative way to implement MCP server handlers using Java annotations. 

 The server mcp-annotations properties are prefixed with spring.ai.mcp.server.annotation-scanner : 

 Property 
 Description 
 Default Value 

 enabled 
 Enable/disable the MCP server annotations auto-scanning 
 true 

 Streamable-HTTP Properties 

 All streamable-HTTP properties are prefixed with spring.ai.mcp.server.streamable-http : 

 Property 
 Description 
 Default 

 mcp-endpoint 
 Custom MCP endpoint path 
 /mcp 

 keep-alive-interval 
 Connection keep-alive interval 
 null (disabled) 

 disallow-delete 
 Disallow delete operations 
 false 

 Features and Capabilities 

 The MCP Server supports four main capability types that can be individually enabled or disabled: 

 Tools - Enable/disable tool capabilities with spring.ai.mcp.server.capabilities.tool=true|false 

 Resources - Enable/disable resource capabilities with spring.ai.mcp.server.capabilities.resource=true|false 

 Prompts - Enable/disable prompt capabilities with spring.ai.mcp.server.capabilities.prompt=true|false 

 Completions - Enable/disable completion capabilities with spring.ai.mcp.server.capabilities.completion=true|false 

 All capabilities are enabled by default. Disabling a capability will prevent the server from registering and exposing the corresponding features to clients. 

 The MCP Server Boot Starter allows servers to expose tools, resources, and prompts to clients.
It automatically converts custom capability handlers registered as Spring beans to sync/async specifications based on the server type: 

 Tools 

 Allows servers to expose tools that can be invoked by language models. The MCP Server Boot Starter provides: 

 Change notification support 

 Spring AI Tools are automatically converted to sync/async specifications based on the server type 

 Automatic tool specification through Spring beans: 

 @Bean
public ToolCallbackProvider myTools(...) {
 List<ToolCallback> tools = ...
 return ToolCallbackProvider.from(tools);
} 

 or using the low-level API: 

 @Bean
public List<McpServerFeatures.SyncToolSpecification> myTools(...) {
 List<McpServerFeatures.SyncToolSpecification> tools = ...
 return tools;
} 

 The auto-configuration will automatically detect and register all tool callbacks from: 

 Individual ToolCallback beans 

 Lists of ToolCallback beans 

 ToolCallbackProvider beans 

 Tools are de-duplicated by name, with the first occurrence of each tool name being used. 

You can disable the automatic detection and registration of all tool callbacks by setting the tool-callback-converter to false .

 Tool Context Support 

 The ToolContext is supported, allowing contextual information to be passed to tool calls. It contains an McpSyncServerExchange instance under the exchange key, accessible via McpToolUtils.getMcpExchange(toolContext) . See this example demonstrating exchange.loggingNotification(…​) and exchange.createMessage(…​) . 

 Resources 

 Provides a standardized way for servers to expose resources to clients. 

 Static and dynamic resource specifications 

 Optional change notifications 

 Support for resource templates 

 Automatic conversion between sync/async resource specifications 

 Automatic resource specification through Spring beans: 

 @Bean
public List<McpServerFeatures.SyncResourceSpecification> myResources(...) {
 var systemInfoResource = new McpSchema.Resource(...);
 var resourceSpecification = new McpServerFeatures.SyncResourceSpecification(systemInfoResource, (exchange, request) -> {
 try {
 var systemInfo = Map.of(...);
 String jsonContent = new ObjectMapper().writeValueAsString(systemInfo);
 return new McpSchema.ReadResourceResult(
 List.of(new McpSchema.TextResourceContents(request.uri(), "application/json", jsonContent)));
 }
 catch (Exception e) {
 throw new RuntimeException("Failed to generate system info", e);
 }
 });

 return List.of(resourceSpecification);
} 

 Prompts 

 Provides a standardized way for servers to expose prompt templates to clients. 

 Change notification support 

 Template versioning 

 Automatic conversion between sync/async prompt specifications 

 Automatic prompt specification through Spring beans: 

 @Bean
public List<McpServerFeatures.SyncPromptSpecification> myPrompts() {
 var prompt = new McpSchema.Prompt("greeting", "A friendly greeting prompt",
 List.of(new McpSchema.PromptArgument("name", "The name to greet", true)));

 var promptSpecification = new McpServerFeatures.SyncPromptSpecification(prompt, (exchange, getPromptRequest) -> {
 String nameArgument = (String) getPromptRequest.arguments().get("name");
 if (nameArgument == null) { nameArgument = "friend"; }
 var userMessage = new PromptMessage(Role.USER, new TextContent("Hello " + nameArgument + "! How can I assist you today?"));
 return new GetPromptResult("A personalized greeting message", List.of(userMessage));
 });

 return List.of(promptSpecification);
} 

 Completions 

 Provides a standardized way for servers to expose completion capabilities to clients. 

 Support for both sync and async completion specifications 

 Automatic registration through Spring beans: 

 @Bean
public List<McpServerFeatures.SyncCompletionSpecification> myCompletions() {
 var completion = new McpServerFeatures.SyncCompletionSpecification(
 new McpSchema.PromptReference(
 "ref/prompt", "code-completion", "Provides code completion suggestions"),
 (exchange, request) -> {
 // Implementation that returns completion suggestions
 return new McpSchema.CompleteResult(List.of("python", "pytorch", "pyside"), 10, true);
 }
 );

 return List.of(completion);
} 

 Logging 

 Provides a standardized way for servers to send structured log messages to clients.
From within the tool, resource, prompt or completion call handler use the provided McpSyncServerExchange / McpAsyncServerExchange exchange object to send logging messages: 

 (exchange, request) -> {
 exchange.loggingNotification(LoggingMessageNotification.builder()
 .level(LoggingLevel.INFO)
 .logger("test-logger")
 .data("This is a test log message")
 .build());
} 

 On the MCP client you can register logging consumers to handle these messages: 

 mcpClientSpec.loggingConsumer((McpSchema.LoggingMessageNotification log) -> {
 // Handle log messages
}); 

 Progress 

 Provides a standardized way for servers to send progress updates to clients.
From within the tool, resource, prompt or completion call handler use the provided McpSyncServerExchange / McpAsyncServerExchange exchange object to send progress notifications: 

 (exchange, request) -> {
 exchange.progressNotification(ProgressNotification.builder()
 .progressToken("test-progress-token")
 .progress(0.25)
 .total(1.0)
 .message("tool call in progress")
 .build());
} 

 The Mcp Client can receive progress notifications and update its UI accordingly.
For this it needs to register a progress consumer. 

 mcpClientSpec.progressConsumer((McpSchema.ProgressNotification progress) -> {
 // Handle progress notifications
}); 

 Root List Changes 

 When roots change, clients that support listChanged send a root change notification. 

 Support for monitoring root changes 

 Automatic conversion to async consumers for reactive applications 

 Optional registration through Spring beans 

 @Bean
public BiConsumer<McpSyncServerExchange, List<McpSchema.Root>> rootsChangeHandler() {
 return (exchange, roots) -> {
 logger.info("Registering root resources: {}", roots);
 };
} 

 Ping 

 Ping mechanism for the server to verify that its clients are still alive.
From within the tool, resource, prompt or completion call handler use the provided McpSyncServerExchange / McpAsyncServerExchange exchange object to send ping messages: 

 (exchange, request) -> {
 exchange.ping();
} 

 Keep Alive 

 Server can optionally, periodically issue pings to connected clients to verify connection health. 

 By default, keep-alive is disabled.
To enable keep-alive, set the keep-alive-interval property in your configuration: 

 spring:
 ai:
 mcp:
 server:
 streamable-http:
 keep-alive-interval: 30s 

Currently, for streamable-http servers, the keep-alive mechanism is available only for the Listening for Messages from the Server (SSE) connection.

 Usage Examples 

 Streamable HTTP Server Configuration 

 # Using spring-ai-starter-mcp-server-streamable-webmvc
spring:
 ai:
 mcp:
 server:
 protocol: STREAMABLE
 name: streamable-mcp-server
 version: 1.0.0
 type: SYNC
 instructions: "This streamable server provides real-time notifications"
 resource-change-notification: true
 tool-change-notification: true
 prompt-change-notification: true
 streamable-http:
 mcp-endpoint: /api/mcp
 keep-alive-interval: 30s 

 Creating a Spring Boot Application with MCP Server 

 @Service
public class WeatherService {

 @Tool(description = "Get weather information by city name")
 public String getWeather(String cityName) {
 // Implementation
 }
}

@SpringBootApplication
public class McpServerApplication {

 private static final Logger logger = LoggerFactory.getLogger(McpServerApplication.class);

 public static void main(String[] args) {
 SpringApplication.run(McpServerApplication.class, args);
 }

 @Bean
 public ToolCallbackProvider weatherTools(WeatherService weatherService) {
 return MethodToolCallbackProvider.builder().toolObjects(weatherService).build();
 }
} 

 The auto-configuration will automatically register the tool callbacks as MCP tools.
You can have multiple beans producing ToolCallbacks, and the auto-configuration will merge them. 

 STDIO and SSE MCP Servers 
 Stateless Streamable-HTTP MCP Servers 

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