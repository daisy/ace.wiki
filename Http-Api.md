# API

`GET /jobs/`

list all the jobs

`GET /job/:jobid/`

return information about a job `{id: ID, status: STATUS, reportUrl: URL}`

`POST /jobs/`

attach an EPUB file to run Ace

`GET /job/:jobid/report/`

return a zipfile containing the report

# Examples

Run Ace Http:
`node dist/http/http.js`

Submit a job:
`curl --form "epub=@/Users/marisa/dev/epub-a11y-checker/samples/build/epub-a11y-tests-001.epub" http://localhost:8000/jobs/`

This will return an ID for the job. 

Get a report:
`curl http://localhost:8000/job/ID/report/`

Get the status:
`curl http://localhost:8000/job/ID/`
