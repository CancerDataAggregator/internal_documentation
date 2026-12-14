# CloudOne API Deployment

## Prerequirements

- NIH-NCI account
- NIH laptop w/ admin rights & NIH-VPN access
- Installation of Docker Desktop installed on NIH Laptop
- Installation of docker-compose
- Installation of git, gh, or Github Desktop
- Access to the credentials described in the `obtaining_cloudone_database_credentials.md` file
- Be a member of the [https://github.com/CBIIT](https://github.com/CBIIT) organization
- If not, request through [https://service.cancer.gov/](https://service.cancer.gov/) 
- Admin role access to [https://github.com/CBIIT/cda-api-deployment](https://github.com/CBIIT/cda-api-deployment) 
- If not, request access from DevOps team (Caroline Awoh Njing or Amit Mukherjee)
- Permissions to Github Actions on [https://github.com/CBIIT/crdc-cda-devops](https://github.com/CBIIT/crdc-cda-devops) 
- If not, request access from DevOps team (Caroline Awoh Njing or Amit Mukherjee)
- **Optional**:
	- Access to the CloudOne AWS role: **NIH.NCI.CBIIT.CCDI-MANAGER.NONPROD**
	- Can be requested through [https://service.cancer.gov/](https://service.cancer.gov/)

## [Optional] Initial Steps

1. Update the cda-api code and push to the branch you are intending to deploy with
2. If the update includes changes to any of the input/output components of the API, make sure to also update the cda-client by doing the following:
	- If you have not done so, clone the cda-client repo to your local machine
	- Navigate to the cloned cda-client directory in a terminal
	- Run the ‘update_client.sh’ file via:
		- `./update_client.sh`
	- You can ignore any errors you encounter as long as the files get updated with expected changes
	- Make sure to push this change to its own branch for testing until you intend to push to production

## API Deployment Steps
---
### Step 1: Creating the Branch Image
#### 1.1 Test Building Locally and push to cda-api-deployment repo
1. If you have not done so previously:
	- Clone the main branch of [https://github.com/CBIIT/cda-api-deployment](https://github.com/CBIIT/cda-api-deployment) to your machine
2. Navigate to [https://github.com/CancerDataAggregator/cda-api](https://github.com/CancerDataAggregator/cda-api), change the branch to the one you want to deploy, and click on the green “<>Code” dropdown and select “Download ZIP”
3. Extract the downloaded zip
4. Navigate to the cloned cda-api-deployment folder
5. Delete all files in the folder (**Do not** delete hidden files)
6. Copy all the contents from within the extracted cda-api folder to the cda-api-deployment folder
	- ***Note:*** Do not copy from a cloned cda-api folder that you have used to test the api locally as we want this repo to contain a fresh instance of the cda-api contents
7. Test the deployment of the Docker container via this fresh instance
	1. If you are testing against the dev or qa databases, you will need to connect to the NIH-VPN
	2. Create a new file named “**.compose_env**” in the **cda-api-deployment/cda_api/config/** folder
	3. Open the file and add the following, populating the entries with the values from the Secrets Manager from the Obtaining Database Credentials section
		```sh
		DB_USERNAME='username'
		DB_PASSWORD='password'
		DB_HOSTNAME='host'
		DB_PORT='5432'
		DB_DATABASE='dbname'
		```
		- ***Note:*** The quotes are required
	4. Ensure Docker Desktop is running on your machine
	5. In a terminal window:
		1. Navigate to the cloned cda-api-deployment folder
		2. Spin up the docker container via: 
			```sh
			docker compose up --build
			```
			- ***Note:*** If you get an SSL certificate related error:
				1. Disconnect from the VPN
				2. Run the docker compose command again
				3. If you are testing against the dev or qa databases:
					- When you see the `RUN poetry install --no-root` step starting, reconnect to the VPN
	6. Test a couple of API calls on either:
		- cdapython with the `set_api_url(“http://127.0.0.1:8000/”)` command
		- or
		- With swagger: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) 
	
#### 1.2 Run Local Trivy Scan
```sh
docker build --no-cache -t cda-api-deployment-server:latest .
trivy clean --all
trivy image cda-api-deployment-server:latest
# if .trivyignore has ignore list: 
# trivy image --ignore-policy .trivyignore cda-api-deployment-server:latest
```

- If there are any major vulnerabilities:
	- Fix these in the original cda-api repo code and restart at Step 1
- Else: Continue
#### 1.3 Push to cda-api-deployment repo
- Push the changes to cda-api-deployment (make sure to create a branch if trying to test things that aren't ready to be on main yet)

#### 1.4 Build and Push the Image
1. Navigate to [https://github.com/CBIIT/cda-api-deployment/actions](https://github.com/CBIIT/cda-api-deployment/actions)
2. Select the **Build and Push Docker image to ECR** action on the left side of the page
3. Select the **Run Workflow** dropdown on the right side of the page
4. Select the branch you want to build from and click the **Run workflow** button
5. Wait a few seconds for a new Action to appear in the list or refresh the page
6. Click on the new action item in the list
7. If the job does not automatically start and you see “dev waiting for review” on the ‘Build and push image to ECR’ box:
	1. Click on the “Start all waiting jobs”
	2. Click the checkbox next to “dev”
	3. Click “I understand the consequences, start deployment”
8. Wait for all jobs to complete (est. 2-5 min)
9. When you see a green checkmark in the ‘Build and push image to ECR’ box, click on the box to open the job steps
10. Take note of the `BRANCH.#` tag mentioned at the end of the “Docker image successfully pushed with tag: BRANCH.#” step

---
### Step 2: Deploying to the Enviroment
---
#### Deploying to DEV
> [!NOTE]
> The process for deploying to DEV used to follow very similar steps to deploying to QA. However, at some point a new workflow called "Manual Deploy CDA-Portal CDK" was created and we now use this workflow to deploy to DEV
##### Push to the environment (Manual Deploy CDA-Portal CDK)
1. Navigate to [https://github.com/CBIIT/crdc-cda-devops/actions](https://github.com/CBIIT/crdc-cda-devops/actions)
2. Select the **Manual Deploy CDA-Portal CDK** action on the left side of the page
3. Select the **Run Workflow** dropdown on the right side of the page
  > [!WARNING]
  >  Do **NOT** change the "**Use workflow from**" dropdown option here unless advised to by the DevOps team. It should be set to "main" by default
4. Change the entry in the **Choose CDK command \*** field to "deploy"
5. Change the entry in the **API image tag to deploy \*** field to the tag noted earlier (ie.`BRANCH.#`) 
6. Click the **Run workflow** button
7. Wait for all jobs to complete (1-2 minutes)
---
#### Deploying to QA

##### Prepare the Image (CDA Create Release)
1. Navigate to [https://github.com/CBIIT/crdc-cda-devops/actions](https://github.com/CBIIT/crdc-cda-devops/actions)
2. Select the **CDA Create Release** action on the left side of the page
3. Select the **Run Workflow** dropdown on the right side of the page
  > [!WARNING]
  >  Do **NOT** change the "**Use workflow from**" dropdown option here unless advised to by the DevOps team. It should be set to "main" by default
4. Change the entry in the **API image tag to deploy \*** field to the tag noted earlier (ie.`BRANCH.#`) 
5. Click the **Run workflow** button
6. Wait for all jobs to complete (1-2 minutes)

##### Push to the environment (CDA Deploy Release)
1. Navigate to [https://github.com/CBIIT/crdc-cda-devops/actions](https://github.com/CBIIT/crdc-cda-devops/actions)
2. Select the **CDA Deploy Release** action on the left side of the page
3. Select the **Run Workflow** dropdown on the right side of the page
  > [!WARNING]
  >  Do **NOT** change the "**Use workflow from**" dropdown option here unless advised to by the DevOps team. It should be set to "main" by default
4.  Select the "qa" option in the **Which Tier to Deploy** dropdown
5. Change the entry in the **API_tag / Release_number to deploy \*** field to the tag noted earlier (ie.`BRANCH.#`) 
6. Click the **Run workflow** button
7. Wait for all jobs to complete (8-15 minutes)
---
#### Deploying to Stage and Prod

> [!WARNING]
> The deployment to STAGE and PROD environments must be done by the DevOps team (Caroline Awoh Njing or Amit Mukherjee) and you must coordinate with them by telling them the tag you want them to deploy after it has been tested in DEV and QA

---
### Step 3: Perform Smoke Testing

- See the `cda_testing.md` file for details

---
### Step 4: Monitor the Automated Vulnerability Scan:
1. If you do not have access to the CloudOne AWS role **NIH.NCI.CBIIT.CCDI-MANAGER.NONPROD**:
	- Ask the DevOps team (Caroline Awoh Njing or Amit Mukherjee) to check for you
2. Otherwise:
	1. Connect to the NIH VPN via the Cisco Secure Client application
	2. Log in to [https://iam.cancer.gov/](https://iam.cancer.gov/)
	3. Click on the AWS app 
		- (If you do not see it put in a request through [https://service.cancer.gov/](https://service.cancer.gov/))
	4. You should now be on the AWS access portal
	5. Click the dropdown arrow to the right ot the **NIH.NCI.CBIIT.CCDI-MANAGER.NONPROD** account and click the **NCIAWSPowerUserAccess** link
		- (If you do not see it put in a request through [https://service.cancer.gov/](https://service.cancer.gov/))
	6. You should now be on the AWS console homepage
	7. Ensure you are in the **us-east-1** region by clicking on the region dropdown in the top right
	8. In the search bar at the top, look for **Amazon Inspector** and select it
	9. Click on “**By container repository**” under the ‘**Findings**’ dropdown on the left side of the page
	10. Click on the “**Add Filter**” box
	11. Click on the “**Repository name**” option
	12. Type `crdc-cda-api` into the box and click Apply
	13. Click on the **crdc-cda-api** link that is listed
	14. Look for the ‘Image tag’ that matches the one noted earlier
	15. If you do not see the ‘Image tag’ after 30 minutes from deployment, then there were no vulnerabilities discovered
	16. Clicking on the image tag will take you to a page listing all vulnerabilities found
	17. Critical and High vulnerabilities must be resolved before having the DevOps team push them to the stage and/or prod environments


