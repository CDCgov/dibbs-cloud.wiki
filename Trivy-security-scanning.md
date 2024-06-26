## What is Trivy
Trivy is an open source security scanner, used to find vulnerabilities, IaC misconfigurations, and secrets.

The trivy scan will run as a check on each PR that gets opened in the repository. This helps identify potential vulnerabilities that might get introduced with each PR.

It will scan the code in the branch in repository mode. Repository mode scans code repositories. In the future, we can add additional scanning such as docker image scanning

## How was Trivy integrated into the Pipeline
Trivy was added to the pipeline via a Github actions workflow file named trivy.yml

The code below configures the scan:

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@0.20.0
        with:
          scan-type: 'fs'
          scan-ref: 'ops/'
          scanners: 'vuln,secret,config'
          ignore-unfixed: false
          exit-code: '1'
          format: 'table'
          severity: 'CRITICAL,HIGH'


## How to read the results and next steps

![Screenshot 2024-06-13 at 4 34 06 PM](https://github.com/CDCgov/dibbs-cloud/assets/150187231/eb478a63-e605-4f5d-9930-8beebe7bb293)

1. The HIGH and CRITICAL items found need to be modified in order to pass the scan checks. 


References: 
- https://github.com/aquasecurity/trivy
- https://aquasecurity.github.io/trivy/v0.52/

