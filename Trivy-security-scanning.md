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
<img width="1267" alt="Screenshot 2024-06-26 at 12 38 21 PM" src="https://github.com/CDCgov/dibbs-cloud/assets/150187231/7d62ff50-4a97-4a48-9b9b-a3b2af3671fd">


- The HIGH and CRITICAL items found need to be modified in order to pass the scan checks. 
- Once the found items have been fixed the below screenshot is a successfully scan with no items found.


<img width="1267" alt="Screenshot 2024-06-26 at 12 39 09 PM" src="https://github.com/CDCgov/dibbs-cloud/assets/150187231/3b03caf3-ea6d-45fa-be28-c4749657c0bb">


References: 
- https://github.com/aquasecurity/trivy
- https://aquasecurity.github.io/trivy/v0.52/

