### Note: Information on this page is captured from the Udacity course.

## POSTing a Session
To authenticate Udacity API requests, you need to get a session ID. This is accomplished by using Udacity’s session method:

**Method:** https://www.udacity.com/api/session

**Method Type:** POST

**Required Parameters:**

        udacity - (Dictionary) a dictionary containing a username/password pair used for authentication

        username - (String) the username (email) for a Udacity student

        password - (String) the password for a Udacity student

**Example Request:**
``` Swift
let request = NSMutableURLRequest(URL: NSURL(string: "https://www.udacity.com/api/session")!)
request.HTTPMethod = "POST"
request.addValue("application/json", forHTTPHeaderField: "Accept")
request.addValue("application/json", forHTTPHeaderField: "Content-Type")
request.HTTPBody = "{\"udacity\": {\"username\": \"account@domain.com\", \"password\": \"********\"}}".dataUsingEncoding(NSUTF8StringEncoding)
let session = NSURLSession.sharedSession()
let task = session.dataTaskWithRequest(request) { data, response, error in
  if error != nil { // Handle error...
      return
  }
  let newData = data.subdataWithRange(NSMakeRange(5, data.length - 5)) /* subset response data! */
  print(NSString(data: newData!, encoding: NSUTF8StringEncoding))
}
task.resume()
```
**Sample Response:**
FOR ALL RESPONSES FROM THE UDACITY API, YOU WILL NEED TO SKIP THE FIRST 5 CHARACTERS OF THE RESPONSE. These characters are used for security purposes.

``` JSON
{  
    "account":{  
        "registered":true,
        "key":"996618664"
    },
    "session":{  
        "id":"1457628510Sc18f2ad4cd3fb317fb8e028488694088",
        "expiration":"2015-05-10T16:48:30.760460Z"
    }
}
```