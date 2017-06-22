# Cornering Assistance Application #

## Synopsis

This mini-project "Cornering-Assistance-Application" warns drivers ahead of upcoming dangerous curves via a smartphone application. When a driver approaches a dangerous curve, a smartphone application signals warnings and gives useful informations.

## Application
* [Background](https://github.com/hiasel/cornering-assistance/wiki/Background)
* [Code & Installation](https://github.com/)
The code of the mini-project consists of three main parts:
1) Android Application
2) AWS Lambda Function
3) WebApplication

### 1. Building the Android App
The source code of the Android Applications is located at: 
`android/`

To build the application:

1.) Download and install the android-sdk:
https://developer.android.com/studio/index.html

2.) Acquire a Google Maps API Key (Google Maps is needed for drawing the map and the curves):
https://developers.google.com/maps/documentation/directions/get-api-key

3.) Add a new entry to `android/app/gradle.properties`:

`GOOGLE_MAPS_API_KEY=<your key>`

4.) Add your AWS identity credentials to `AWSCredentials`

To setup an AWS Cognito Identity see: http://docs.aws.amazon.com/mobile/sdkforandroid/developerguide/getting-started-lambda.html

4.)
```
cd android
```

5.) 
```
./gradlew assemble
```
6.) The .apk should be built to `android/app/build/outputs/apk/app-debug.apk`

7.) Install the .apk to any Android phone, tablet or emulator

### 2. Setting up the AWS Lambda Function

1.)
```
cd jcurve
```
2.)
```
gradle build
```
3.) The application is packaged to a .zip file to:
`jcurve/build/distributions/jcurve-1.0-SNAPSHOT.zip`

4.) Setup an AWS Lambda Function (AWS Account is required):
http://docs.aws.amazon.com/lambda/latest/dg/getting-started.html

5.) Setup a MongoDB Cluster for instance using AtlasDB:
https://www.mongodb.com/cloud/atlas/

6.) In AWS go the Lambda console and select your Lambda function. In the "Code" Tab add the following Environment Variables for Mongo DB:

`db_pw` 
// The password for your MongoDB Atlas user (you should encrypt this value. See: http://docs.aws.amazon.com/lambda/latest/dg/env_variables.html#env_encrypt)

`db_user` 
// The user name that has access to the DB

`db_uri` 
// The URI string to connect to your AtlasDB cluster

7.) Test the Lambda Function by creating a new Test Event in the AWS Lambda Dashboard

`{
  "latitude": 44.1128,
  "longitude": 15.998
}`

### 3. Running the Web Portal

1.) Install bower:
See: https://bower.io/

2.) `$ cd webportal`
```
cd webportal
```
3.)
```
bower install
```
4.) Create the following file `src/main/resources/application.properties` and add the variable:

`spring.data.mongodb.uri= <complete URI to connect to your MongoDB cluster>`

5.)
```
./gradlew bootRun
```
6.) In a browser navigate to:
```
http://localhost:8080/#/
```



