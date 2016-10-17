## POSTing a Session
To authenticate Udacity API requests, you need to get a session ID. This is accomplished by using Udacity’s session method:

**Method:** https://www.udacity.com/api/session
**Method Type:** POST
**Required Parameters:**
        _udacity _- (Dictionary) a dictionary containing a username/password pair used for authentication
        _username _- (String) the username (email) for a Udacity student
        _password _- (String) the password for a Udacity student

Example Request:

`let request = NSMutableURLRequest(URL: NSURL(string: "https://www.udacity.com/api/session")!)`
`request.HTTPMethod = "POST"`
`request.addValue("application/json", forHTTPHeaderField: "Accept")`
`request.addValue("application/json", forHTTPHeaderField: "Content-Type")`
`request.HTTPBody = "{\"udacity\": {\"username\": \"account@domain.com\", \"password\": \"********\"}}".dataUsingEncoding(NSUTF8StringEncoding)`
`let session = NSURLSession.sharedSession()`
`let task = session.dataTaskWithRequest(request) { data, response, error in`
  `if error != nil { // Handle error…`
      `return`
  `}`
  `let newData = data.subdataWithRange(NSMakeRange(5, data.length - 5)) /* subset response data! */`
  `print(NSString(data: newData!, encoding: NSUTF8StringEncoding))`
`}`
`task.resume()`
