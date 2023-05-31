## Version 1 to Version 2
If you're using SQL and not Terraform, there are no additional steps needed to start using Roleout v2.

If you are using Terraform, there are a few things to know and steps you need to follow after upgrading from Roleout v1.x to v2.x:

### Important Information
Roleout v1 used custom Terraform modules to implement "GRANT ALL ON [objects] IN SCHEMA" because that functionality did not previously exist in the Terraform provider. However version 0.64.0 of the Snowflake Terraform provider introduced the `on_all` parameter to all applicable schema object grant resources. Roleout v2 uses this native `on_all` functionality and no longer includes custom modules.

Roleout v2 also fixes some resource dependency issues with ownership grants in the generated Terraform code. Because of the restrictions around changing ownership when future grants exist in a schema, you will need to run a SQL script to revoke existing future grants before a `terraform apply` can fully succeed. Instructions are in the steps below.

If you have created any custom Terraform resources alongside the Roleout resources in your Terraform project, be aware that Roleout v2 updates to version 0.64.0 of the Snowflake Terraform provider. This update may or may not be compatible with your custom resources.

**If at all possible, test the updated Terraform resources in a non-production Snowflake account before attempting the update in production.**

### Migration Steps
1) Open your project file in the new version of Roleout and generate new Terraform files from the "Deploy" page. Overwrite your existing Terraform files with these new ones as usual, but **also delete the modules Roleout placed in the modules/ folder previously**. v2.x of Roleout no longer uses custom modules for "GRANT ALL" current grants, and instead uses the new "on_all" grant resource parameter from the Snowflake Terraform provider 0.64.0.
2) Run `terraform init -upgrade` to update to the new version of the Snowflake Terraform provider and uninstall the deleted modules.
3) Run `terraform plan -out plan` and examine the output to make sure you are comfortable with the changes.
4) Run `terraform apply plan`. You will likely see several failures related to ownership grants.
5) To fix the ownership grants, use the `roleout-cli` executable to generate a SQL script like so: `roleout-cli revokeFutureGrants --ownershipOnly -c <Your Roleout Project File.yml>`.
6) Run the SQL commands created in the previous step. Be aware that this will revoke all future grants in your Roleout-managed schemas, and we will put the correct grants in place in the next step.
7) Rerun the `terraform plan -out plan` and `terraform apply plan` commands. You should see ownership grants being updated in-place.

As long as the final `terraform apply` finishes without errors, you're finished and can now use Roleout v2 as normal.