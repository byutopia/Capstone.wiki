## Introduction
Within cities, the possibility of multiple public service departments accessing the console is a likely scenario. With that in mind, it's important that each department have access to their resources in a secure way, without interference from malicious sources or other departments that simply shouldn't have access. The solution to this problem is role-based access on the site by user account, that allows the employee to only receive privileges to view and edit their department's devices on the console. 

## Technologies
To accomplish this task, Smart City Console has made use of Flask session variables. From Flask's site:
```

>There is also a second object called session which allows you to store information specific to a user from one request to >the next. This is implemented on top of cookies for you and signs the cookies cryptographically. What this means is that >the user could look at the contents of your cookie but not modify it, unless they know the secret key used for signing.

```

## Implementation

## Examples