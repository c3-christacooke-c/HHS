# Prerequisites
- Install `nvm`, `npm`, and `Node` on your local machine
- Install VSCode, then install **C3 AI** extension
- Make a GitHub account (There is some naming convention to follow but not sure it really matters. I chose account name `c3-anthonygu-c`. The trailing `-c` means "contractor")
   * As a contractor, you should prefer your C3 email (anthony.gu-c@c3.ai) for C3 stuff instead of your CATHEXIS email (anthony.gu@cathexisfederal.com)
- Request access to https://github.com/OpenHealth-Engineering/HHSPlatformC3Demo
  * You will see 404 until access is granted
- Request access to the https://stgazhhs.c3.ai cluster
   * Request form: https://c3energy.atlassian.net/jira/software/projects/CSOL/forms/form/direct/4/14187
   * User Type: C3 Employee
   * Access Type: Studio
   * Pod: Other
   * Customer: Fed HHS
   * Access to be granted before: (just put todays date)
   * User IDs: (put your email e.g. anthony.gu-c@c3.ai)
   * User Group: Studio User
   * Cluster Canonical URL: https://stgazhhs.c3.ai
   * Project Lead: @Nash Sharma
- Install and connect to TunnelBlick VPN (ask IT for instructions)
   * Otherwise https://stgazhhs.c3.ai will be stuck on loading
- Request and gain access to https://c3energy.atlassian.net/jira/software/projects/HII/boards/5353
- Install AI Tools
  * Claude Code
  * Cursor
  * MCP https://mcp.c3.ai/mcp.html

# HR Stuff
- Ask the team lead (currently Nash Sharma) to add you to the appropriate HHS time code for OpenAir (the C3 timekeeping system). You should have recieved an email from openairadmin@c3.ai with OpenAir details
- CATHEXIS employees also keep time in Costpoint. (timecode: C3 AI Support)

# Setup your remote development environment
This will run your backend code.
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Make a dev environment
   - Create a **Single Node Environment (SNE)**
   - The environment name can be anything (e.g. `anthonygusne`)
   - I used server version `8.11.0+18`
   - Postgres ON

> You'll have to Resume Environment each morning, since it hibernates on inactivity

# Clone the repo
1. Clone the git repo https://github.com/OpenHealth-Engineering/HHSPlatformC3Demo to your local machine
2. Open VSCode
3. Select the C3 AI tab in the left sidebar. You should see a Welcome page asking you to select a workspace and connect to an environment.
4. Select workspace `/Users/anthony.gu/HHSPlatformC3Demo`
5. Connect to your dev SNE (e.g. https://stgazhhs.c3.ai/anthonygusne/dev)

# Start the platform
The Department of Human Health and Services Real World Data Platform (HHSRwDp) is composed of 3 applications:
1. Central Application (home page) a.k.a `hhsrwdpcentral`
2. Data Quality Application (ingest data) a.k.a `hhsrwdpdataquality`
3. Researcher Application (analyze data) a.k.a `hhsrwdpresearcher`

Create the applications in C3 AI Studio.
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Click Create Application
   * Synced Development Packages
   * Package `hhsRwDpCentral`
   * Select the latest version
   * Name the package `hhsrwdpcentral`
   * Development
   * Default
3. Repeat for `hhsrwdpdataquality` and `hhsrwdpresearcher`

# Run the frontend locally
### Get your C3 authentication tokens:
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Hover over `hhsrwdpcentral` application
3. Click the 3 dots, then `Open console`
4. Execute the following code in a Jupyter Notebook cell (or the browser console)
```js
User.myUser().sessionToken().signedToken
```

> bonus: also try `User.myUser()` to see your info

5. Copy the token into the `.env` file (see below)
6. Repeat this for `hhsrwdpdataquality` and `hhsrwdpresearcher`

### Make the `.env` files:
1. `hhsRwDpCentral/react/.env`:
```ini
VITE_C3_ENV=anthonygusne
VITE_C3_APP=hhsrwdpcentral
VITE_C3_URL=https://stgazhhs.c3.ai
VITE_C3_AUTH_TOKEN=...
```
2. `hhsRwDpDataQuality/react/.env`:
```ini
VITE_C3_ENV=anthonygusne
VITE_C3_APP=hhsrwdpdataquality
VITE_C3_URL=https://stgazhhs.c3.ai
VITE_C3_AUTH_TOKEN=...
```
3. `hhsRwDpResearcher/react/.env`:
```ini
VITE_C3_ENV=anthonygusne
VITE_C3_APP=hhsrwdpresearcher
VITE_C3_URL=https://stgazhhs.c3.ai
VITE_C3_AUTH_TOKEN=...
```
Alternatively, you can use the `/hhsrwdp-vite-login` skill.

### Start the Vite local frontend dev server
```bash
anthony.gu@PM-KN4VF6JP46 dataCollectionWorkspace % npm run dev
```
Then go to:
- `localhost:8010` (central)
- `localhost:8020` (data quality)
- `localhost:8030` (researcher)

The frontend will update instantly as you make changes to the code 🎉

# Run the frontend remotely
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Hover over an application (e.g. `hhsrwdpcentral`)
3. Click the `Open application` button

Changes to frontend code will only update after running:
```bash
anthony.gu@PM-KN4VF6JP46 dataCollectionWorkspace % npm run build --workspaces --if-present
```
...and resyncing packages.

# Run tests locally
1. Open VSCode
2. Select the C3 AI tab in the left sidebar
3. Open the desired test folder (e.g. `hhsRwDpCommon/test/js-rhino/roles/test_CommonConfigController_getSessionTimerConfig_auth.js`)
4. Hover over the `.js` file
5. Click the `+` (Add file to test queue)
6. On the bottom of the left side pane you should see "Tester" dropdown menu. Expand it.
7. Click `Run Test Queue`

> We only have backend (js-rhino) tests for now. The AI does a good enough job on frontend that we don't reallly see a need for frontend tests.

# Git Workflow
1. Name your branch `<initials>/<JIRA ID>/kebab-case-name`
   - For example, `ag/HII-244/name-on-header`
   - An automatic build is triggered for any PR  matching regex `.*/HII-.*`. You can see the status of this build in the GitHub page on that PR.
2. Squash merge directly into `main`.

> Please don't force push (when possible). This is less collaborator-friendly and it's not necessary to maintain a clean git history since we squash anyways.

# Load the config
Each app needs to have the config initialized manually.
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Hover over an application (e.g. `hhsrwdpcentral`)
3. Click the 3 dots, then `Open console`
4. Execute the following code in a Jupyter Notebook cell (or the browser console)
```js
CommonConfig.initDevSNE()
CentralAppConfig.initDevSNE()
```
5. Repeat for the other 2 applications:
```js
CommonConfig.initDevSNE()
DataQualityAppConfig.initDevSNE()
```
```js
CommonConfig.initDevSNE()
ResearcherAppConfig.initDevSNE()
```

# Add permissions
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Click the central app `hhsrwdpcentral`
3. Expand the left side panel
4. Open the `Administrative` dropdown menu
5. Click `User Management`
6. Edit your user e.g. `anthony.gu-c@c3.ai`
7. Add the appropriate HHS permissions (e.g. `HhsRwDp.AppDefault`)
8. Re-load your remote frontend. You should see more stuff now.

# Force update the remote SNE
1. Open VSCode
2. Open the command palette (Command + Shift + P)
3. Execute `C3: Force Resync All Packages`

# The bundle
Use `npm run build --workspaces --if-present` to bundle the frontend into a deployment-ready artifact. The bundle is generated into:
```
dataCollectionWorkspace/hhsRwDpCentral/ui/content/
dataCollectionWorkspace/hhsRwDpDataQuality/ui/content/
dataCollectionWorkspace/hhsRwDpResearcher/ui/content/
```
Unfortunately, this bundle must be manually updated and committed in git after each frontend change. Reason is because C3 backend isn't a Node/npm environment and won't automatically build before deployment — it simply serves the files in the git repo as is.

This will result in lots of merge conflicts. Use `/hhsrwdp-git-merge-conflict` to help  with this

# Load OMOP static data into your SNE
1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Hover over `hhsrwdpcentral`
3. Click the `Open Jupyter` button and wait for the Notebook to launch.
4. Click the `Upload File` button and upload:
```
/Users/anthony.gu/HHSPlatformC3Demo/dataCollectionWorkspace/hhsRwDpCentral/notebooks/static_data/omop_vocabulary_ingest.ipynb
```
5. Open it, then click the button `Restart kernel and run all cells`. This will take 20+ minutes.

> You should repeat this for hhsrwdpdataquality. Use the same notebook.

# Load actual data into your SNE
The data input pipeline is known as the Extract, Transform, and Load (ETL) process. The ETL process is orchestrated by Jupyter Notebooks. For example, loading of the Medicare/Medicaid (CMS) data is performed by the following notebook:
```
/Users/anthony.gu/HHSPlatformC3Demo/dataCollectionWorkspace/hhsRwDpDataQuality/notebooks/dataset_data/cms_patient_claims_omop_100k_load_datalake.ipynb
```
> I think this data depends on the OMOP static data, so do that first before continuing.

1. Go to C3 AI Studio (https://stgazhhs.c3.ai/c3ai/studio/home)
2. Hover over the data quality app `hhsrwdpdataquality`
3. Click the `Open Jupyter` button and wait for the Notebook to launch.
4. Click the `Upload File` button and upload:
```
/Users/anthony.gu/HHSPlatformC3Demo/dataCollectionWorkspace/hhsRwDpDataQuality/notebooks/dataset_data/cms_patient_claims_omop_100k_load_datalake.ipynb
```
5. Open it, then click the button `Restart kernel and run all cells`. This will take 20+ minutes.

> Note: you aren't supposed to run all cells over and over again. In general, this notebook will only be run ONCE. Additionall cells may be added and then those individual cells will be run (on top of the existing data).

# What is a catalog?
Multiple **tables**:
- "Person"
- "Job"
- "Assignment"

Are usually grouped together into a single **catalog**:
- "UUR_EmployeeWork_2017"

# What is a Data Lake snapshot?
C3 Data Lake tables use Iceberg. Each successful write—append, overwrite, merge—creates an immutable table snapshot with an ID, timestamp, schema, row count, and size. That lets a later job read the exact historical table version rather than “whatever is current.” For example:
```
cms_claim_landing.person @ snapshot 101
cms_claim_landing.condition_occurrence @ snapshot 208
cms_claim_landing.concept @ snapshot 77
```

# Text editing shortcuts for Zsh on macOS 
Moving the Cursor
-   **Control-A**: Move to the start of the line.
-   **Control-E**: Move to the end of the line.
-   **Option-Left Arrow**: Move back one word.
-   **Option-Right Arrow**: Move forward one word.

Deleting Text
-   **Control-W**: Delete the word before the cursor.
-   **Control-K**: Delete from cursor to the end of the line.
-   **Control-U**: Delete the entire line.
-   **Control-D**: Delete the character under the cursor.

Editing and Managing
-   **Control-T**: Swap the two characters before the cursor.
-   **Control-L**: Clear the screen.
-   **Control-C**: Stop the currently running command.

# What is `dataFusionAppDev`?
No clue. Just ignore it. Most likely it will be deleted in the future.

# Future of HHS Contract
This app will be the single point of research for everything health related. Many other apps will depend on this platform (launch jupyter notebooks from this app).

We will expand to NIH and onwards. This is a very important, expensive contract. Extremely valuable.
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTk2MTg0ODI5MiwtMTMxNjE0NDE5MiwtMT
IzODA4NjI5OSw1NTAzOTY0MjcsLTE2MDE3MzU5NiwyMDg4OTgy
NjIwLDIxMzA5OTY2MjcsLTE5MTU4MjUzOTQsLTE3OTIyMjg1OD
EsMTMwNTUxODAwNiw3MTg2NDkwNjMsNzIzMTk1OTEyLC02NDIx
OTM1MjksMTUyOTc2MDA4NCwtNjM1NzYyNDMsLTc2NjYzNzM1NC
wzOTA0OTE0NSwxOTI1MTE4NTMzLC0zNDYyNTk4NDAsLTEwMzAy
MTUyODBdfQ==
-->
