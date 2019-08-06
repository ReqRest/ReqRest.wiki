# Walkthrough - Wrapping a REST API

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
    public string? Title { get; set; }

    [JsonProperty("completed")]
    public bool? Completed { get; set; }

}
```

Once this is done, we have everything that's required for building an API Client using ReqRest!


## Creating the API Client

```csharp
var client = new JsonPlaceholderClient();

// GET /todos
var allItems = await client.Todos().Get().FetchResourceAsync();

// POST /todos
var postData = new TodoItem() 
{
    UserId = 1,
    Id = 123,
    Title = "Try out this guide!",
    Completed = false,
};
var postResponse = await client.Todos().Post(postData).FetchResponseAsync();


// GET /todos/123
var singleItem = await client.Todos(123).Get().FetchResourceAsync();

// DELETE /todos/123
var deleteResponse = await client.Todos(123).Delete().FetchResponseAsync();
```

```csharp
public class JsonPlaceholderClient : ApiClient
{

    private static readonly ApiClientConfiguration DefaultConfig = new ApiClientConfiguration
    {
        BaseUrl = new Uri("https://jsonplaceholder.typicode.com"),
    };


    public JsonPlaceholderClient()
        : base(DefaultConfig) { }

    // TODO:
    // We are currently lacking the Todos() and Todos(id) methods...

}
```


## Creating the `/todo` API Interface

```csharp
public class TodosInterface : ApiInterface
{

    public TodosInterface(ApiClient apiClient) 
            : base(apiClient) { }

    // baseUrl comes from the ApiClient specified in the constructor.
    // This means that it is https://jsonplaceholder.typicode.com in this example.
    protected override UrlBuilder BuildUrl(UrlBuilder baseUrl) =>
        baseUrl / "todos";

    public ApiRequest<IEnumerable<TodoItem>> Get() =>
        BuildRequest()
            .Get() // Optional. GET is the default method.
            .Receive<IEnumerable<TodoItem>>().AsJson(forStatusCodes: 200)

}
```

```csharp
public class JsonPlaceholderClient : ApiClient
{

    private static readonly ApiClientConfiguration DefaultConfig = new ApiClientConfiguration
    {
        BaseUrl = new Uri("https://jsonplaceholder.typicode.com"),
    };


    public JsonPlaceholderClient()
        : base(DefaultConfig) { }

    // New:
    public TodosInterface Todos() =>
        new TodosInterface();

}
```


## Creating the `/todo/{id}` API Interface

```csharp
public class TodoInterface : ApiInterface
{

    private readonly int _id;

    public TodoInterface(ApiClient apiClient, int id)
        : base(apiClient)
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
public class JsonPlaceholderClient : ApiClient
{

    private static readonly ApiClientConfiguration DefaultConfig = new ApiClientConfiguration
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