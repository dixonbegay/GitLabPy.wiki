##### get_url(url=None)
    Arguments:
        - url : type of url to return <string>
            * input types:
                - "http" : retrieve git http url
                - "ssh" : retrieve git ssh url
                - "homepage" : retrieve homepage url
                - (no input) : retrieve default git url, which is: "repository": {"url": <url>}
                    
##### get_repo_description()
    Arguments: None
    Checks to see if the key 'description' is in the webhook
    
##### build()
    Checks to see if JSON data from GitLab is build data and also checks to see that you want build data. If so, return True
    Arguments: *args <bool><string><list>
        - can be a list of certain build data  you want
        - build types are 'success', 'failed', 'runnning'
        
##### note(note_types=False)
    Checks to see if JSON data is a note (comment) and you want note JSON data. If so, return True
    Arguments: note_types <bool>
        - Returns True if you want note type JSON data to return True and JSON data is a note
        - Default - False
        
##### merge_request(merge_request_types=False)
    Checks to see if JSON data is a merge request and if you want merge_request data. If so, return True
    Arguments: merge_request_types <bool>
        - True if you want merge request data from GitLab to be returned if JSON data is merge request.
        - Default - False
        
##### issue()
    Checks to see if JSON data is an issue from GitLabJSON
    Arguments: *args <bool><string><list>
        - can be list of issue types or boolean
        - issue types are 'open', 'update', 'closed'
        - True if you want all issues pass this conditional function
        
### Example
An example of how to utilize this can be found [here] (https://github.com/dixon13/GitLabPy/tree/master/examples/Django-App)