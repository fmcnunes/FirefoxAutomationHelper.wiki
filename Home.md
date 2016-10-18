# FirefoxAutomationHelper wiki!

##Automation Helper Extension

One of the problems in Web testing is to detected when a page finish loading in a WebBrowser, specially when ajax calls are involved. This Extension addresses helps solving this problem, it intercepts the http requests and response inside the browser and provides the number of pending HTTP requests.

The Extension implements a simple Web interface that provides a JSON structure containing the network activity information:

 - Number of pending HTTP requests.
 - The elapsed time in ms from the last change of the HTTP requests counter.
 
This information can be used by a Test Framework to determine when the browser finished all network activities:

 - The pending http request count is zero.
 - The http counter is at zero for some amount of time, for example 2 seconds.

### Technical Details
This Extension provides an internal WebServer running on port 8080 with 3 pages:

- GET http://localhost/Reset - Resets all counters

- GET http://localhost/domainlist=<comma separated list of domains>' - Set the list of internet domains or Sites to account requests. This is necessary because internally the Firefox performs HTTP requests to services like certificate stores, and this requests should be excluded.
 
- GET http://localhost/ - Returns a JSON response with all metrics collected. Example:

 { "Counter": 0, "Elapsed": 3525, "Version": 1, "DomainList": "mozilla.org,google.pt"}
 
## Example of use:

###A RobotFramework with selenium2Library

A Python Library provides the interface (included in the source):

The library contains 2 Python functions:

 - SetDomainList(domainList)

  Sets the domain list of all Urls to account requests in the browser.

  Example:

  The RobotFramework is testing the urls:

      - http://www.mycompany.pt
      - http://corp.buyWine.pt

   Then the Robot script should execute the instruction:

        
      SetDomainList(".mycomany.,.buyWine.") or
      SetDomainList(".mycomany.pt,.buyWine.pt") or 
      SetDomainList("www.mycomany.pt,corp.buyWine.pt")


 - WaitForNetwork(maxTimeWaitTime, waitTimeAfterDownload):

 This functions waits until 'waitTimeAfterDownload' seconds pass since the number 
 of pending http requests in the browser reached zero.

  maxTimeWaitTime is the total maximum wait time.
 
 Example of a Robot script using the interface:
 
 
     *** Test Cases ***
    HomePage e Login
        KillFirefox
        ${profile_dir}    CreateProfile    ${FF_PROFILE}
        open browser    ${SERVER}    ff    ff_profile_dir=${FF_PROFILE}
        Maximize Browser Window
        SetDomainList    .amazon.
        WaitForNetwork    30    ${waitTimeAfterDownload}
        Input Text    iUserCode    ${UserAccount}
        Click Element    aLogin
 


