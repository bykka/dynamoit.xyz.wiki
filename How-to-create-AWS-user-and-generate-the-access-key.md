For security reasons, never use the access key of the root user.
Better to create a new AWS user with limited permissions.

Follow official documentation for more details:
* https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html
* https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html

There are few AWS managed policies and the most interesting are 
* _AmazonDynamoDBFullAccess_ 
* _AmazonDynamoDBReadOnlyAccess_

![](https://raw.githubusercontent.com/bykka/dynamoit.xyz/main/wiki/img/dynamodb%20policies.png)

At the end generate the access and security key for that user
![](https://raw.githubusercontent.com/bykka/dynamoit.xyz/main/wiki/img/security%20credentials.png)