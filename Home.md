Welcome to the ProductReviews wiki!

# How to set everything up.

Provided in the instructions is a docker repo. As instructed compose it to run the multiple containers needed. To test on a real device, one option is to use ngrok, this tool allows you to securely tunnel to your local environment via a public DNS record.

In the data module `build.gradle` file, replace the following lines with endpoints to both of your services.

```
 buildConfigField "String", "PRIMARY_BASE_URL", "\"https://60f26b68493.ngrok.io/\""
 buildConfigField "String", "SECONDARY_BASE_URL", "\"http://60f26b689f3.ngrok.io/\""

```

The primary base URL is for the products service and the secondary base URL is for the reviews service.
