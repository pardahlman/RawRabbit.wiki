## Introduction to MessageContext
All message handlers in `RawRabbit` have two arguments. The first argument is the message, easy-piecy. The second argument is the _message context_. A message context is a class that implements `IMessageContext`. The only required property of a message context is the `GlobalRequestId`. This entire context can be forwarded from within a message handler if the requests are part of the same logical unit. This way contextual metadata about the request can reach underlying services. To forward a message, just pass it as an optional parameter the `PublishAsync` or `RequestAsync` cals

```csharp
firstResponder.RespondAsync<FirstRequest, FirstResponse>(async (req, c) =>
{
   //forward global id here.
   await firstResponder.PublishAsync(new BasicMessage(), c.GlobalRequestId);
   return new FirstResponse();
});
```

When is this useful? Authorization is a perfect example; a user requests data from a ui. The user is authenticated and has a set of claims that allows the user to do access some (but not all!) data. The request arrives at the backend of the ui. The endpoint knows what claims the user has, but the data is fetched from multiple underlying services communicate with over RabbitMq. Things like authentication and authorization doesn't have anything to do with the _request_ itself, but it is something that the services needs to know of for filtering data. In this scenario, a custom context can be useful.

