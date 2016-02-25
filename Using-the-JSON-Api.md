## Installation

The nuget package is the original master [NJsonApi package](https://github.com/jacek-gorgon/NJsonApi), it is not .NET Core compliant. You will need to clone **this** master branch and build the library yourself. The only library you need is NJsonApi.dll, the test project and HelloWorld website is not required.

## Configuration

_Pre-requisite: An ASP.NET Core MVC website with a controller and model._

First you will need to create an `NJsonApi.Configuration` and to do that we use a `NJsonApi.ConfigurationBuilder`. This is all performed inside your Startup.cs as configuration happens once at application start. As a user of NJsonApi, all of your work is done in configuration.

JSON Api deals with **resources** as the entity that you request from a URI. A resource is analogous to an MVC model.

1. Add a reference to the NJsonApi library.
1. Create a new static class in your MVC website called `NJsonApiConfiguration`. The name is not important, this is where we will put the NJsonApi configuration.
1. In your `NJsonApiConfiguration` class, create a static method called `BuildConfiguration()`
1. For each of the resources
1. In `BuildConfiguration`, create a new variable of type `NJsonApi.ConfigurationBuilder()`. This variable is what we'll use to tell NJsonApi what models are going to be resources.

    So far, you have the following:
    ```cs
    public static class NJsonApiConfiguration
    {
        public static Configuration BuildConfiguration()
        {
            var configBuilder = new ConfigurationBuilder();
        }
    }
    ```

1. For each model you want to be a resource, add the following:

   ```cs
            configBuilder
                .Resource<Article>()
                .WithAllProperties()
                .WithLinkTemplate("articles/{id}");
   ```

    * `Article` is our model that will hold our data
    * `.Resource<Article>` tells NJsonApi that you want `Article` to be considered a resource
    * `WithAllProperties()` tells NJsonApi that when it serialises `Article`, it is to serialise everything.
    * `WithLinkTemplate()` tells NJsonApi that when it builds the _self_ links that this is the format to follow.
    * `{id}` is the property of `Article` that NJsonApi will use to uniquely identify the resource.

1. Once all of your models have been configured as resources, build the configuration.

    ```cs
            var nJsonApiConfig = configBuilder.Build();
            return nJsonApiConfig;
    ```

1. Inside Startup.cs `Services(IServiceCollection services)`, you build your configuration and apply the services to it.

    ```cs
    var nJsonApiConfig = NJsonApiConfiguration.BuildConfiguration();
    nJsonApiConfig.Apply(services);
    ```

1. Make sure that the `Configure(...)` method has a call to `app.UseMvc()`.

And that's it!

## Calling the NJsonApi

_Pre-requisite: You will need a REST client. For example the Chrome plugin [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=en)_

In this example, we will run the `NJsonApi.HelloWorld` site included. The HelloWorld website produces output inline with the [examples that JSONApi uses](http://jsonapi.org/). There are articles an author and comments.

1. In Visual Studio, set your website to run under "web". This will host your site in DNX.
1. Run your site <kbd>F5</kbd>.
1. A console application will open, by default it runs on `http://localhost:5000`.
1. Set the URI of the request to `http://localhost:5000/articles`
1. Set the method to GET
1. Set a header of `Content-Type` to `application/vnd.api+json`
1. Send the request and you should receive back a list of articles.