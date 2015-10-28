<a name="top" />

* <a href="#requestCreate">User Setup Request Create</a>
* <a href="#requestRead">User Setup Request Read</a>
* <a href="#requestUpdate">User Setup Request Update</a>
* <a href="#requestDelete">User Setup Request Delete</a>

# <a name="requestCreate">User Setup Request Create</a>

## What does it do?
Creates a user setup request with detail on how the user plan to use the privileges (i.e. project name, project objectives, deployment time frame). The content will be reviewed by the system provider who will determine whether the request should be granted. If granted, the user will have to privilege to create groups (i.e. class) along with users associated with the groups.

## URI
    user_setup_request/create

## Access Rules
Any existing user may create the request.

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) uuid = The request UUID to be used as the identifier.
* (r) email_address = The requester's email address for receiving email notifications.
* (r) content = A JSON object that contains the description of how the user plans to use this privilege. The system expects a "content" element which is a JSON array. Here is an example:
```
     {
        "content" : [
          "Project Name":"Computer Science P1", 
          "Objectives":"To use the tools to teach concepts in my computer science class. Students will be creating their own data collection campaigns, collect data, and analyze their own data.", 
          "Number of participants":"Around 30-40 students", 
          "Deployment":"I plan to use this between Aug 2015 - Dect 2015."
        ]
    }
```

## Example POST
    POST /app/user_setup_request/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &client=ohmage-js
      &uuid=925fa340-5e72-0133-4dcb-28d244c2ca8e
      &email_address=notifyEmail@gmail.com
      &content='{"content":["Project Name":"Computer Science P1", "Objectives":"To use the tools to teach concepts in my computer science class. Students will be creating their own data collection campaigns, collect data, and analyze their own data.", "Number of participants":"Around 30-40 students", "Deployment":"I plan to use this between Aug 2015 - Dect 2015."]}




## cURL Example
    curl -v -F 'auth_token=6b732614-a81f-426d-aef5-cb65495635cf' -F 'client=curl' -F 'uuid=925fa340-5e72-0133-4dcb-28d244c2ca8e' -F 'email_address=notifyEmail@gmail.com' -F 'content={"content":["Project Name":"Computer Science P1", "Objectives":"To use the tools to teach concepts in my computer science class. Students will be creating their own data collection campaigns, collect data, and analyze their own data.", "Number of participants":"Around 30-40 students", "Deployment":"I plan to use this between Aug 2015 - Dect 2015."]}' https://localhost:8080/app/user_setup_request/create

## Output Format

### Success
    {
        "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">↑ Back to Top</a>

# <a name="requestRead">User Setup Request Read</a>

## What does it do?
Returns user setup request information for one or many classes, depending on the specified parameters.

## URI
    user_setup_request/read

## Access Rules
Admins can read all user setup request information in the system. The request owners can read their requests. 

## Input Parameters
* (r) auth_token = The authentication token. May also be set using the Set-Cookie header.
* (r) client = A string representing the client.
* (r) request_uuid_list = A comma-separated list of class URNs.
* (o) user_list = A comma-separated list of users to search for the requests.
* (o) email_address_search = A set of search tokens to be used for searching the email addresses. 
* (o) content_search = A set of search tokens to be used for searching the request content. 
* (o) status = User setup request with a specific status (i.e. PENDING/APPROVED/REJECTED).
* (o) start_date = The start date of the searching period
* (o) end_date = The end date of the searching period


## Example POST
    POST /app/class/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &class_urn=urn:class:los_angeles
      &client=ohmage-MWoC

## cURL Example
    curl -v -d "auth_token=6b732614-a81f-426d-aef5-cb65495635cf&class_urn=urn:class:ptsd_group_1&client=curl" https://localhost:8080/app/class/read

## Output Format

### Success
    {
        "result":"success",
        "data": {
            "urn:class:user:is:privileged" : {
            "name" : "AndWellness",
            "description" : "Ohmage, formerly known as AndWellness and intermittently known as Mobilize and incorrectly pronounced as homage.",
            "role" : "privileged",
            "users" : {
                "joe.shmoe" : "privileged",
                "other.guy" : "restricted",
                 "some.one" : "restricted",
                 ...
             }
         },
         "urn:class:user:is:restricted" : {
             "name" : "Other",
             "description" : "",
             "role" : "restricted",
             "users" : {
                 "this.guy" : "",
                 "joe.shmoe" : "",
                 ...
             }
         }
     }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">↑ Back to Top</a>
