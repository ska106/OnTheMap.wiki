### Note: Information on this page is captured from the Udacity course.

## DELETEing a Session
Once you get a session ID using Udacity's API, you should delete the session ID to "logout". This is accomplished by using Udacity’s session method:

**Method:** https://www.udacity.com/api/session

**Method Type:** DELETE

**Required Parameters:**

**Example Request:**
``` Swift
let request = NSMutableURLRequest(URL: NSURL(string: "https://www.udacity.com/api/session")!)
request.HTTPMethod = "DELETE"
var xsrfCookie: NSHTTPCookie? = nil
let sharedCookieStorage = NSHTTPCookieStorage.sharedHTTPCookieStorage()
for cookie in sharedCookieStorage.cookies! {
  if cookie.name == "XSRF-TOKEN" { xsrfCookie = cookie }
}
if let xsrfCookie = xsrfCookie {
  request.setValue(xsrfCookie.value!, forHTTPHeaderField: "X-XSRF-TOKEN")
}
let session = NSURLSession.sharedSession()
let task = session.dataTaskWithRequest(request) { data, response, error in
  if error != nil { // Handle error…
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
  "session": {
    "id": "1463940997_7b474542a32efb8096ab58ced0b748fe",
    "expiration": "2015-07-22T18:16:37.881210Z"
  }
}
```