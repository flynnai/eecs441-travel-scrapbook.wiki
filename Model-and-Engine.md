# Story Map
![image](https://user-images.githubusercontent.com/61987525/193068251-cb1a8cd4-516f-4b6a-b8dd-db45c008a956.png)

# Engine Architecture
<img width="831" alt="image" src="https://user-images.githubusercontent.com/61987525/193066486-57908581-5ca8-4e82-b57f-4070d58bc6df.png">

## Frontend: Target Platform and Language
The front end of our application will run on iPhone, on iOS `15.299` or newer. The application will be programmed in Swift, using XCode version `13.2.1` or newer.

We will use Sign In with Apple through SwiftUI to allow the user to authenticate to the app. Once authenticated. 

Specifically, we will use the native iOS flow for photo access permissions, similar to Lab 1. We will be using Apple PhotoKit to parse metadata in these photos prior to sending to the backend.

TODO: decide on sign-in framework: firebase? Apple sign-on?




## Backend Framework
* Python backend: flask
* Database: SQL
* PyTorch: for ML analysis of photos
* Backend itself: EC2 instance
* Maps SDK: native to Apple
