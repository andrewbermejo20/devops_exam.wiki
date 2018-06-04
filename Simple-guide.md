## Requirements
### Services and account
* github
* travis
* heroku

### Tools
* Docker
* Docker Compose
* Heroku CLI



## Steps
- Commit the materials
- Modify the image.php to cater "date" param
- Create Dockerfile for **image-service**. Advisable to use official php:7.2-apache as base image, but encounter error in heroku deployment. `AH00534: apache2: Configuration error: More than one MPM loaded.`
- Create Docker Compose file for both **image-service** and **viewer-service**
- Go to Heroku dashboard _heroku.com_ and create create application. Don't integrate anything
- Go to Travis dashboard _travis-ci.com_ and integrate Github Account and add target repository. 
- Add Environmental variables under tarvis target repository settings. Add **GITHUB_TOKEN**, **HEROKU_API_KEY**, **HEROKU_USERNAME** that will be used in CI builds.
- Create travis file. Note to install and use Heroku CLI commands on deployment due to changes in Herokus release process.

- Please see commits for detailed steps

## Build and Deployment
- Create two branches **development** and **production**
- Only Prod commits should be deployed to Heroku

## Reference
- **Output**: https://andrewbermejo20.github.io/devops_exam/
- **CDN**: http://viewercdn-c228.kxcdn.com/devops_exam/

- **PR1 PASS**: https://github.com/andrewbermejo20/devops_exam/pull/1/checks
- **PR2 FAIL**: https://github.com/andrewbermejo20/devops_exam/pull/2/checks

