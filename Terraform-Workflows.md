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
9. If all went well with the import, you can now run `terraform plan -out plan`. It may be useful to run `terraform show -no-color plan > readable_plan` and open the `readable_plan` file in an editor to see everything more easily.
10. Run `terraform apply plan` and watch as Terraform provisions your Snowflake account with everything you designed in Roleout. Unless you made changes to the objects that already existed in your account, Terraform shouldn't change them.
11. Make sure everything is saved and committed to Git.

## Making Changes

Over time you will most likely want to add or change objects like databases, warehouses, and roles. You will probably also want to change access levels. You can do this easily by following the steps below:
1. Open your Roleout project and make the changes you want.
2. Save the project file (and ideally commit to Git).
3. Download the deployment files and overwrite your existing .tf files.
4. Run `terraform init -upgrade` in case there has been an update to the provider version number.
5. If you have added objects to your project that already existed in your account, run `roleout-cli terraform import -c 'Your Roleout Project.yml'` which will attempt to import your defined objects to the Terraform state. By default this will not attempt to import access roles and their grants as they usually won't exist. To import those as well, add the `--importAccess` flag.
6. Run `terraform plan -out plan` and check the plan for accuracy. It may be useful to run `terraform show -no-color plan > readable_plan` and open the `readable_plan` file in an editor to see everything more easily.
7. Run `terraform apply plan` and watch as Terraform provisions your Snowflake account with everything you designed in Roleout.
8. Make sure everything is saved and committed to Git.
