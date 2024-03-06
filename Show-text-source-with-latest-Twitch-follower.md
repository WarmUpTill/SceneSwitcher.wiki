This example will provide you with macros which set the text displayed by a text source to the most recent Twitch follower name and show this source for 5 seconds. 

![grafik](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/a8cf4415-76c3-483d-a481-ff873a4033de)

![grafik](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/7330de90-c158-45cf-9bbd-23ef2352f777)

## Explanations

### How can Queues be created:

Creating them is quite simple.
First create a Queue action or condition and select "add new queue":

![CreateQueue](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/aa0d1b52-725a-4654-a786-0ef0f2e8f0d3)

### Why is a queue needed:

Assume you have configured a macro which shows the user name of new follower you received on Twitch in text source, which looks similar to this macro:

![1709760571542](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/bdea8381-a912-40f7-bc72-e2573f4e1b17)


This first grabs the Twitch follower user name and puts into the variable "Follower", then modifies the text source settings using this new variable, then shows the source for 5 seconds, and finally hides it again.

This example macro has the problem that no other macro will be run while those "long" waits are performed.

You might think that you can simply enable the option to "Run the macro in parallel to other macros", but this will only help in certain cases.
It works fine, when you only receive a single follower at most every five seconds.
You will run into issues, however, if you receive multiple followers within one 5 second span.

Here the first follower triggers the macro to be run and while it is running the second follower event is received.
As the macro is already running the actions will not be executed.

### How to resolve the issue using queues:

To resolve this problem you can instead add those actions to a queue and slightly rework the macro / split it into two macros.

First the macro which does the bulk of the "work".
Meaning it modifies the text source's settings and shows it for the specified amount of time:

![309479013-a8cf4415-76c3-483d-a481-ff873a4033de](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/05a9a52e-651b-4449-91f6-dbcc6ea2a7dd)

(Note that it does not have any conditions - it will be used to as the collection of actions to add to the queue)

Second a macro which grabs the Twitch follower name and assigns it to the "Follower" variable and then add the previously created macro to the queue.

![309478832-7330de90-c158-45cf-9bbd-23ef2352f777](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/1a32c718-aa03-45fe-af62-21c608676926)

(The variable will be resolved when the action is added to the queue - unless configured differently in the queue settings)

## Import the example

If you want to [import ](https://github.com/WarmUpTill/SceneSwitcher/wiki/Exporting-and-importing-individual-macros)the example you can use this code to do so:
Code:

```
AAAQ9Xic7VdZb+M2EP4rqtCHPeLUcrzZRd62qbdrIGkMO8n2QBDQEi0RoUiVpJykhv97Z3jI8jpOoz4UWKAPQcSZ+WaGc9KruCSpkjo++WMVC1LS+CSeFfI+WkjO5T1VEeFUmfggrkitgbsgXFM8KcI55Q1BitOCiBwkjKrhrO9YNXqg6YWYGQIKglyuZF01p0ymdzNqDBM5uLCKFc2ZNlQ1AgXR01r8WBsjRVANtAk6s0MFS6bWZ2Te8qtgecHhz4wXp1JkzDAp9CUgGgkV9F/SB/AzBnvhult0axM4tdjlXTkacNMtI84jL7SxHxFFI3T7cAvxCR16DmI9PozXBy5rH1NkNTKzijMDwZtIbc82pxXm9mi4PvCfw+Ph+sbjR6DN6dgPHQ6OG2wfkSFFn6W5o4+6VREQAEcE9E0TpzbJyDzndPI1eRMBdyZpOKyAxzmpNM0aQww+Yy1rlWK8qSBzjlxfdo4OpWQeK/jfPwhVjRGNXv380/jtawygsxGfDALGl2EoqpWzAxYyqlPFKiceI5aJqjbn1BQysxa2FDRQgyn8Gm7zavMnasI95Jrw2roIHXSnofVUZArqWzD6fvXJ9+L6O9BnaFldE7V1RZY9xCe9xMcG9eumqdwVmICUcZLSc5k5TIt2oTJsuT4mel+8Uyro7ZJpNmdQKo9PRB4lZpRTH9jg3tHa88bg+RN85/7l1lXwP0jvz9pzrt4TZnbdy2pFguGli3fz8e4QDHpv1li4oAB9WFKlLSRZbxQMntLQf4kGdKy5Z5vzrUQ9wf6nzdCw3Yre+w47w7kgbPmG7aH/Xxzf9OJIPmym/1Ey6LQ5Bu+H/+3m2NtG5p6ZtICIcZmz1E0/380wDtmCUTdOWUlvQaM2isBsdKOdogn9L3t+3fIQAthHgLyjuAi+EFVeVZeMc8wkdIDA2mt66R7YNSwNYIOSSoI/ekqBmjX7pYfLgBlO7Tf2u1GUlJeeNMLpHjkBG3v64FkrP0TaPWkY4aEhZOUjitcC12DVaU2wQ+OgCVrWdFVEDM2legz+47rylwXv1y9b+0uimLW4MwgD5xenMqzMeMMZeNZYQAJZFlk6n9NIN+PRxjBsYziJurxuJbuVy+QYayMvqTDjsHx1PZ8ZBRPJD65+m8T+cpPWhm9CsGWwDA7fhJCeE6jRsZ/DCyayKVKfC3IYoO0oIxAshhluZIQUa6PCVb/N88QI+qNoUivFguUdk1sSU4weKgWF4t45r6IkehsNojfRUfQ6+iEa4vzT9LTWRpYTJctqM9ntcyrQ4o+gIheRbTL0MaTvxGkYW2H0upA8aw18tsOIez3qmgCu2+vZmlkyJQVm7Xq7Xq5mo+lkevFpfDaK92/VzWsS+23nJZa0FilWK7irbuGrvYvHInNZ9VMk2cyQZx4Cf9a0fqLo7Sze+4uteSwdePymLZxM5MhPbfWbTd9s/TY8l3CpXzFEZOkB/jW5IDU3Te+0ngUW8lsnyKnNWzczDtPNzheWmcK2ZhcURtteqhNqSjJW606QzxTfH50gv0tZdgLAeMhhYd12C3ZAdQt3a3q/HNSa5P8Eumkt3zg5HMC7vjenhiS9ZNjL380X7xfDDyRe/w3tmsid
```