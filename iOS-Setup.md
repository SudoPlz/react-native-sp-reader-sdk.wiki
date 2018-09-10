

Download and configure the latest version of `SquareReaderSDK.framework` in your project root. The framework is installed in the current directory:

Copy
ruby <(curl https://connect.squareup.com/readersdk-installer) install \
--app-id SQUARE_READER_SDK_APPLICATION_ID                             \
--repo-password SQUARE_READER_SDK_REPOSITORY_PASSWORD
Add Reader SDK to your project:
Open the General tab for your app target in Xcode.
Drag the newly downloaded SquareReaderSDK.framework into the Embedded Binaries section and click "Finish" in the modal that appears.

Note that SQUARE_READER_SDK_APPLICATION_ID and SQUARE_READER_SDK_REPOSITORY_PASSWORD are the credentials you created in step 1.