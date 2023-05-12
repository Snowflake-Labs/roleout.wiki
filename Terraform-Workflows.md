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

## Making Changes