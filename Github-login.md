Script does not handle gihub login

Users have to login on their own

For example, github CLI can be used
Example:

`git config --global user.name <USERNAME>`

`git config --global user.email <EMAIL>`

`git config --global user.password <PERSONAL_TOKEN>`

`git config --global credential.helper store`

Personal token must be created and available

A valid SSH key must be created onto the machine running the scripts and loaded into your github account to be recognized.