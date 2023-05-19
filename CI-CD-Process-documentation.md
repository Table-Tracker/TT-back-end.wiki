# Overview
For CI/CD we decided to use a native GitHub feature called GitHub Actions. It has some caveats and lacks flexibility but is still widely used on a variety of projects. 

For the deployment part, our solution is not perfect and cannot be considered the best practice. The main reason for such a decision is that our team wished to use some AWS services (Beanstalk, S3, etc.) instead of containers and orchestrators to show how difficult to deploy it was previously.

# Continuous Integration
1. The job is automatically triggered by each commit
2. Prerequisites
    1. It starts with pulling code from VCS to CI environment using `actions/checkout@v3`
    2. Setup .NET on the target environment using `actions/setup-dotnet@v3`
    3. Restore dependencies from the cache
    4. Create a new tool manifest and add `coverlet` (used for code coverage collection)
3. Build the solution
4. Archive and Upload the artifact
5. Run Unit tests using `coverlet` and `cobertura`, `opencover` reporters
6. Gather test results and generate reports
7. Publish reports in a merge request.
![image](https://github.com/Table-Tracker/TT-back-end/assets/50720426/857c5929-7887-4466-b38a-b4181e9e003f)
![image](https://github.com/Table-Tracker/TT-back-end/assets/50720426/e2ca481c-bc0e-4627-81d9-0098a218df62)
![image](https://github.com/Table-Tracker/TT-back-end/assets/50720426/32a1e3fd-9d49-441f-a9dc-11001ae56e3c)
![image](https://github.com/Table-Tracker/TT-back-end/assets/50720426/16f56a12-40af-442d-8b7c-bcb522930612)

# Continuous Deployment
Note: This part wasn't implemented yet.

Our plan was to build something like that
![image](https://github.com/Table-Tracker/TT-back-end/assets/50720426/2fa249d7-3f19-45d0-8efa-fbc7c3f087ab)
Anticipated steps:
1. Log in to AWS using the IAM Assume Role (which generates temporary credentials) with the `aws-actions/configure-aws-credentials@v1` action
2. Upload the artifact to AWS using `aws s3` cli
3. Deploy the application from S3 to the target environment using `aws deploy` cli

