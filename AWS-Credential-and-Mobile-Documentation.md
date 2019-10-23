## AWS Mobile Hub Developer Guide
[https://docs.aws.amazon.com/aws-mobile/latest/developerguide/aws-mobile-native-how-tos.html](https://docs.aws.amazon.com/aws-mobile/latest/developerguide/aws-mobile-native-how-tos.html)
"The following reference content only applies to existing apps that were built using the AWS Mobile SDKs for iOS and Android. If you’re building a new mobile or web app, or you're adding cloud capabilities to an existing app, visit the Amplify Framework website instead."

User Sign-in w/ Cognito

Amplify -
Recommended over Cognito (but is only for iOS, Android, javascript, react native)
Provisions and manages mobile/webapp backends
Add user sign-up, sign-in, and access control to mobile and web applications.

[AWS Auth](https://aws-amplify.github.io/docs/js/authentication#aws-auth) Some apps need to use AWS services which require [signing requests](https://docs.aws.amazon.com/general/latest/gr/signing_aws_api_requests.html)

## AWS Mobile SDK for Unity
[https://docs.aws.amazon.com/mobile/sdkforunity/developerguide/what-is-unity-plugin.html](https://docs.aws.amazon.com/mobile/sdkforunity/developerguide/what-is-unity-plugin.html)

Support Cognito

## Unity

"Amazon Cognito can support unauthenticated identities by providing a unique identifier and AWS credentials for users who do not authenticate with an identity provider. If your application allows customers to use the application without logging in, you can enable access for unauthenticated identities.[Learn more about unauthenticated identities](https://docs.aws.amazon.com/cognito/latest/developerguide/identity-pools.html)
 
Enable access to unauthenticated identities
Enabling this option means that anyone with internet access can be granted AWS credentials. Unauthenticated identities are typically users who do not log in to your application. Typically, the permissions that you assign for unauthenticated identities should be more restrictive than those for authenticated identities."

You can use Amazon Cognito to deliver temporary, limited-privilege credentials to your application, so that your users can access AWS resources. Amazon Cognito supports both authenticated and unauthenticated identities. To provide AWS credentials to your app, follow the steps below.

	1. Choose Manage Identity Pools, from the Amazon Cognito console, create an identity pool, and copy the starter code snippets.
	2. If you haven't already done so, download and import the AWS Mobile SDK for Unity package into your project. You can do so from the menu Assets > Import Package > Custom Package.
	3. Paste the starter code snippet from the Console into the script you want to call Amazon Cognito from. The value for IDENTITY_POOL_ID will be specific to your account:
```
CognitoAWSCredentials credentials = new CognitoAWSCredentials (
      "IDENTITY_POOL_ID",    // Cognito Identity Pool ID
      RegionEndpoint.USEast1 // Region
    );
```
	4. Pass the initialized Amazon Cognito credentials to the constructor of the AWS client to be used. The code required depends on the service to be initialized. The client will use this provider to get credentials with which it will access AWS resources.
Note
If you created your identity pool before February 2015, you will need to reassociate your roles with your identity pool in order to use this constructor without the roles as parameters. To do so, open the Amazon Cognito console, choose Manage Identity Pools, select your identity pool, choose Edit Identity Pool, specify your authenticated and unauthenticated roles, and save the changes.
	
### Retrieving an Amazon Cognito Identity
You can retrieve a unique Amazon Cognito identifier (identity ID) for your end user immediately if you're allowing unauthenticated users or after you've set the login tokens in the credentials provider if you're authenticating users:

credentials.GetIdentityIdAsync(delegate(AmazonCognitoIdentityResult<string> result) {
    if (result.Exception != null) {
        //Exception!
    }
    string identityId = result.Response;
});


[Getting credentials](https://docs.aws.amazon.com/cognito/latest/developerguide/getting-credentials.html) in Cognito with Unity

[Developer Authenticated Identities](https://docs.aws.amazon.com/cognito/latest/developerguide/developer-authenticated-identities.html) in Cognito with Unity

Best Practices
[https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)"For applications that need access to AWS, configure the program to retrieve temporary security credentials using an IAM role. To allow your users individual programmatic access, create an IAM user with personal access keys."


Temporary Security Credentials
[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)Identity Federation - outside of AWS
"AWS STS web identity federation supports Login with Amazon, Facebook, Google, and any OpenID Connect (OIDC)-compatible identity provider."

Signing AWS API Requests
[https://docs.aws.amazon.com/general/latest/gr/signing_aws_api_requests.html](https://docs.aws.amazon.com/general/latest/gr/signing_aws_api_requests.html)
"You need to learn how to sign HTTP requests only when you manually create them. When you use the AWS Command Line Interface (AWS CLI) or one of the AWS SDKs to make requests to AWS, these tools automatically sign the requests for you with the access key that you specify when you configure the tools."



