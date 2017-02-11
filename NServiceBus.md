_Extracts from the makers of "NServiceBus" Particular_

NServiceBus is a messaging and workflow framework that helps create distributed systems that are scalable, reliable and easy to modify. It supports various messaging patterns, handles long-running business processes in the form of sagas and provides abstraction over multiple queuing technologies. While most queuing technologies try to make guarantees regarding 'at least once' or even 'exactly once' delivery, they often fall short of this promise. NServiceBus contains mechanisms to automatically solve intermittent delivery problems by retrying messages and falling back to an error queue where they can be exposed by the rest of the Platform for human intervention (ServiceControl, ServicePulse). Moreover, NServiceBus is thoroughly extensible and can be tailored for many requirements. It is compatible with several technologies and many elements of the system can be replaced with custom implementation

## Events and Commands

Events are Published using "context.Publish(message)"
Commands are Sent using "context.Send(message)"

## Project structure

* The solution contains four projects based on .NET 4.6.1 as the target framework.
* A Console Application named Client (endpoint)
* A Console Application named Server (endpoint)
* A Console Application named Subscriber (endpoint)
* A Class Library named Shared

Install the NServiceBus NuGet package into all projects. Do this using the NuGet Package manager or running the following Package Manager commands in the Package Manager Console in Visual Studio. Install-Package NServiceBus Each of the __console applications__ is configured to be messaging endpoints, meaning they are able to send and receive NServiceBus messages. Commonly they will be referred to simply as endpoints. The client endpoint's job will be to send PlaceOrder commands to the server. The server endpoint will process the PlaceOrder commands, and then publish an OrderPlaced event to any interested subscribers. The subscriber endpoint will subscribe to OrderPlaced events published from the server, and process those events when they arrive.

## The Shared Project

The shared project is referenced by all of the endpoints and serve as a central location to store message definition classes and common pieces of configuration.

## Messages

The client will send a __PlaceOrder__ command to the server, and in response, the server will publish an __OrderPlaced__ event. There is a difference between commands and events. A command is a request to perform a task, which is sent to one specific location. In contrast, an event is an announcement that something has happened, which is published from one location and can be consumed by multiple subscribers.

## The Client

The Client application will send messages to an NServiceBus called NsbServer. The client is configured as an endpoint.

## The Server

Like the client, the Server application needs to be configured as an NServiceBus endpoint.

## The first server Handler

The class __PlaceOrderHandler__ on the server is the first message handler that processes the PlaceOrder command being sent by the Client. A handler is where a message is processed; very often this will involve saving information from the message into a database, calling a web service, or some other business function. In this example, the message is logged, so the fact the message was received will be visible in the Console window. Next, the handler publishes a new OrderPlaced event. The handler class is automatically discovered by NServiceBus because it implements the IHandleMessages T interface. The dependency injection system (which supports constructor or property injection) injects the IMessageHandlerContext instance into the handler to access messaging operations. When a PlaceOrder command is received, NServiceBus will create a new instance of the PlaceOrderHandler class and invoke the Handle method.

## The Subscriber

Like the client and the server, the Subscriber application also needs to be configured as an NServiceBus endpoint. Note a message handler for the OrderPlaced event has the same syntax whether handling a command or an event. The handler only logs the fact that the message was received. In a real system, a subscriber to OrderPlaced could charge a credit card for the order, start to prepare the order for shipment, or even update information in a customer loyalty database to track when the customer is eligible for different purchase-driven incentives. In fact, all of those activities could be handled by different subscribers to the same event. The fact that these disparate tasks can be accomplished in completely separate message handlers instead of one monolithic process is one of the many strengths of the Publish/Subscribe messaging pattern. Each subscriber is focused on one task, and any failure in one doesn't affect the others. The subscriber needs to inform the publisher that it wants to receive OrderPlaced events when they are published. To do that, subscriptions need to be configured in XML.

## Unit Testing NServiceBus

Unit tests of the various NServiceBus components with Arrange-Act-Assert (AAA) style tests useing NUnit, and the testable helper implementations from the NServiceBus.Testing package. Install Nunit 3.6 and the NUnit3TestAdapter. Install the NServiceBus.Test components. 
