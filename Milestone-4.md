Go to this [link](http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:8085/SG_MICROSERVICE_DATAINGESTOR). Fill out the form and submit a request. 

The storm detector microservice will create a job in Aurora. Click on "Jobs Page". Then, click on "view jobs" button to view the jobs.

After job is completed, GIFs are shown in the table.

To resubmit jobs, enter the job name in text field and submit.

## NOTE: 

1)After clicking on "view jobs", please wait for 15 seconds for values to be appear. By using Ajax, we are refreshing our page every 15 seconds.

2) Please test it using Chrome. We had an issue with Cross Origin Resource Sharing(CORS). Please use the Chrome plugin in the link to overcome this issue. [Allow-Control-Allow-Origin:*](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi?hl=en)

