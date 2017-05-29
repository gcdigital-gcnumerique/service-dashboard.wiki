> // SPEC: Bar Volume chart

> // For Volumes by Department, Services, or Specific Service

> [
>     {
>         "name": <String>, // See Note 1
>         "volumes": [
>             { "name":"online",    "applications": <int>, "outputs": <int> },
>             { "name":"telephone", "applications": <int>, "outputs": <int> },
>             { "name":"inPerson",  "applications": <int>, "outputs": <int> },
>             { "name":"mail",      "applications": <int>, "outputs": <int> }
>         ]
>     }
> ]

> // For Completion Rate
> [
>     {
>         "name": <String>, // See Note 2
>         "completion": <float>
>     }
> ]

> // For eEnabled Service Progress
> [
>     {   "name": <String>,                    // See Note 3
>         "serviceStage": [ { "name": <String>, "eEnabled": <bool> } ]
>     }
> ]

> NOTE 1: If Department or Service, then the value is the department or service name. If specific service, value is either 'Applications' or 'Outputs'
> NOTE 2: If Department or Service, then value is the department or service name, if it is for a specific service, then it is the specific service name.
> NOTE 3: Order Matters, Name is the text associated with the specific step.