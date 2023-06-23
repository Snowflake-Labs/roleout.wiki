```mermaid
graph TB
    A[Update project in Roleout]
    B[Save and commit project .yml file to Git repo]
    C[Create a pull request]
    D{CI/CD Triggers}
    E[CI/CD runs `roleout-cli terraform deploy -c my_project.yml -o tf_directory`]
    F[CI/CD commits resulting Terraform files to the branch for the PR]
    G[CI/CD runs `terraform plan` and updates the PR]
    H{Approve the plan}
    I[CI/CD runs `terraform apply`]
    J[Merge the PR]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```