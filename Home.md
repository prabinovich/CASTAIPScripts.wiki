# DownloadAnalysisResults.py Script

## Description
The script is used to retrieve analysis results information using CAST AIP dashboard RestAPI. The information is saved into a single .CSV file that will have the following format:

- Application Name
- Snapshot Name
- Rule Name
- Flag if the rule is critical or not
- Grade
- Total checks performed for the rule for the respective application
- Checks that failed due to not being compliant with the rule conditions
- Checks that passed rule conditions
- Comma separated list of health factors the rule contributes to

## Requirements:
To run the utility, ensure that you have Python installed and available on your machine.

## Running Command
To run the utility, provide the following parameters:<p>
* [--connection] or [-c] - URL to RestAPI dashboard services (ex. http://myserver.domain.com:8080/CASTDashboard/rest)
* [--username] or [-u] - username that you use to connect to CAST AIP dashboard
* [--password] or [-p] - password for the provided username
* [--filepath] or [-f] - Path and name of CSV file where script results will be stored (if running on Windows, use forward slashes instead of backslashes)

Ex: python DownloadAnalysisResults.py -c http://localhost:8080/CAST-Health-Engineering-1132/rest -u cast -p cast -f c:/temp/AIPResults.csv
