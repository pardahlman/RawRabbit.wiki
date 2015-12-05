The core mission for `RawRabbit` is to provide a solid foundation enabling simple Request/Reply and Publish/Subscribe operations. However, sometimes this is not enough and you'd like a way to do more specialized tasks. Below is an introduction how you can extend the `RawRabbit` client with just about anything you'd like.

### The ExtendableBusClient
The `ExtendableBusClient` is found in [`RawRabbit.Extensions`](https://www.nuget.org/packages/RawRabbit.Exntensions) NuGet pacakge. It is an super class of the normal bus client, that exposes the method `GetService<TService>` (which is just a wrapper around [`Microsoft.Extensions.DependencyInjection`](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection.Abstractions/)). This method allows you to resolve the registered services that `RawRabbit` uses. This way, if you for example has a custom `IContextProvider` that you need to get a hold of, it's just a call away.

Below is a small boiler plait for an extension

```csharp
public static class RawRabbitExtensionExample
{
	public static void PerformOperation<TMessageContext>(this IBusClient<TMessageContext> client)
		where TMessageContext : IMessageContext
	{
		var extended = (client as ExtendableBusClient<TMessageContext>);
		if (extended == null)
		{
			throw new InvalidOperationException("Bus client does not support extensions. Make sure that the client is of type ExtendableBusClient.");
		}
		var channel = extended.GetService<IChannelFactory>().CreateChannel();
		// resolve stuff, make calls...
	}
}
```