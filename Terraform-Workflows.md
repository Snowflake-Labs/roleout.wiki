## Starting From Scratch
1. Create new Roleout project
2. Do you want to create identical databases, virtual warehouses, and functional roles for multiple environments like DEV/TEST/PROD?

3a. Yes, create environments
* Toggle on "Enable Environments" on the "Project" page
* On the newly visible "Environments" page, enter your desired environment names. Now each database, virtual warehouse, and functional role you enter later will be duplicated by Roleout for each environment when you deploy. E.g., a "MAIN" database would be deployed as "DEV_MAIN_DB", "TEST_MAIN_DB", "PROD_MAIN_DB" with the same schemas under each.

3b. No, I'll set up my objects exactly how I want them
* Continue to Step 4

4. On the "Databases" page, enter your desired database(s) and the schema(ta) under each you want Roleout to create and manage access to.
4a. Optionally toggle "Advanced Options" to change settings for data retention (aka Time Travel), transience, and managed access.

5. Move on to the "Virtual Warehouses" page. Enter your desired virtual warehouse names. Keep in mind best practices like segmenting different workloads and different teams onto their own warehouses.
5a. Optionally toggle "Advanced Options" and change warehouse settings like size, multi-cluster, etc. If you are using environments, notice that you can have different settings for the same warehouse name in different environments.

6. On the "Functional Roles" page, enter the names of your functional roles. Think of these like groups of users or service accounts that share a common function, e.g. "ANALYST" or "ELT_TOOL". This is the granularity at which you will manage access to schemas.

7. In addition to controlling access at the schema level, are you required to control access separately to groups of tables and views across databases/schemas?

7a. Yes, I have a requirement to be more granular with access control than the schema level. 
* On the "Project" page enable "Schema Object Groups" and navigate to that page.
* You can create as many groups of schema objects as you need.
* In each group, add tables and/or views from one or more schemas to the current group. This will allow you to grant access to this group of objects to functional roles.

7b. No, schema level access is good
* Continue to Step 8

8. Go to the "Access" page. Here you will use the visual editor to set access levels for each of your functional roles.
8a. On the "Databases" tab, select Read/ReadWrite/Full access for your functional roles on your schemas. Simply click in the cell at the intersection of a schema name and functional role name to change the access level.
8b. If you have enabled Schema Object Groups, do the same on the "Schema Object Groups" tab. Notice that there is no "Full" access level for these as the tables/views will be owned by their respective schema owner roles.
8c. On the "Virtual Warehouses" tab, set the Usage and Full access levels for your various functional roles. It is generally a best practice to give each team or workload its own virtual warehouse, or a few different sized warehouses to choose from.

9. Naming Convention
* Optionally view and change the naming conventions for the various objects and resources Roleout will create. Anything with "{env}" will only be used if you have enabled Environments.

10. Hit the green "Deploy" button to go to the Deployment page.
10a. Terraform is the default option, so leave that selected.
10b. Optionally review the preview of your Terraform resource files.
10c. Click "Download Deployment Files" and save the zip containing your .tf files.

11. Terraform Init
11a. Extract your Terraform resource files to a new folder. Ideally this should be a Git repository.
11b. In your CLI, run `terraform init` to download the Snowflake provider and initialize Terraform.
11c. Make sure you have set up your environment variables appropriately to connect to your Snowflake account. See the [Snowflake provider documentation](https://registry.terraform.io/providers/Snowflake-Labs/snowflake/latest/docs) for more details.
11d. Run `terraform plan -out plan` and check the plan for accuracy. It may be useful to run `terraform show -no-colors plan > readable_plan` and open the `readable_plan` file in an editor to see everything more easily.
11e. Run `terraform apply plan` and watch as Terraform provisions your Snowflake account with everything you designed in Roleout.

12. Make sure to save your Roleout project file by hitting the "Save Project" button. Ideally commit this file to Git to track changes over time.

## Importing Existing Objects from a Snowflake Account

You can either start with an existing Roleout project file or allow the tool to make one from scratch. 

1. Make sure you have set up your environment variables appropriately to connect to your Snowflake account. See the [Snowflake provider documentation](https://registry.terraform.io/providers/Snowflake-Labs/snowflake/latest/docs) for more details.
2. If you haven't already, create a new directory to hold your project files. Ideally this should be a Git repository.
3. If you haven't already, download the appropriate Roleout CLI executable for your platform. From here on we'll assume you've named it `roleout-cli` and that it's on your PATH.
4. To start from a fresh Roleout project and import your existing Snowflake objects into it, run `roleout-cli snowflake populateProject -o 'Your New Project Name.yml'`. To merge your Snowflake objects into an existing Roleout project, add the `-c 'Your Roleout Project.yml'` option.
5. Open your project file in Roleout and make any changes necessary. For example, if databases/warehouses/roles have been imported that you don't want, you can simply delete them. You will also need to add access. Save your project.
6. Download the deployment files for Terraform and extract them to the same directory as your project file.
7. Run `terraform init` to install the Snowflake Terraform provider and initialize Terraform.
8. Run `roleout-cli terraform import -c 'Your Roleout Project.yml'` which will attempt to import your defined objects to the Terraform state. By default this will not attempt to import access roles and their grants as they usually won't exist. To import those as well, add the `--importAccess` flag.
9. If all went well with the import, you can now run `terraform plan -out plan`. It may be useful to run `terraform show -no-colors plan > readable_plan` and open the `readable_plan` file in an editor to see everything more easily.
10. Run `terraform apply plan` and watch as Terraform provisions your Snowflake account with everything you designed in Roleout. Unless you made changes to the objects that already existed in your account, Terraform shouldn't change them.
11. Make sure everything is saved and committed to Git.

## Making Changes

Over time you will most likely want to add or change objects like databases, warehouses, and roles. You will probably also want to change access levels. You can do this easily by following the steps below:
1. Open your Roleout project and make the changes you want.
2. Save the project file (and ideally commit to Git).
3. Download the deployment files and overwrite your existing .tf files.
4. Run `terraform init -upgrade` in case there has been an update to the provider version number.
5. If you have added objects to your project that already existed in your account, run `roleout-cli terraform import -c 'Your Roleout Project.yml'` which will attempt to import your defined objects to the Terraform state. By default this will not attempt to import access roles and their grants as they usually won't exist. To import those as well, add the `--importAccess` flag.
6. Run `terraform plan -out plan` and check the plan for accuracy. It may be useful to run `terraform show -no-colors plan > readable_plan` and open the `readable_plan` file in an editor to see everything more easily.
7. Run `terraform apply plan` and watch as Terraform provisions your Snowflake account with everything you designed in Roleout.
8. Make sure everything is saved and committed to Git.
