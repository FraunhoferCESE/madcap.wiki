For bug reporting Madcap uses [Acra](acra.ch). The current architecture looks like this:
Acra is Configured in the MyApplication Application and uploads data every time the app crashes.
The Backend server is currently a Couch DB at IBM cloudant. 
The upload path is https://mmueller.cloudant.com/acra-madcap/_design/acra-storage/_update/report.
Acra uses the Acranalyzer framework as a webapp-frontend to display the bug reports. This can be accessed here: https://mmueller.cloudant.com/acralyzer/_design/acralyzer/index.html#/bugs-browser/madcap.
Therefore you need some crendtials. Let me know if you need some.