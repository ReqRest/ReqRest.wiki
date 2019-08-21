# Walkthrough - Wrapping a RESTful API

This guide is going to walk you through the creation of a very simple REST API wrapper using
ReqRest. To be specific, we are going to build an API Client for the `TodoItem` resource of the
[JSON Placeholder API](https://jsonplaceholder.typicode.com), i.e. the
[/todos](https://jsonplaceholder.typicode.com/todos) and 
[/todos/{id}](https://jsonplaceholder.typicode.com/todos/1) interfaces.


## Setting Up the Project

Create a new C# project and install the two packages listed below:

```sh
dotnet new console
dotnet add package ReqRest.Client
dotnet add package ReqRest.Serializers.NewtonsoftJson
```

In this walkthrough, we will deal with the `TodoItem` resource which looks like this:

```json
{
    "userId": 1,
    "id": 123,
    "title": "A todo item",
    "completed": true
}
```

This means that we should create an appropriate DTO class in C# so that we can later on use it in
the code.

```csharp
public class TodoItem
{

    [JsonProperty("userId")]
    public int? UserId { get; set; }

    [JsonProperty("id")]
    public int? Id { get; set; }

    [JsonProperty("title")]
    public string Title { get; set; }

    [JsonProperty("completed")]
    public bool? Completed { get; set; }

}
```

Once this is done, we have everything that's required for building an API Client using ReqRest!


## Creating the API Client

The first step of creating an API client with ReqRest is always the client class itself.
This always starts similarly: Create a class named after your API (e.g. `TwitterClient` or
`FacebookClient`) and inherit from the `RestClient` class.

```csharp
using ReqRest.Client;

public class JsonPlaceholderClient : RestClient
{
    
    private static readonly RestClientConfiguration DefaultConfig = new RestClientConfiguration()
    {
        BaseUrl = new Uri("https://jsonplaceholder.typicode.com/"),
    };
    
    public JsonPlaceholderClient(RestClientConfiguration configuration = null)
        : base(configuration ?? DefaultConfig) { }

}
```

This is very simple. The only task is to pass a `RestClientConfiguration` instance to the base
class, so that ReqRest knows which URL to use for requests.

## Creating the `/todo` API Interface

At this point, we can create a new client, but it is still lacking any functionality:

```csharp
// What we have:
var client = new JsonPlaceholderClient();

// What we want:
client.Todos().Get()...
```

In general, we must now tell ReqRest that the REST API has an interface called `/todos` which
supports the `GET` method that, when successful, returns a list of `TodoItem`s.
Luckily, defining such an interface is straightforward and can be done with a single class: 

```csharp
using ReqRest.Client;

public class TodosInterface : RestInterface
{

    public TodosInterface(RestClient RestClient) 
        : base(RestClient) { }

    // The baseUrl parameter comes from the RestClient specified in the constructor.
    // This means that it is https://jsonplaceholder.typicode.com in this example.
    protected override UrlBuilder BuildUrl(UrlBuilder baseUrl) =>
        baseUrl / "todos";

    // TODO: The Get() method.

}
```

Every API interface that you want to map to C# using ReqRest starts like the code above.
You create a new class, inherit from `RestInterface` and override the `BuildUrl` method so that
it returns the final URL that should be called.
In this example, the final URL is `https://jsonplaceholder.typicode.com/todos`.

_**Note:** The `/` operator is syntactic sugar for joining the two URL parts. An alternative is the
`UrlBuilder.AppendPath(string)` method._

What's missing right now is the `Get()` method. We can now add it to the `TodosInterface` class:

```csharp
using ReqRest.Client;
using ReqRest.Serializers.NewtonsoftJson;

public class TodosInterface : RestInterface
{

    public TodosInterface(RestClient RestClient) 
        : base(RestClient) { }

    protected override UrlBuilder BuildUrl(UrlBuilder baseUrl) =>
        baseUrl / "todos";

    // New:
    public ApiRequest<IList<TodoItem>> Get() =>
        BuildRequest()
            .Get() // Optional. GET is the default method.
            .Receive<IList<TodoItem>>().AsJson(forStatusCodes: 200);

}
```

Defining a possible request also has the same schema all the time:
You create a new method which returns an `ApiRequest<...>` and then call `BuildRequest` which
returns a new `ApiRequest` instance from which you can start building all the required properties
that are required for receiving a valid response from the API.

This is the part where ReqRest's beauty comes into play. As you can see from the code above,
ReqRest allows you to explicitly declare what the API returns for which status code.
When the returned `ApiRequest` is then executed by the user, ReqRest will be able to automatically
serialize the correct type based on the response's status code. You won't have to do any manual
status code checking anymore! 

There is one more thing to do now: We have to extend our `JsonPlaceholderClient` with the new
interface:

```csharp
using ReqRest.Client;

public class JsonPlaceholderClient : RestClient
{
    
    private static readonly RestClientConfiguration DefaultConfig = new RestClientConfiguration()
    {
        BaseUrl = new Uri("https://jsonplaceholder.typicode.com/"),
    };
    
    public JsonPlaceholderClient(RestClientConfiguration configuration = null)
        : base(configuration ?? DefaultConfig) { }

    // New:
    public TodosInterface Todos() =>
        new TodosInterface();

}
```

Congratulations! You have just created your first API client using ReqRest! Go ahead and try it out:

```csharp
var client = new JsonPlaceholderClient();
var todosResource = await client.Todos().Get().FetchResourceAsync();

todosResource.Match(
    todoItems => Console.WriteLine($"There are {todoItems.Count} todo items!"),
    ()        => Console.WriteLine($"Received a status code other than 200...")
);
```

## Creating the `/todo/{id}` API Interface

```csharp
public class TodoInterface : RestInterface
{

    private readonly int _id;

    public TodoInterface(RestClient RestClient, int id)
        : base(RestClient)
    {
        _id = id;
    }

    // Final URL example:
    // https://jsonplaceholder.typicode.com/todos/123
    protected override UrlBuilder BuildUrl(UrlBuilder baseUrl) =>
        baseUrl / "todos" / $"{_id}";

    public ApiRequest<TodoItem> Get() => 
        BuildRequest()
            .Get()
            .Receive<TodoItem>().AsJson(200);

}
```

```csharp
public class JsonPlaceholderClient : RestClient
{

    private static readonly RestClientConfiguration DefaultConfig = new RestClientConfiguration
    {
        BaseUrl = new Uri("https://jsonplaceholder.typicode.com"),
    };


    public JsonPlaceholderClient()
        : base(DefaultConfig) { }

    public TodosInterface Todos() =>
        new TodosInterface(this);
    
    // New:
    public TodosInterface Todos(int id) =>
        new TodoInterface(this, id);

}
```