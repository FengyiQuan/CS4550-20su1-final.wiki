# PROTOTYPE
## The link in app is: [PROTOTYPE](https://cs4550-20su1-team2-jobigger.herokuapp.com/PROTOTYPE)
- wiki would be displayed near search bar for user's reference
### API: [Azuna](https://developer.adzuna.com/docs/search)
- Azuna
  - job search api based on job keyword and location
- Search criteria
  - for now just type keyword for desired job position
  - the keyword also supports the location when it is provided in searchbar
- example query:
  - keyword: software
    - would query jobs on software and json like this (this is a single json file)
    - ```{
            "salary_max": 35000,
            "company": {
                "__CLASS__": "Adzuna::API::Response::Company",
                "display_name": "Evaan Limited"
            },
            "title": "<strong>Software</strong> Tester",
            "longitude": -0.457224,
            "location": {
                "area": [
                    "UK",
                    "South East England",
                    "Surrey",
                    "Ashford"
                ],
                "__CLASS__": "Adzuna::API::Response::Location",
                "display_name": "Ashford, Surrey"
            },
            "description": "Job Tittle : <strong>Software</strong> Tester Location: ASHFORD, MIDDLESEX, SURREY TW15 Salary: £28,000 - £35,000 (Per Annum) Job Type: Full time, Permanent. Job Ref : EVAANMAY20/001 Number ...  of Positions : 01 Evaan Limited is seeking for <strong>Software</strong> Tester to be integral part of our growing team Duties & Responsibilities: · To Test <strong>Software</strong> systems in-house · To Create test scripts ...",
            "redirect_url": "https://www.adzuna.co.uk/jobs/details/1533798912?se=3H9v7hGi6hGJ8bJvqiV5pg&utm_medium=api&utm_source=28179437&v=D3E4058470DA4F47B7C1A731F843E3ACDC0F69BC",
            "latitude": 51.430762,
            "contract_type": "permanent",
            "contract_time": "full_time",
            "__CLASS__": "Adzuna::API::Response::Job",
            "id": "1533798912",
            "salary_min": 28000,
            "adref": "eyJhbGciOiJIUzI1NiJ9.eyJzIjoiM0g5djdoR2k2aEdKOGJKdnFpVjVwZyIsImkiOiIxNTMzNzk4OTEyIn0.zC187emewkDRs3Cp_T4WyTT-MSBTU8Y8z12z96AzRK0",
            "salary_is_predicted": "0",
            "created": "2020-05-01T11:28:37Z",
            "category": {
                "tag": "it-jobs",
                "__CLASS__": "Adzuna::API::Response::Category",
                "label": "IT Jobs"
            }
        }
        ```
    - keyword: England, a subset of a returned json would be 
    ```
                    "area": [
                    "UK",
                    "North West England"
                ]
    ```


    - the summary result would be a list of brief information: company, title, and location [EXAMPLE](https://cs4550-20su1-team2-jobigger.herokuapp.com/table/jobs?keyword=software)
    - the detailed page would provide additional information like salary, description with url of /_id [EXAMPLE](https://cs4550-20su1-team2-jobigger.herokuapp.com/detail/1533798912)
    - CHECK EXAMPLE LINK ABOVE FOR DETAILED INFORMATION


                