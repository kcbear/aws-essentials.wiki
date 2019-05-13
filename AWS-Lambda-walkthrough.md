1. Create Lambda functions under Lambda Management console
2. Reference the aws-essentials/aws-lambda project
3. Upload the jar/state the function name as `package.class.function`
4. To communicate/orchestrate between lambda functions:

4.1. create a role, e.g., lambda-poc, with AWSLambdaExecute and AWSLambdaBasicExecutionRole 

4.2. make sure the lambda functions are using the role you created
