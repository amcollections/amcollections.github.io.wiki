
##*Who are the people of Auckland and how do our objects reflect these communities.*

###Week One - Data.

1. Extracted list of Auckland Suburbs from Wikipedia (https://en.wikipedia.org/w/index.php?title=Category:Suburbs_of_Auckland) and created a CSV with one Surburb per line.
2. Created POST API query to search the all text  field for the suburb names and returns an aggregation of the number of objects in each department.

```json
{
  "size":0, 
  "query": {
        "query_string": {
            "query": "Albany"
        }
    },
  "aggs": {
      "Count of Departments": {
      "terms": { "field": "department",
      "size":50}
    }
  }
}  
``` 

3. Used Python 'Requests' to open the CSV of Auckland Suburbs, extract the suburbs and paste into the API query and export the results as a new json File. 

```python
	import requests
    import csv
    
    #the output file
    file = open("out.json", "w") 
    
#open the Data extracted from wikipedia
 with open('Auckland.csv', 'rb') as myfile:
 
#for each line in the file run the following query.   
        for p in myfile: 
#paste the surburb into the query string
            url = "http://api.aucklandmuseum.com/search/collectionsonline/_search"+"?q="+p
#set the POST payload to aggregate over department
            payload = "{\r\n  \"size\":0, \r\n  \"aggs\": {\r\n      \"Format\": {\r\n      \"terms\": { \"field\": \"department\",\r\n      \"size\":50}\r\n    }\r\n  }\r\n}  "
#set the header
            headers = {
                'content-type': "application/json",
                }
            response = requests.request("POST", url, data=payload, headers=headers,)
#write the response to file       
    
            file.write('\n'+ p + response.content)
    file.close()

```

