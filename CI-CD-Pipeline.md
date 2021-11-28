## Status
### Changes made since first checkpoint
- Added Netlify Deployment
- Codefactor.io integration for code quality reviews

### What already works
- **Node.js Testing** \
    Testing the Javascript files using the tests in the test directory. Since no tests have been added yet this works regardless and just tests the 
    build, however once we add tests it will also use those files for automated testing.
- **Linting and Code Style Enforcement (ESLint)** \
    We installed ESLint in the CI pipeline which is configured to make sure that our code is according to the Google JavaScript coding guidelines. This 
    job runs on every push and pull to the repo. 
- **Automated Story board tags corresponding to Bugs, features and Frontend/Backend** \
    We used Github Issues Templates in order to create issues which are uniform across the board. There are 4 kinds of issues:
    - Frontend Feature Request
    - Frontend Bug
    - Backend Feature Request
    - Backend Bug \
    We also use Github Pull Request Templates in order to create uniform pull requests which ae informative about the developer and the issue they are 
    currently working on. 