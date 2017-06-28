This Skill is designed to be easily hosted on Amazon's [AWS Lambda
service](https://aws.amazon.com/lambda/). You'll need to create an Amazon AWS account, and then head
over to the [Lambda Dashboard](https://console.aws.amazon.com/lambda/home). Once there, click
"Create a Lambda function", and provide the following settings:

1. **Select blueprint**: Click on _Blank Function_.
2. **Configure triggers**: This one can be easy to miss. You should see a dotted out rounded square
to the left of the Lambda logo. Click on it and from the dropdown, choose _Alexa Skills Kit_.
3. **Configure function**:
  - Name: `alexa-libby`. Honestly this can be whatever you want, but if you want to use the
    deploy function later, it's best to use the same name as the project here.
  - Description: Doesn't matter. Feel free to copy the project description.
  - Runtime: _Node.js 6.10_. You can choose the older version if you want, but if you do make
    sure to update the `.babelrc` file to tell babel to target the older verison of Node. If you
    don't know what that means, just go with 6.10.
  - Code entry type: _Upload a .ZIP file_. ([You can grab the pre-built zip](https://github.com/josephschmitt/alexa-libby/releases/latest) and customize the config, or read
    on below for instructions on generating a ZIP from source)
  - Lambda function handler and role: Under **Existing role** choose `lambda_basic_execution`.

Click Create lambda function and you're done. After you've created your Lambda function, look at the
top right of the page to get your Lambda ARN number. You'll need this when [[Creating the AWS Alexa Skill]], so either write that number down, or keep this page open.