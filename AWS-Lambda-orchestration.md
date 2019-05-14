1. Create Lambda functions under Lambda Management console
2. Reference the aws-essentials/aws-lambda project
3. Upload the jar/state the function name as `package.class::function`
4. To communicate/orchestrate between lambda functions:

4.1. create a role, e.g., lambda-poc, with AWSLambdaExecute and AWSLambdaBasicExecutionRole 

4.2. make sure the lambda functions are using the role you created

5. create a user, e.g. adminatrator with lambda function access
6. store the access key and secret key for the usage of credentials

make sure you have updated the below:

`public class AwsKeyPair {`

  `public static final String key = "something";`

  `public static final String secret = "something";`


7. In a nutshell, code as below:

    `AWSLambda lambda = AWSLambdaClientBuilder.standard().withCredentials(AwsKeyPair.credentials).build();`

    `InvokeRequest request = new InvokeRequest();
    request
        .withFunctionName("...")
        .withPayload("...")`


