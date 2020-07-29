In the **alias** protocol, a scope is a string representing the scope of resources a Client has an access to.  
Scopes are presented when a Client asks for authorization to access certain resources.

## Scope structure

A typical scope structure looks like this:

    provider.path.to.resource[filter_1,filter_2,...].{field_a,field_b,...}

A scope points to:

- `provider` — resources provided by the provider
- `path.to.resource` — parent path for the resources
- `filter_1`, `filter_2`, etc. — filter conditions (need to be `true` or will be filtered out)
- `field_a`, `field_b` — fields of the scope that may be read and/or written to

For instance, let's take a scope `google.photos.*` that points to all Google Photos with all of its
fields. 
In this case, `google.photos[date>2018,date<2019].{long,lat}` points to the
geo-location data (fields `long` and `lat` that correspond to longtitude and latitude respectively)  
of all Google Photos taken in 2018.

### Special use cases   
Here are some special scope constructions to meet specific requirements.

#### Scope without filers
```
    // special case: no filters
    provider.path.to.resource.{field_a,field_b,...}
```
#### All fields are required in a scope  
```
    // special case: all fields required
    provider.path.to.resource[filter_1,filter_2,...].*
```

#### Scope with no filters + all fields are required  
```
    // special case: no filters and all fields required
    provider.path.to.resource.*
```
