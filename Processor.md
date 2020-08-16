# Processor

In **alias** protocol (and **ALIAS-js** application), a **Processor** is a JavaScript module which describes the model of the
data of a given data provider. There is one **Processor** per each data provider. A **Processor** is hot-loaded by an
**Authorization server** when the data is transferred to a client.

This page describes how you to create and use a **Processor**.

## How to create a new Processor

Let's say, we want to create a *Processor* for the data coming from a certain service by Google.  
**Step 0**: Clone the **ALIAS-js** repository.  
**Step 1**: Get a data dump from this Google service to test your model.  
**Step 2**: Go to the `processor/providers/` folder on your **ALIAS-js** repository.  
**Step 3**: Set the scope's provider to `google`.  
**Step 4**: In the `processor/providers/` folder, create a file named `google.js`.  
**Step 5**: Edit the `google.js` file and add the following lines:  

```javascript
// Instantiate a new processor
const proc = new Processor({
    // ... for the service Google
    name: "Google",

    // ... with this URL
    url: "https://myaccount.google.com/",
});

module.exports = proc;
```
You now have created a **Processor** for the data coming from the Google service.  

## How to register a new resource path

The next step after creating a new **Processor** is to register a new resource
path. A resource path is the second part of a [scope](https://github.com/karensawrey/alias-js/wiki/Scopes), which specifies a subset of
the data supplied by a provider.

Let's use the Google Search data as an example.
This data is stored in the file `Takeout/My Activity/Search/MyActivity.json` as an array of JSON objects that describe searches performed by the user.   
The contents of the file look like this:

```json
[
  {
    "header": "Search",
    "title": "Searched for foobar",
    "time": "2019-07-09T19:36:48.230Z",
    "products": ["Search"]
  },
  ...
]
```

To manage this array of JSON objects, we first need to set a resource path for Google
Search. Let's set `my_activity.search` as a resource path.

Next, we need to create a new handler which will be called when a Client is
requesting the access to Google Search data. This handler:
- fetched the data from the original files (provided by Google)  
- filters the data according to the client's predicates and fields  
- returns the filtered values.

The following code is an example of how the handler works on Google Search data:

```javascript
proc.path("my_activity.search")
    // Set an human description for this resource path
    .desc("Google Search Data")

    // Declare an handler for this resource path
    .handler(ctx => {
        // Open the MyActivity.json
        ctx.open("Takeout/My Activity/Search/MyActivity.json", (path, reader) => {
            // If reader is null, file was not found
            if (!reader) {
                return;
            }

            // ... else, reader is a stream reader of the data of the file. For
            // this file, the data is a JSON object and can be deserialized with
            // the helper method ".json()" which will return the JSON value
            // stored in the file.
            const searches = reader.json();

            // We need to filter this data. The helper method "ctx.filter(array)"
            // takes as input the an array of data to filter, and returns the
            // data matching the scope given by the client.
            const filteredSearches = ctx.filter(searches);

            // Now the data is filtered, we need to write it in the archive
            // which will be sent to the client. To do so, use the method
            // "ctx.write(path, value)". Because "value" is an object, it will
            // be automatically serialized into JSON.
            ctx.write(path, filteredSearches);

            // And that's it!
        })
    })
```

### Data model description

The data model of a given resource path can be described with the help of `.model()` method.
The description follows the [Swagger API specification][swagger].

```javascript
proc.path("my_activity.search")
    .desc("Google Search Data")
    .handler(ctx => {
        ctx.open("Takeout/My Activity/Search/MyActivity.json", (path, reader) => {
            if (!reader) { return; }
            ctx.write(path, ctx.filter(reader.json()));
        })
    })
    .model("Takeout/My Activity/Search/MyActivity.json", {

    })

```

### How to write additional files

It is possible to create an index of data references for additional files present in the
archive. For example, Google Assistant stores every interaction with the user and the audio recordings of the user's voice
in .MP3 files.

So a handler for the Google Assistant's data (with resource path `my_activity.assistant`) would look like this:  

```javascript
proc.path("my_activity.assistant")
    .desc("Google Assistant data")
    .handler(ctx => {
        ctx.open("Takeout/My Activity/Assistant/MyActivity.json", (path, reader) => {
            if (!reader) {
                return;
            }

            const index = ctx.filter(reader.json());
            ctx.write(path, index);

            // Iterate over every filtered interactions
            for (const i of index) {
                // Iterate over every audo recordings linked with the interaction i
                for (const af of i.audoFiles || []) {
                    // Copy the audio recordings to the client
                    ctx.copy("Takeout/My Activity/Assitant/" + af);
                }
            }
        }
    })
```


<!--- 
stray data

Alias is agnostic of the resource models. An "Alias processor" is a software
aware of the model of a set of resources and when run, generates a mapping from
each resource to its scope. This mapping is stored in an index and is read by
the resource server when handling a resource access request.

A Alias processor is packaged in a (Docker) container, spawned on demand when a
new set of resources is created/modified.
--->

[repo]: https://github.com/progressive-identity/proposal-2
[swagger]: https://swagger.io/